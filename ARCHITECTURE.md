# WhatsApp CMS — Architecture

> Synthesis of two opposing candidate designs. Winner: **opinionated core + one flexible mechanism** (Design B skeleton). Grafts taken from the config-driven candidate (Design A) are marked **[graft]** throughout: typed contact graph, routing trace + simulator, starter presets, materialized counters, gateway health surface.

## 1. Decision record

| Decision | Choice | Rejected alternative (why) |
|---|---|---|
| Overall shape | Fixed core + ONE org mechanism (Node tree) + ONE graph table | Full meta-product (tenant-defined schemas, workflow builders, view builders): onboarding death, config sprawl, we'd build a platform before a product |
| Person-graph | Typed edges: `LinkType` + `ContactLink` **[graft]** — in v1 | String KV attributes (`bought_from: "Gupta Stores"`): fails the requirement that any company's person-graph be representable; renames break linkage; no traversal |
| Work-item workflow | ONE shared 5-state machine for all tenants, both kinds | Tenant-defined status graphs as data: workflow-builder complexity nobody asked for; named v2 escape hatch if real demand appears |
| Roles | Fixed vocabulary `Admin / Head / Agent`; per-tenant **assignments** + subtree **scopes** | Tenant-defined capability bundles: RBAC builder for 3 personas is over-engineering |
| Inbox UI | The tenant's Node tree IS the left nav; screen never changes | Per-tenant layout builder / fixed "modes": see UI.md §1 |

## 2. Tenancy

| Decision | Choice | Why |
|---|---|---|
| Isolation | **Pooled shared-schema**: every row carries `tenant_id`; app middleware injects tenant scope on every query; **PostgreSQL RLS on every table** as second belt (`SET app.tenant` at connection level) | One product, many small/mid companies; per-tenant DBs multiply ops for zero product value. A leak is product-ending → belt + suspenders + leak-hunting tests in CI |
| Tenant ↔ company | 1 tenant = 1 implementing company. Tree, links, users, templates, rules — all tenant-scoped **data**, never code | Requirement 3 |
| Numbers | `Channel` = one `phone_number_id`, owned by exactly one tenant; a tenant may own N channels (support number, sales number) | Meta demuxes only by `phone_number_id`; content-splitting one number across tenants is refused — cannot be done safely |
| WABAs | Live entirely in the **Gateway's** config. CMS knows only `phone_number_id → (tenant, channel)`. Default recommendation: **dedicated WABA/portfolio per tenant** (see OPEN-QUESTIONS Q1) | Meta pools messaging limits + quality rating at portfolio level — one hot tenant throttles portfolio siblings. CMS surfaces per-channel health so it's visible **[graft]** |
| AuthZ | Roles fixed (`Admin`, `Head`, `Agent`); `User.scopes` = node-subtree roots. Head scoped to `Sales Panels` sees everything under it, rolled up | Standard multi-tenant RBAC: shared vocabulary, tenant-scoped grants |
| Operator plane | Cross-tenant admin (us, operating the product) is a physically separate plane — never reachable from tenant sessions | Leak containment |

## 3. Data model

### 3.1 ER diagram

```mermaid
erDiagram
    TENANT ||--o{ USER : "staff"
    TENANT ||--o{ CHANNEL : "owns numbers"
    TENANT ||--o{ NODE : "draws tree"
    TENANT ||--o{ CONTACT : "people on WA"
    TENANT ||--o{ LINK_TYPE : "defines edges"
    TENANT ||--o{ TEMPLATE : "approved templates"
    TENANT ||--o{ AUDIT_EVENT : "append-only log"
    NODE |o--o{ NODE : "parent-child"
    NODE ||--o{ CONTACT_TAG : "tags"
    CONTACT ||--o{ CONTACT_TAG : "tagged into"
    CONTACT ||--o{ CONTACT_LINK : "from"
    CONTACT ||--o{ CONTACT_LINK : "to"
    LINK_TYPE ||--o{ CONTACT_LINK : "types"
    CHANNEL ||--o{ CONVERSATION : "carries"
    CONTACT ||--o{ CONVERSATION : "opens"
    NODE ||--o{ CONVERSATION : "routes to"
    USER |o--o{ CONVERSATION : "assignee"
    CONVERSATION ||--o{ MESSAGE : "contains"
    CONVERSATION |o--o{ WORK_ITEM : "spawns"
    CONTACT ||--o{ WORK_ITEM : "about"
    NODE ||--o{ WORK_ITEM : "belongs to"
    USER |o--o{ WORK_ITEM : "assignee"
```

### 3.2 Fixed core entities (identical for every tenant)

```
Tenant        id, name, settings jsonb { reopen_window_days=7, autoclose_days=30,
                                         business_hours, routing_link_type_id? }
User          tenant_id, email, name, role ∈ {Admin, Head, Agent}, scopes[node_id…]
Channel       tenant_id, phone_number_id, display_number, gateway_account, default_node_id
Contact       tenant_id, wa_id (uniq per tenant), name, phone, avatar,
              attributes jsonb (free KV: type, city, GSTIN…), blocked?,
              created_from ∈ {inbound, import, manual}
ContactTag    contact_id ↔ node_id                  -- M:N; sticky-routing + categorization
LinkType      tenant_id, name, from_label, to_label            -- [graft] "agent_of", …
ContactLink   tenant_id, from_contact_id, to_contact_id, link_type_id   -- [graft] typed edge
Node          tenant_id, parent_id?, name, kind_label (free text: "Department"|"Panel"|"Agent"|…),
              steward_contact_id?      -- external person this node belongs to (field agent)
              members[user_id…]        -- staff who work this node's queue
              assignment ∈ {round_robin, manual_pool, sticky_owner(user_id)}
              rules[ {order, match: keyword|channel|contact_attr|business_hours, value, …} ]
              sla { first_response_mins?, resolution_hours? }
Conversation  tenant_id, channel_id, contact_id, status ∈ {open, pending, resolved},
              node_id (single routing home), assignee_user_id?, priority,
              last_inbound_at, window_expires_at, last_activity_at, unread_count,
              route_trace jsonb {step, rule_id?, at}            -- [graft] why it landed here
Message       conversation_id, direction ∈ {in, out}, wa_message_id, type, body,
              media_ref, template_name?, context_wa_id? (reply-to),
              sent_by_user_id?         -- agent attribution; Meta has no agent concept
              delivery ∈ {queued, sent, delivered, read, failed(reason)}
WorkItem      tenant_id, kind ∈ {activity, issue}, conversation_id?, contact_id, node_id,
              title, body, labels[], assignee_user_id?, priority, due_at?,
              status ∈ {open, in_progress, waiting, resolved, closed}, resolution_note,
              first_response_due_at?, resolution_due_at?        -- stamped from node.sla
Template      tenant_id, channel_id, name, lang, category ∈ {utility, marketing, auth},
              variables[], approval_status                       -- synced from Gateway
AuditEvent    tenant_id, actor, verb, object, payload, at        -- append-only
```

**Fixed semantics (global, not per-tenant):**
- **One live conversation per (contact, channel).** Inbound on a `resolved` conversation within `reopen_window_days` reopens it; older → new conversation.
- **One shared WorkItem machine**: `open → in_progress → waiting → resolved → closed`, auto-close after `autoclose_days`. Vocabulary differences are absorbed by `labels[]`. Per-node custom pipelines = named v2 escape hatch, not v1.
- **Tree semantics**: routing **rules inherit downward** (child overrides), **membership/assignment do NOT inherit**; depth **soft-capped at 3** (UI warns).
- Window math is **derived, never stored as truth**: `window_open = now − last_inbound_at < 24h` (`window_expires_at` is a cached projection for UI countdowns).
- Non-routing facts about a person (`type=end_user`, city) live in `Contact.attributes`; org placement lives in the tree; person-to-person relations live in `ContactLink`. Three concerns, three homes — never mixed.

### 3.3 The two mechanisms

**Mechanism 1 — the Node tree** (org shape). One table expresses everything org-shaped:

| Tenant shape | Tree |
|---|---|
| Department-based | Top-level nodes `Support`, `Sales`, `Billing`, each with members + round_robin |
| Panel/territory | `Sales Panels → North Panel → Agent: Ramesh` (steward = the field agent Contact) |
| Plain 1:1 | Single root node, `sticky_owner` or `round_robin`; tree pane collapses in UI |
| Contact categorization | The same nodes tag Contacts via `ContactTag` |
| Permission scope | `User.scopes` = subtree roots, rolled up for Heads |

**Mechanism 2 — the contact graph [graft]** (people shape). Tenant defines `LinkType` rows; edges connect Contacts. Used for: context panel graph widget ("this end user bought from Gupta Stores, whose agent is Ramesh"), reporting ("all end users of this retailer"), and **steward routing** (§5). No schema builder — links are typed edges between existing contacts, nothing more.

### 3.4 Activities and Issues

`WorkItem.kind ∈ {activity, issue}` — one entity, two kinds. **Activity** = a task ("visit Gupta Stores Tuesday"). **Issue** = a ticket ("damaged stock complaint"). Created from any message or the conversation header, pre-linked to conversation + contact, inheriting the conversation's node. Assignable to any user in scope. SLA timers stamped from the node's `sla`; breach flags the item in queue views and Head rollups. **Conversation status and WorkItem status are independent** — chat hygiene ≠ business outcome: the chat can be resolved while the issue stays open, and vice versa. Resolving a work item prompts an optional closing message (free-form if window open, template picker if expired).

### 3.5 The Flipkart-like worked example, fully mapped

Tree (drawn by the tenant Admin — pure data):

```
(root)
├─ Sales Panels                     kind_label "Panel group"
│  ├─ North Panel                   kind_label "Panel", members [Anita]
│  │  ├─ Agent: Ramesh              kind_label "Agent", steward = Contact Ramesh, members [Anita]
│  │  └─ Agent: Priya               kind_label "Agent", steward = Contact Priya, members [Anita]
│  └─ South Panel                   … same shape
├─ End User Care                    kind_label "Department", round_robin,
│                                   rule: contact_attr type = end_user
└─ Internal
   └─ Leadership                    members [Admin], rule: contact_tag = Leadership
```

LinkTypes: `agent_of` (Agent → Retailer), `bought_from` (EndUser → Retailer), `oversees` (SalesHead → Agent). Tenant setting `routing_link_type = agent_of`.

| Person | Modeled as | Routing when they WhatsApp in |
|---|---|---|
| **Ramesh** — field agent responsible for retailers' products | `Contact` + steward of node `Agent: Ramesh` | Steward-of match → his own node → Anita's queue, his retailer book in context |
| **Gupta Stores** — retailer/customer holding products | `Contact` (attr `type: retailer`), edge `Ramesh —agent_of→ Gupta` | Steward routing: `agent_of` edge → Ramesh's node → Anita; header chip "steward: Ramesh" |
| **Suresh** — end user who purchased | `Contact` (attr `type: end_user`), edge `Suresh —bought_from→ Gupta` | No agent_of edge → node rules → `End User Care`; context graph shows his retailer + that retailer's agent |
| **Sales head** — may himself message in | **Both** a `User` (role Head, scopes `[Sales Panels]`) **and** a `Contact` tagged `Internal/Leadership` | Inbound = normal customer-initiated message (opens a 24h session); sticky tag → Leadership → Admin queue. As a User he sees the whole subtree rolled up. No special case in the system |

Any other company's person-graph maps the same way: draw the tree, define the link types, connect the contacts. No code.

## 4. Conversation lifecycle

```mermaid
sequenceDiagram
    participant WA as Meta Cloud API
    participant GW as WhatsApp Gateway
    participant IN as CMS Ingest
    participant RT as Router
    participant AG as Agent SPA
    WA->>GW: webhook (inbound message)
    GW->>IN: POST /cms/v1/inbound (batch, HMAC, at-least-once)
    IN->>IN: demux phone_number_id to tenant+channel (unknown = dead-letter + alert)
    IN->>IN: upsert Contact by wa_id
    IN->>IN: find / reopen / create Conversation
    IN->>IN: dedupe on wa_message_id, reset 24h window
    IN->>RT: route (new or reopened conversations only)
    RT->>RT: sticky tag, steward link, node rules root-to-leaf, default
    RT->>IN: node + assignee per node policy, route_trace stored
    IN-->>AG: WebSocket push to scoped users, Redis counters bump
    AG->>IN: reply (window-gated composer)
    IN->>GW: POST /gw/v1/messages (client_ref idempotency)
    GW->>WA: send
    WA->>GW: status webhook (sent/delivered/read/failed)
    GW->>IN: POST /cms/v1/status
    IN-->>AG: delivery tick update
```

**Inbound steps (normative):**
1. Demux `phone_number_id → (tenant, channel)`; unknown → dead-letter + operator alert.
2. Upsert `Contact` by `(tenant, wa_id)`; new → `created_from = inbound`.
3. Conversation identity: open/pending → append; resolved ≤ `reopen_window_days` → reopen; else → create.
4. Append `Message`, **idempotent on `wa_message_id`** (Gateway is at-least-once; day-1 hard requirement). Order by Meta timestamp.
5. `last_inbound_at = now` — **every** inbound resets the Meta 24h service window.
6. Route (§5) — new/reopened only; open conversations keep their node.
7. Assign per node policy; push over WebSocket to every User whose scope covers the node; bump Redis-materialized unread/node counters **[graft]**.

**Reply (staff → customer)** — composer state is derived, never stored:
- Window **open** → free-form text/media (session message). Utility-category templates also free in-window (Meta pricing since 2025-07-01).
- Window **expired** → composer **locks to the template picker** (approved templates only, variable fill, category badge). Countdown chip turns red from T−4h. Meta hard rule → enforced **server-side** as well as in UI.
- Business-initiated first contact (no prior inbound ever) → template-only, always.
- Send → Gateway with `client_ref` (idempotency); store `sent_by_user_id`; delivery receipts flip `queued → sent → delivered → read` or `failed` (failed shows the Meta error inline + retry affordance).

**Resolution & re-contact:** agent resolves → `resolved`; customer returns → step 3 reopens, step 6 re-routes (sticky wins, lands back home). Optional auto-resolve after idle (tenant setting). Every state change appends `AuditEvent`.

## 5. Routing & assignment engine

**Routing resolution — fixed global order, first hit wins, trace stored [graft]:**

| Step | Rule | Example |
|---|---|---|
| 1 | **Sticky tag** — contact tagged (`ContactTag`) with a leaf node | Sales head tagged `Internal/Leadership` |
| 2 | **Steward link** — contact has a `ContactLink` of the tenant's `routing_link_type` whose other end is steward of node N → N | Gupta Stores —`agent_of`→ Ramesh → node `Agent: Ramesh` |
| 3 | **Node rules** — first-match walk root→leaf over `Node.rules` (keyword, channel, contact-attribute, business-hours); child rules override inherited ones | `type = end_user` → `End User Care` |
| 4 | **Default** — `channel.default_node` (every channel MUST have one) | Unknown first-time sender → Triage-style node |

`Conversation.route_trace` records which step + rule matched — shown as a chip in the conversation header, and the Structure screen has a **dry-run simulator** ("paste a wa_id + message → see the route") **[graft]**. Kills "why did this land here?" support hell before it starts.

**Assignment (per node):** `round_robin(members)` (Redis counter) | `manual_pool` (unassigned, sits in node queue) | `sticky_owner(user)`. Reassign = Head/Admin power, audit-logged.

## 6. Gateway integration contract

Loose coupling (requirement 7): the Gateway stays as designed; CMS is one registered consumer. **CMS never sees Meta credentials; Gateway never knows tenants, nodes, or tickets.** Auth both directions: HMAC signature + timestamp header. All POSTs idempotent. Every CMS→Gateway call carries explicit `(connect, read)` timeouts.

**Gateway → CMS (push, batched, at-least-once):**

```
POST /cms/v1/inbound          [{phone_number_id, wa_id, wa_message_id, ts, type,
                                payload{…}, context_wa_id?, profile_name?}]
POST /cms/v1/status           [{wa_message_id, status: sent|delivered|read|failed,
                                error?{code, detail}, ts}]
POST /cms/v1/template-events  [{phone_number_id, name, lang, category,
                                approval_status: APPROVED|REJECTED|PAUSED|DISABLED}]
→ CMS replies 200 fast (enqueue, process async); Gateway retries on non-2xx.
  CMS ingest idempotent on wa_message_id.
```

**CMS → Gateway (call):**

```
POST /gw/v1/messages          {phone_number_id, to_wa_id, client_ref,
                               type: text|media|template,
                               text?{body}, media?{id|url, caption?},
                               template?{name, lang, variables[]}}
                              → 202 {wa_message_id}     (idempotent on client_ref)
GET  /gw/v1/templates?phone_number_id=…      → catalog (bootstrap/refresh sync)
POST /gw/v1/media             multipart → {media_id}    (outbound attachments)
GET  /gw/v1/media/{id}        → bytes                   (inbound media; CMS caches locally)
GET  /gw/v1/health?phone_number_id=…         → {status, quality_rating, throughput}   [graft]
```

That is the **entire** surface. Tenancy mapping, conversation grouping, window math, agent attribution, routing, tickets — all CMS-side, by design.

## 7. Stack (decisive)

**Go modular monolith + PostgreSQL + Redis + Vue 3 SPA + WebSocket. Self-hosted behind nginx, single deployment.**

| Layer | Pick | Rationale |
|---|---|---|
| Backend | **Go**, one modular monolith (`ingest`, `routing`, `inbox`, `workitems`, `admin` packages), embedded migrations | Same language as the Gateway (one deploy story, shared idioms); chat = high-write + WS fan-out + at-least-once ingest = Go's sweet spot; monolith-first per protocol — no service split until a boundary proves itself |
| DB | **PostgreSQL** | `tenant_id` + RLS native (pooled tenancy belt-and-suspenders); `jsonb` for contact attributes/settings; recursive CTE for the tree (depth ≤ 3 keeps it cheap) |
| Cache/queue | **Redis** | Ingest buffer, pub/sub → WS fan-out, round-robin counters, idempotency keys, materialized unread/node badge counters |
| Frontend | **Vue 3 + Vite + Pinia + TanStack Query**, virtualized conversation lists | The house frontend standard; server state via query layer, never hand-mirrored into stores |
| Realtime | WebSocket hub inside the monolith, fed by Redis pub/sub | Inbox freshness IS the product; SSE fallback trivial later |
| Auth | In-app sessions; roles/scopes from §2; SSO later | Scopes are tenant data — an external IdP can't own them |

Alternative, one line: **Frappe app** — free CRUD/permissions/realtime, but site-per-tenant fights the pooled product model, splits the stack from the Go gateway, and a realtime chat inbox is not a doctype-form UI; rejected (its instincts — config-as-data, audit trail, controller-owned rules — still inform this design).

## 8. Top risks — what breaks first

| # | Risk | What breaks first | Mitigation (designed-in) |
|---|---|---|---|
| R1 | **Cross-tenant leak** in pooled schema | One missed tenant filter → another company's chats visible; product-ending | RLS on every table (DB refuses even buggy queries), connection-level tenant binding, CI leak-hunting tests, separate operator plane |
| R2 | **Semantic overload of the tree** (routing + org + tags + scopes in one mechanism) | Depth-4 trees, node explosion, surprising rule inheritance | Depth soft-cap 3 with UI warning; inheritance semantics fixed globally; person-facts live in attributes/links, NOT nodes; depth-4 demand = signal to revisit, not bend v1 |
| R3 | **24h-window UX under load** | Agent with a written reply, expired window, empty template list — loudest possible complaint | Countdown from T−4h; composer auto-swaps to template picker (never a dead send button); template sync + approval status is a day-1 screen; every tenant seeded with 2–3 utility "resume conversation" templates at onboarding |
| R4 | **Per-type workflow demand** | Sales wants `quote_sent`, Support wants `awaiting_parts` — one 5-state machine can't hold both vocabularies | `labels[]` + node SLAs absorb ~80%; per-node pipelines = **named v2 escape hatch**, deliberately excluded from v1 with a written boundary |
| R5 | **Gateway/Meta plumbing** — redelivery dupes, batch staleness, portfolio throttling | Duplicate messages on first retry storm; then cross-tenant send latency | Idempotent ingest on `wa_message_id` (day 1); last-sync indicator surfaces staleness honestly; per-channel `quality_rating`/failure-rate on the Channels screen; big tenants get dedicated WABA (onboarding rule) |
| R6 | **Onboarding friction** (residual — much smaller than the meta-product variant) | First non-technical Admin stalls in the Structure editor | **3 starter presets** (Department / Panel / Direct) instantiated at tenant creation — tenants EDIT a working config, never author from blank; presets double as sales demos **[graft]** |
