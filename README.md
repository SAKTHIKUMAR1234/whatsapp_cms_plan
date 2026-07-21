# WhatsApp CMS — Plan

**What.** A multi-company (multi-tenant) customer-management product that runs over WhatsApp: customers message a company's WhatsApp number, staff answer from a shared inbox, and from those conversations staff raise and resolve **Activities** and **Issues** (tickets). CRM workflow, not just chat.

**Who for.** Implementing companies with different org shapes — department-based support desks, sales-panel/agent territory orgs, and plain 1:1 direct-contact businesses — all on ONE product with zero per-tenant code.

**Transport.** Rides the in-progress **WhatsApp Gateway** (Go service fronting Meta Cloud API: outbound bulk + webhook ingestion + batching). The CMS is one consumer behind a small, versioned API boundary; it never talks to Meta directly.

## Architecture verdict (one paragraph)

Two candidate architectures were designed from opposing angles — A: fully config-driven meta-product (tenant-authored schemas, workflow builders, view builders) vs B: opinionated fixed core with one flexible mechanism. **B wins.** The product ships a small fixed core (inbox, conversations, messages, contacts, work items with ONE shared status machine, three fixed roles) plus exactly **one** org-shaping mechanism: a tenant-drawn **Node tree** (nodes are simultaneously queue + org unit + tag + permission scope), and — grafted from A because the requirements demand a representable person-graph — **one typed contact-link table** (`LinkType` + `ContactLink`: agent_of, bought_from, oversees…). Departments, sales panels, and 1:1 are not modes: they are shapes of the same tree, and the UI renders whatever tree the tenant drew. Also grafted from A: routing **trace + dry-run simulator**, three **starter presets** (Department / Panel / Direct) so no tenant configures from blank, and Redis-materialized inbox counters. Stack: **Go modular monolith + PostgreSQL (RLS) + Redis + Vue 3 SPA + WebSocket**, self-hosted — same language and idioms as the Gateway.

## Repo map

| File | Contents |
|---|---|
| `README.md` | This page. |
| `ARCHITECTURE.md` | Tenancy, data model (ER diagram), conversation lifecycle (sequence diagram), routing/assignment engine, gateway contract, stack, risks. |
| `UI.md` | Screen inventory, wireframes, the morphing story (one UI, every org shape), Flipkart-like example walked screen by screen. |
| `OPEN-QUESTIONS.md` | 6 business decisions for the product owner, each with a recommended default. |

## Requirements coverage

| # | Requirement | Where |
|---|---|---|
| 1 | Two-way conversations (customer ↔ staff) | ARCHITECTURE §4 lifecycle |
| 2 | Activities + Issues raised from chat, resolved | ARCHITECTURE §3.4, UI §3 |
| 3 | Multi-company; structure = configuration, not code | ARCHITECTURE §2 tenancy, §3 Node tree |
| 4 | Per-company categorization (departments / panels / 1:1) | ARCHITECTURE §3.2, UI §5 morphs |
| 5 | Tenant-specific contact hierarchies (person-graph) | ARCHITECTURE §3.3 ContactLink + Flipkart mapping |
| 6 | ONE UI for all structures — decisive proposal | UI §1 |
| 7 | Loose coupling to the WhatsApp Gateway | ARCHITECTURE §6 contract |
| 8 | Plan only, seeds implementation repo | This repo — no code exists or is implied |

**Status: PLAN. No code.** These documents seed the implementation repo later.
