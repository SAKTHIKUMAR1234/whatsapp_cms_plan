# WhatsApp CMS — UI

## 1. The key question, answered decisively

> "How should the UI be shaped so ONE product handles departments, sales panels, agent hierarchies, and plain 1:1?"

**Proposal: the tenant's Node tree IS the UI.** One three-pane inbox for every tenant, forever. The left pane renders whatever tree the tenant drew (with live counts), prunes to the viewer's role scope, and **collapses away entirely when the tree is trivial** (1:1 tenants see just Mine / Unassigned / All). The right context panel renders the contact's attributes, node tags, and the **contact graph** (typed links: my agent, my retailers, my end users). There are no "department mode / panel mode / 1:1 builds" — the same screen morphs because its navigation is data. One knob (the tree), one screen, every org shape. Meta constraints (window countdown, template-locked composer, delivery ticks) look identical for all tenants — they are core, not configuration.

Alternatives (rejected, one line each):
- **Per-tenant dashboard/layout builder** — maximal fit, but every tenant becomes a bespoke UI maintenance project and tenants build bad UIs.
- **Three fixed modes picked at onboarding** — tenant #4's hybrid shape puts you back to code changes; modes are just frozen trees anyway.
- **CRM-record-first workspace with embedded chat** (Salesforce-style) — buries the inbox; WhatsApp immediacy is this product's front door, chat must lead.

## 2. Screen inventory

| # | Screen | Notes |
|---|---|---|
| 1 | **Inbox** (three-pane; the product) | 90% of agent life; §3 |
| 2 | Conversation view | Right pane of inbox; full-screen on mobile |
| 3 | Contact profile | Drawer: attributes, node tags, **graph widget** (typed links, navigable), past conversations, work items |
| 4 | **Work Items** | List + kanban by status; filter node/assignee/kind/label; SLA breach flags |
| 5 | **Structure** (Admin) | Tree editor: nodes, members, stewards, assignment policy, rules, SLAs; **Link Types** editor; **routing dry-run simulator** |
| 6 | Templates | Synced catalog, approval status, category + variable preview |
| 7 | Users & roles | Role + subtree scopes |
| 8 | Reports | Per-node rollups: volume, first-response, SLA, resolution; Head-scoped |
| 9 | Settings / Channels | Reopen window, business hours, channel health (quality rating, failure rate) |

Out of v1 (explicit): broadcast/bulk campaigns (v1.1, rides gateway bulk — see OPEN-QUESTIONS Q5), per-node custom pipelines (v2 escape hatch).

## 3. Main inbox — department tenant, Agent view

```
┌────────────┬───────────────────────┬──────────────────────────────────────────┐
│ TREE       │ CONVERSATIONS         │ Gupta Stores · +91-98…   ⏱ 4h 12m left   │
│            │ [Open|Pending|Resolv] │ in: Support · via rule "keyword: damage" │
│ ▾ Support● │───────────────────────│──────────────────────────────────────────│
│   Mine  12 │ ● Gupta Stores     2m │  ◄ damaged cartons in yesterday's lot    │
│   Queue  5 │   damaged cartons…    │  ◄ [photo ▣]                             │
│ ▸ Billing  │ ● Suresh K        11m │  We'll arrange pickup today ►      ✓✓    │
│            │   where is my ord…    │      — sent by Asha                      │
│ (tree is   │ ○ R. Traders       1h │──────────────────────────────────────────│
│  pruned to │   payment confirm…    │ [ Reply…              ] [📎] [⚡canned] ➤ │
│  MY scoped │───────────────────────│ ✚ Activity  ✚ Issue  ⇄ Reassign  ✓ Resolve│
│  nodes)    │ filter: assignee|type │──────────────────────────────────────────│
│            │        |label         │ CONTEXT  attrs: type=retailer, city=CBE  │
│            │                       │ GRAPH: agent_of← Ramesh · 3 end users    │
│            │                       │ WORK ITEMS: #212 Issue "damaged stock"   │
│            │                       │   in_progress · SLA 3h left              │
└────────────┴───────────────────────┴──────────────────────────────────────────┘
```

Anatomy: header shows the **24h window countdown** (chip goes red at T−4h) and the **route-trace chip** ("in: Support · via rule …"). Composer swaps to the **template picker** when the window expires — never a dead send button. Outbound messages carry agent attribution ("sent by Asha") and delivery ticks; failures show the Meta error inline with retry.

### Create Work Item (from ✚ Activity / ✚ Issue)

```
┌─ New Issue ──────────────────────────────────┐
│ Contact:  Gupta Stores          (pre-linked) │
│ Conv:     #4812                 (pre-linked) │
│ Node:     Support               (inherited)  │
│ Title:    [Damaged cartons - lot 22/07     ] │
│ Labels:   [damage] [pickup]                  │
│ Assignee: [Asha ▾]   Priority: [High ▾]      │
│ Due:      [tomorrow ▾]   SLA: 4h/48h (node)  │
│ Attach msgs: ☑ "damaged cartons…" ☑ [photo]  │
│                       [Cancel]  [Create]     │
└──────────────────────────────────────────────┘
```

Resolving a work item later prompts an optional closing message — free-form if the window is open, template picker if expired. Conversation status stays independent.

## 4. Structure screen (Admin) — where a tenant becomes itself

```
┌─ STRUCTURE ────────────────────────┬─ NODE: Agent: Ramesh ────────────────────┐
│ (root)                             │ kind_label: [Agent        ]              │
│ ├─ ▾ Sales Panels                  │ steward:    [Ramesh (contact) ▾]         │
│ │   ├─ ▾ North Panel               │ members:    [Anita ×] [+ add]            │
│ │   │   ├─ Agent: Ramesh  ◀        │ assignment: (•) manual_pool              │
│ │   │   └─ Agent: Priya            │             ( ) round_robin              │
│ │   └─ ▸ South Panel               │             ( ) sticky_owner             │
│ ├─ End User Care                   │ rules:      1. contact_attr type=end_user│
│ └─ ▾ Internal                      │             [+ rule]  (inherit: ON)      │
│     └─ Leadership                  │ SLA: first response [30]m  resolve [48]h │
│ [+ node]  depth 3/3 ⚠              ├──────────────────────────────────────────┤
│                                    │ LINK TYPES   agent_of / bought_from /    │
│ ROUTING SIMULATOR                  │              oversees          [+ type]  │
│ wa_id [+91-98…] msg [stock issue ] │ routing link type: [agent_of ▾]          │
│ → step 2 steward-link (agent_of)   │                                          │
│   → Agent: Ramesh → pool: Anita    │ STARTER PRESET: Panel  [switch preset…]  │
└────────────────────────────────────┴──────────────────────────────────────────┘
```

The **simulator** answers "where would this message land?" before it happens; every live conversation carries the same trace. New tenants never start blank — they pick a **starter preset** (Department / Panel / Direct) and edit a working configuration.

## 5. The morphing story — same screen, three tenants

Only the left pane and context panel change, and both are projections of tenant data:

```
DEPARTMENT tenant          PANEL tenant (Flipkart-like)      1:1 DIRECT tenant
─────────────────          ─────────────────────────────     ─────────────────
▾ Support ●                ▾ Sales Panels        47          Mine        14
   Mine        12          │  ▾ North Panel      21          Unassigned   3
   Queue        5          │     Agent: Ramesh    9          All          ▦
▸ Billing       7          │     Agent: Priya    12
▸ Logistics     2          │  ▸ South Panel      26          (trivial tree →
                           ▸ End User Care       14           pane COLLAPSES to
(tree = flat               ▸ Internal                         three filters; no
 departments;              (steward chip on every             graph widget if no
 no stewards,               conversation in Agent             link types defined;
 no link types)             nodes; graph widget in            plain contact card)
                            context panel)
```

**Role morphs (fixed globally):**

```
AGENT (member nodes only)             HEAD (scope: Sales Panels)
─────────────────────────             ─────────────────────────────────────────
▸ Mine + node queues,                 ┌ ROLLUP ─────────────────────────────┐
  tree pruned to memberships          │ North 21 · SLA 2⚠ │ South 26 │ …    │
  cannot open others' Mine            └─────────────────────────────────────┘
                                      Drill into ANY node in scope: read,
                                      reply, reassign; team workload view;
                                      Reports screen (Head+ only)
ADMIN = everything + Structure editor + Users + Settings
```

## 6. Flipkart-like example, screen by screen

1. **Onboarding** — tenant created with the **Panel preset**; Admin lands in **Structure** with a sample tree + 3 seeded utility templates already pending Meta approval.
2. **Structure** — Admin renames nodes to `Sales Panels → North/South → Agent: Ramesh/Priya`, sets stewards (field-agent Contacts), members (staff Anita covers North), defines LinkTypes `agent_of / bought_from / oversees`, sets routing link type = `agent_of`. Simulator run confirms routes.
3. **Contacts** — retailer book imported; edges created (`Ramesh —agent_of→ Gupta Stores`, `Suresh —bought_from→ Gupta Stores`). Contact profile shows the graph widget.
4. **Inbox (Agent view — Anita)** — Gupta Stores messages "damaged cartons". Steward-link routes it to `Agent: Ramesh` → Anita's pool. Header: "in: Agent: Ramesh · steward: Ramesh · via agent_of". Context: Gupta's attrs, agent, 3 end users, past issues. Anita replies inside the 24h window.
5. **✚ Issue** — "Damaged cartons – lot 22/07", photo attached as evidence, SLA 4h/48h from the node. Chat resolved; issue stays `in_progress`.
6. **End user** — Suresh messages. No `agent_of` edge → node rule `type=end_user` → `End User Care` round-robin. His context graph still shows his retailer and that retailer's agent.
7. **Sales head messages in** — his Contact is tagged `Internal/Leadership` → sticky tag → Admin's queue, normal 24h session. No special case.
8. **Sales head logs in** — as a User (Head, scope `Sales Panels`) he sees the rollup strip, drills into North, reassigns one SLA-breached conversation, opens **Reports** for panel-wise volume/SLA.
9. **Window expiry** — next morning the Gupta window is expired; composer is locked to the template picker; Anita sends the seeded "resume conversation" utility template; Gupta replies; window reopens; issue resolved → optional closing message → `resolved`, auto-close later.

Same product, zero code: a department tenant does steps 1–9 with a flat tree and no link types; a 1:1 tenant with a single node and a collapsed tree pane.
