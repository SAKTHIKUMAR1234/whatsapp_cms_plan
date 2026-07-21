# WhatsApp Gateway — Architecture & Implementation Blueprint

> **Status**: PLAN (architecture only — no code exists yet).
> **Author role**: architect. Coding agents implement FROM this document.
> **Binding rules baked in**: `~/.claude/instructions/frappe-development.md` + `engineering-protocol.md` — explicit `(connect, read)` timeouts on EVERY outbound HTTP call, framework-first on the Frappe side, no over-engineering, idempotent re-runnable jobs, no silent assumptions, observed E2E testing as definition of done, explicit ordered deploy checklists (Sakthi writes no code and runs every step by hand).
> **Prime directive**: existing consumers (essdee_partners_api, pasarai_rotary, sihma) keep working UNCHANGED wire-wise; the gateway coexists with the old hub; cutover is per-site. Never remove existing flows.

---

## 1. Context & current state

### 1.1 What exists today

`frappe_whatsapp_integration` is a **Frappe hub site** (`whatsapp.site`, the only install) that owns all Meta credentials. N spoke sites call hub REST endpoints to send; Meta's single webhook hits the hub, which forwards each callback to the responsible spoke over HTTP.

**Measured bottleneck (the reason this project exists):**

| Metric | Value |
|---|---|
| Web-tier cost per Meta callback | **150–200 ms** (Frappe bootstrap + uncached account/site doc loads + 2–3 `__Auth` password decrypts + Redis dedup + RQ push) |
| Effective webhook capacity | **~17 req/s** |
| Callbacks per outbound message | **3** (sent / delivered / read) — plus inbound messages |
| Burst observed | **5,000+ callbacks at once** → hub crash |
| Time to merely ACK a 5k burst today | 5,000 ÷ 17 ≈ **294 s (~5 min)** — Meta times out and retries, compounding the flood |
| Per-callback downstream cost | 1 RQ job + ~6–8 SQL reads + 2 INSERT/UPDATE + 2 commits + **1 blocking 30 s-timeout HTTP forward to the spoke** + a full spoke request per callback |

**Other structural defects in the hub** (all fixed by this design):
- No retry on spoke-forward failure → Meta already ACKed → **permanent silent callback loss** when a spoke is down.
- No batching anywhere — everything is per-callback, per-message.
- Dead spoke-identity check (`get_site_by_api_credentials` never called) → any hub credential can send as any account (multi-tenant hole).
- Unsigned webhook payloads accepted when no app secret configured.
- `Hub Webhook Log` grows unbounded (full JSON per callback, no purge).
- Outbound is synchronous per-message in web workers: no queue, no Meta rate-limit handling (429/130429 not special-cased), no retries.
- First-day `Hub Message Count` insert race; duplicate forwards on multi-change payloads.

**Live volume reality check** (hub-site recon 2026-07-21): the hub is a proof-of-concept — 1 WABA, 1 phone number, 1 connected site ("PARTNERS"), **185 webhook log rows all from a single test day (2026-05-21), zero traffic in 14 days**, zero metering rows, 0 background workers running. There is no production stream to size against; sizing targets below come from the stated requirement (5k+ bursts, millions/day) plus current consumer app ceilings (essdee bulk ≈ 50 msg/min, pasarai bulk 5 msg/s, sihma bulk ~10 msg/s → today's whole fleet peaks ≈ 25 msg/s). The design must carry ~1000× today's real load.

### 1.2 What the consumers actually need (wire contracts, from code review)

All three consumer apps funnel through one `hub_client.py` each: synchronous `POST {hub_url}/api/method/frappe_whatsapp_integration.frappe_whatsapp_hub.api.<method>`, header `Authorization: token <key>:<secret>`, JSON body, **timeout 30 s (75 s media in pasarai)**, response read as Frappe envelope `{"message": {...}}` containing `{success, meta_message_id, ...}`. The **module path is hardcoded** in every spoke — so a replacement gateway that serves the SAME paths and envelope needs only a `hub_url` value change in each app's settings. `meta_message_id` returned at send time is the **join key** for later status callbacks in every app — it must be returned synchronously on the sync lane and delivered via `send_result` events on the bulk lane.

Inbound today: hub POSTs raw Meta-shaped payloads one-per-callback to each spoke's `webhook.receive`. sihma processes statuses by `meta_message_id` match; essdee ignores `phone_number_id` for hub-origin payloads (single-account assumption); pasarai processes inline synchronously.

---

## 2. Target architecture

One standalone **Go service** (single binary, systemd) + **Redis** (dedicated instance, AOF) + **PostgreSQL 16** (dedicated instance) + the existing Frappe sites. Management/visibility UI stays in Frappe (`frappe_whatsapp_integration`, new module).

### 2.1 Outbound path (site → gateway → Meta)

```mermaid
flowchart LR
    subgraph Sites["Frappe sites (unchanged code)"]
        A1[essdee_partners_api]
        A2[pasarai_rotary]
        A3[sihma]
    end
    subgraph GW["Go Gateway"]
        C[Compat API<br>same hub paths<br>sync send, 30s]
        B[Bulk API /v1/bulk<br>≤1000 msgs/call<br>202 accepted]
        Q[(PostgreSQL<br>messages table<br>= durable queue)]
        W[Send workers<br>per-number token bucket<br>retry + backoff]
    end
    M[Meta Graph API<br>v24.0]
    A1 & A2 & A3 -->|"token key:secret"| C
    A1 & A2 & A3 -.->|"phase 2 (optional)"| B
    C -->|log row + sync send| Q
    C -->|"1 HTTP call, timeout (5,30)s"| M
    B -->|batch INSERT| Q
    Q --> W
    W -->|"paced, timeout (5,30)s"| M
```

- **Compat lane** (existing apps, zero code change): one message per call, gateway logs it, sends to Meta synchronously inside the request, returns `meta_message_id` in the Frappe envelope. Exactly today's contract. **No gateway-side auto-retry on this lane** (sihma invariant: one API call must never produce duplicate deliveries; the spokes' own retry crons already own retries). **Deliberately unpaced** — compat sends bypass the per-number token bucket (exactly today's behavior; the fleet's compat peak ≈25 msg/s (§1.1) is far below Meta's per-number tier); pacing belongs to the bulk lane (§3.4).
- **Bulk lane** (new, adopted per-app later): site pushes up to 1,000 messages in ONE request with client-generated `client_msg_id` idempotency keys; gateway inserts every message individually (requirement: log each one), returns 202 immediately; background workers send to Meta with per-phone-number rate pacing, retries, and backoff. Results flow back through the status-sync channel as `send_result` events.

### 2.2 Webhook + sync path (Meta → gateway → sites)

```mermaid
flowchart LR
    M[Meta webhook<br>3 callbacks/msg<br>5k+ bursts]
    subgraph GW["Go Gateway"]
        H["HTTP handler<br>HMAC verify (in-mem secret)<br>RPUSH raw → 200 OK<br>~1ms, no parsing"]
        R[(Redis LIST<br>wagw:wh:q<br>AOF everysec)]
        S[/Disk spool<br>fallback when<br>Redis down/]
        F["Flusher (1 goroutine)<br>LRANGE 1000 → parse →<br>explode → batch INSERT<br>ON CONFLICT → LTRIM"]
        P[(PostgreSQL<br>callbacks table<br>daily partitions)]
        Y["Site-sync ticker (2 min)<br>claim ≤300/batch per site<br>POST bulk-ingest<br>timeout (10,60)s, retry ∞"]
        PT["Passthrough forwarder<br>(unmigrated phones →<br>old hub, unchanged)"]
    end
    subgraph Site["Each Frappe site"]
        I["bulk_ingest endpoint<br>dedupe batch_id →<br>log + enqueue 1 job → 200"]
        J["1 background job<br>bulk status UPDATEs<br>+ existing inbound processors"]
    end
    OldHub[Old hub<br>whatsapp.site]
    M --> H --> R --> F --> P --> Y --> I --> J
    H -.->|Redis down| S -.-> F
    F -.->|"phone not migrated"| PT --> OldHub
```

Requirement 6 nuance: site resolution (`phone_number_id` → site) happens **at flush time** from an in-memory map (refreshed every 60 s from the accounts table) — cheaper than doing it in the cron; the 2-min sync cron **re-resolves any rows still NULL** (covers accounts registered after the callback arrived). Both moments covered.

---

## 3. Component specs — Go gateway

### 3.0 Stack & layout (keep it boring)

- Go ≥1.22, **stdlib `net/http`** with method-pattern ServeMux (no web framework), `pgx/v5` (batching + `CopyFrom`), `go-redis/v9`, stdlib `log/slog` structured JSON logs with correlation IDs (`req_id`, `batch_id`, `callback_id`). No ORM, no DI framework, no message broker — Redis LIST + Postgres ARE the queue.
- Single binary `wagateway`; config from environment (12-factor; systemd `EnvironmentFile=/etc/wagateway/env`). Secrets (`DATABASE_URL`, `REDIS_URL`, `ENCRYPTION_KEY` 32-byte for AES-GCM at-rest token encryption, `ADMIN_API_KEY/SECRET`) never in the repo.
- One process, two listeners:
  - `:8081` public (nginx-proxied, TLS): `/webhook/meta` only.
  - `:8082` private (nginx allowlist / VPN): compat API, `/v1/*`, `/admin/v1/*`, `/healthz`, `/metrics` (Prometheus).
- Server timeouts (inbound): `ReadHeaderTimeout 5s`, `ReadTimeout 30s` (120 s on media routes only), `WriteTimeout 60s`, `IdleTimeout 90s`, body caps: webhook 1 MB, compat 32 MB (base64 media), `/v1/bulk` 10 MB.
- Suggested layout for implementers:

```
wagateway/
  cmd/wagateway/main.go
  internal/webhook/     # handler + verifier
  internal/flush/       # redis→pg flusher
  internal/sender/      # outbound workers + rate limit
  internal/sync/        # site-sync ticker + passthrough
  internal/compat/      # hub-compatible API handlers
  internal/bulkapi/     # /v1 endpoints
  internal/admin/       # admin API
  internal/store/       # pgx queries, migrations (golang-migrate or embedded SQL)
  internal/auth/        # key/secret validation + cache
  internal/meta/        # Meta Graph client (the ONLY module that talks to Meta)
```

`internal/meta` is the third-party adapter (engineering-protocol §C): every Meta call goes through it, every call has an explicit `http.Client` timeout, and it maps Meta error codes to a typed result (`retryable`, `rate_limited`, `permanent`).

### 3.1 Webhook receiver (the ~1 ms hot path)

`GET /webhook/meta` — Meta subscription verify: match `hub.verify_token` against in-memory account config, echo `hub.challenge` as plain text. 403 otherwise.

`POST /webhook/meta` — per request, in order, **nothing else**:
1. Read body (cap 1 MB).
2. **HMAC-SHA256 verify** `X-Hub-Signature-256` against the configured app secret(s) held **in memory** (few Meta apps → try each; ~10 µs). Invalid/missing signature → `401` and drop (Meta only retries non-2xx from real Meta; forgers get nothing). Strict by default; per-account `allow_unsigned` flag exists only for debugging and defaults OFF (fixes the old accept-unsigned hole).
3. Byte-dedup: `SET wagw:dedup:<sha256(body)> 1 NX EX 600` — duplicate → `200` immediately (fail-open if Redis errors).
4. `RPUSH wagw:wh:q <envelope>` where envelope = `{"rx": <unix_ms>, "b": <raw body string>}`. **No JSON parsing of the Meta payload here.**
5. Return `200 {"status":"ok"}`.

Budget: HMAC ~10 µs + 2 Redis round-trips ~100–200 µs → **p50 well under 1 ms app time, p99 < 5 ms**. Handler does zero DB work, zero doc loads, zero decrypts.

**Redis-down fallback**: on RPUSH error, append the envelope as a JSON line to a local spool file (`/var/lib/wagateway/spool/wh-<date>.jsonl`, batched fsync ~100 ms) and still return 200. The flusher drains spool files (oldest first) whenever they exist. Only if BOTH Redis and disk fail → `503` → Meta retries with its own backoff (retries continue for up to ~7 days).

### 3.2 Redis usage — key shapes & flush strategy

| Key | Type | Purpose | Lifecycle |
|---|---|---|---|
| `wagw:wh:q` | LIST | raw webhook envelope buffer | RPUSH by handler; drained by flusher |
| `wagw:dedup:<sha256>` | STRING | byte-identical Meta retry dedup | `NX EX 600` |
| `wagw:flush:lock` | STRING | single-flusher guard (belt & braces on restart overlap) | `NX EX 30`, refreshed |

Redis config: **dedicated instance** (NOT the bench's Frappe Redis — isolation is the whole point), `appendonly yes`, `appendfsync everysec`, `maxmemory 2gb`, `maxmemory-policy noeviction` (queue must never be evicted; overflow goes to disk spool via RPUSH error path).

**Flush strategy — at-least-once, loss-window ≈ 0:**
```
loop (every 250 ms, or immediately while queue non-empty):
  items = LRANGE wagw:wh:q 0 999          # READ without removing
  if empty: drain one spool file chunk instead
  parse each envelope → explode into event rows (see 3.3; received_at := envelope.rx)
  one txn: multi-row INSERT ... ON CONFLICT DO NOTHING (≤1000 rows/stmt)
           + rank-guarded UPDATE of matching messages rows
  COMMIT
  LTRIM wagw:wh:q len(items) -1           # remove EXACTLY the processed count, ONLY after commit
```
The trim count must be exactly `len(items)`: LRANGE may return fewer than 1,000, and envelopes RPUSHed during the PG transaction sit at indexes ≥ `len(items)` — a fixed `LTRIM 1000 -1` would silently discard ACKed callbacks that never reached PG. Crash between INSERT and LTRIM → rows re-read next loop → `ON CONFLICT DO NOTHING` dedupes — which works only because the flusher sets each row's `received_at` from the envelope's `rx` (deterministic; never `now()`), so a re-flush reproduces identical rows that collide on the partitioned unique indexes (§4.1). Single flusher goroutine ⇒ no concurrent-reader races. Redis hard-crash worst case = 1 s of ACKed envelopes (AOF everysec) — consequence is only statuses stuck one state behind, visible in the dashboard; accepted and documented.

### 3.3 Event explosion (inside the flusher)

Parse the Meta body once; for each `entry[].changes[]`:
- `value.statuses[]` → one row per status: `kind='status'`, `wamid=statuses[].id`, `status ∈ sent|delivered|read|failed`, `raw` = the single status object (~300–500 B, includes `timestamp`, `errors[]`, `conversation`, `pricing`).
- `value.messages[]` → one row per inbound message: `kind='inbound'`, `wamid=messages[].id`, `raw` = the `value` fragment trimmed to this message + `contacts[]` + `metadata` (media ids preserved — sites download via the compat `media.download_media`).
- `field == "message_template_status_update"` (and related template fields) → `kind='template_status'`, `raw` = the change value.
- Unparseable / unknown shape → `kind='unknown'`, full body in `raw`, site NULL — never dropped, surfaced in dashboard.

Site resolution: in-memory `phone_number_id → (account_id, site_id, mode)` map, refreshed every 60 s. Unknown phone → `site_id NULL` (sync cron re-resolves later; dashboard shows count).

**Passthrough mode** (coexistence — see §9): if the resolved account's mode is `passthrough`, the flusher does NOT create sync rows; a forwarder goroutine POSTs the original raw body byte-for-byte — **forwarding the original `X-Hub-Signature-256` header verbatim** (today's hub happens to skip verification when the header is absent; do not depend on that) — to the old hub's webhook URL (`https://whatsapp.site/api/method/...webhook.webhook`), timeout `(5, 30)s`, retry ×3 with backoff, then park in `callbacks` as `kind='passthrough_failed'` for redrive. This makes per-site cutover possible even though Meta's webhook subscription is **per Meta App, not per phone number**.

Duplicate/out-of-order handling is rank-based everywhere, one total order: `queued=0 < sending=1 < sent=2 < delivered=3 < failed=4 < read=5` — this encodes "failed overrides any non-read state" directly (`failed=4` beats every rank below it; `read=5` is terminal and never downgraded). Both the gateway `messages` UPDATE and the Frappe-side bulk UPDATE only ever move rank upward (`read` arriving before `delivered` ⇒ `delivered` is a no-op).

### 3.4 Outbound send worker (bulk lane)

- Claim loop per worker (pool of 16):
  `SELECT ... FROM messages WHERE status='queued' AND next_attempt_at <= now() ORDER BY id LIMIT 100 FOR UPDATE SKIP LOCKED` → set `status='sending', claimed_at=now()` → commit → send (never hold a txn across the HTTP call — engineering-protocol B2).
- **Rate limiting**: token bucket **per phone_number_id**, default 20 msg/s, configurable per account (Meta default tier is 80 msg/s per number; raise after observing quality rating). On Meta error `130429` (throughput) or HTTP 429: halve the bucket rate for 60 s and requeue the message.
- **Meta call**: `POST https://graph.facebook.com/v24.0/{phone_number_id}/messages`, `http.Client` timeout **connect 5 s / total 30 s** (media upload 60 s, media download 60 s, template APIs 30 s) — NO exceptions, per the bench's hard rule.
- **Retry policy** (bulk lane only):
  - Retryable (429/130429/131056 pair-rate/5xx/connect-refused): backoff 30 s → 2 m → 10 m → 30 m → 2 h, max 5 attempts, then `status='failed'` with full error JSON.
  - Permanent (invalid number 131026, template errors 132xxx, auth 190, param errors 100): fail immediately, no retry.
  - **Ambiguous timeout** (request sent, no response — Meta MAY have accepted; Cloud API has no idempotency key): exactly ONE retry after 5 min, flagged `ambiguous_retry=true` in the error JSON so a rare duplicate delivery is explainable. Connection failures *before* the request body was written are safe to retry normally.
- On success: `status='sent'`, store `meta_message_id`, and INSERT a `callbacks` row `kind='send_result'` (site learns the wamid via the sync channel). On permanent failure: same with `status='failed'` + error.
- Crash sweep: `status='sending' AND claimed_at < now()-5min AND meta_message_id IS NULL` → back to `queued` (attempt counter intact).

### 3.5 Site-sync worker (the 300× lever)

Ticker every **120 s** (configurable), plus an immediate kick when the flusher inserts rows for an idle site. Per enabled `mode='batch'` site (≤4 sites in parallel):

1. Re-resolve any `site_id IS NULL` rows against the refreshed account map.
2. Claim: `UPDATE callbacks SET claimed_at=now(), batch_id=$uuid WHERE id IN (SELECT id FROM callbacks WHERE site_id=$s AND synced_at IS NULL AND claimed_at IS NULL ORDER BY id LIMIT 300) RETURNING ...` — **window = 300** per batch (requirement), ordered chronologically. Insert a `sync_batches` row (frozen membership ⇒ a retried batch is byte-identical ⇒ site-side dedupe by `batch_id` is sufficient).
3. POST to the site's bulk-ingest endpoint (§5.4), `Authorization: token <site api user key:secret>`, timeout **connect 10 s / total 60 s** (the site only logs + enqueues — should answer in 1–2 s).
4. `2xx {"success": true}` → `synced_at=now()` on all rows, batch `delivered`. Anything else → clear `claimed_at`, bump `sync_attempts`, batch backoff 1 m → 2 m → 5 m → 15 m → 30 m → then hourly **forever** (rows are durable; nothing is ever dropped). After 48 h of failures the batch is flagged `stalled` in the dashboard + alert. Manual redrive button.
5. Loop per site up to 20 batches per tick (6,000 events/site/tick ⇒ ceiling 4.3 M events/site/day at the default cadence) — keeps lag ≈ one tick (2–4 min) ≪ the 10-min allowance.
6. Stale claims (`claimed_at < now()-10min`, not synced) are reclaimed automatically (gateway restart safety).

Retention: daily partitions; a daily task creates tomorrow's partitions and drops `callbacks` partitions > 30 days and `messages` partitions > 90 days (instant `DROP TABLE`, no big DELETEs); the same task DELETEs `msg_idempotency` rows older than the messages retention (non-partitioned by design — it is §5.2's replay guard — and small enough for a plain DELETE). Defaults pending Sakthi's answer (§10 Q3).

### 3.6 Auth design (site → gateway)

- Same wire semantics as Frappe: `Authorization: token <api_key>:<api_secret>`.
- Gateway owns its credential registry (`sites` table), provisioned from the Frappe management UI via the admin API. `api_secret` stored as **SHA-256 hash** (gateway never needs the plaintext back; random 32-byte secrets make offline brute-force moot — no bcrypt cost on a hot path).
- **Validate then cache** (the requirement, verbatim): in-process map `api_key → {site_id, secret_hash, enabled, expires}`, TTL **300 s**; on miss → one SELECT → cache. Compare with `crypto/subtle.ConstantTimeCompare`. Failed/disabled → negative-cache 60 s (throttles brute force).
- **Revocation**: disabling/rotating in the Frappe UI pushes `PUT /admin/v1/sites/{name}` AND `POST /admin/v1/cache/invalidate` → immediate; the 300 s TTL is the backstop if the push fails.
- **Tenant isolation (fixes the hub's dead-code hole)**: every compat/bulk request's `account_name` is checked against `accounts.site_id == authenticated site_id` → `403` on mismatch. A site can only ever send via, and read media of, its own accounts.
- Admin API uses a separate admin key pair + nginx IP allowlist. Meta-facing auth is HMAC only (§3.1).

---

## 4. Durable DB decision

The DB is: a high-insert event log (callbacks), a work queue (outbound messages, sync claiming), and a short-retention archive. Millions of rows/day, batch reads, no complex OLTP.

| Criterion | **PostgreSQL 16** | MariaDB (bench's engine) | SQLite (WAL) | ClickHouse / Kafka |
|---|---|---|---|---|
| Bulk insert path | `COPY`/pgx batch, 30–50k rows/s easily | multi-row INSERT ~20–30k rows/s — fine | fine single-writer | excellent but wrong shape |
| Queue claiming | `FOR UPDATE SKIP LOCKED` (mature) | supported ≥10.6 (newer, less battle-tested) | none (app-level locks) | n/a |
| Upsert/dedup | `ON CONFLICT DO NOTHING` incl. partial unique indexes | `ON DUPLICATE KEY` (no partial indexes) | ON CONFLICT | n/a |
| JSON payloads | JSONB, indexable | JSON = longtext + functions | text | columns |
| Retention | declarative daily partitions, instant drop | partitioning OK, clunkier DDL | manual | TTL native |
| Ops burden | one new service | **must be a SEPARATE instance anyway** (sharing the bench MariaDB re-couples gateway load to the sites — defeats the project) ⇒ a new service either way; only familiarity remains | zero, but backup/HA/concurrent-access ergonomics poor | heavy new infra, no queue/OLTP semantics (CH) or gross overkill (Kafka) |
| Go driver | pgx — batching, CopyFrom, native | go-sql-driver — fine, no COPY | mattn/cgo | — |

**Verdict: PostgreSQL 16, dedicated instance.** Honest reasoning: MariaDB *could* do this job — the workload isn't exotic — but its only real advantage ("already in the stack") evaporates because the gateway **must not** share the Frappe database instance, so a new DB service exists either way. Given that, PostgreSQL wins on every technical axis that this workload actually touches: pgx `CopyFrom` for the flusher, `ON CONFLICT DO NOTHING` with **partial unique indexes** for callback dedup, mature `FOR UPDATE SKIP LOCKED` for both worker queues, JSONB for raw payloads, and declarative daily partitions that make retention a metadata `DROP` instead of a multi-GB `DELETE`. It also matches Sakthi's instinct. SQLite rejected (single-writer + ops ergonomics for a long-running service with backups/inspection), ClickHouse/Kafka rejected (wrong tool / over-engineering at this scale — engineering-protocol §C: no speculative infra).

### 4.1 Schema (PostgreSQL)

```sql
CREATE TABLE sites (
  id            serial PRIMARY KEY,
  name          text UNIQUE NOT NULL,           -- "PARTNERS", "SIHMA", "PASARAI"
  base_url      text NOT NULL,
  ingest_path   text NOT NULL,                  -- app-specific bulk_ingest method path
  api_key       text UNIQUE NOT NULL,           -- site→gateway auth
  secret_hash   bytea NOT NULL,                 -- sha256(api_secret)
  push_key      text NOT NULL,                  -- gateway→site auth (site API user key)
  push_secret   bytea NOT NULL,                 -- AES-GCM encrypted
  enabled       boolean NOT NULL DEFAULT true,
  created_at    timestamptz NOT NULL DEFAULT now()
);

CREATE TABLE accounts (
  id              serial PRIMARY KEY,
  name            text UNIQUE NOT NULL,          -- the account_name sites pass
  site_id         int NOT NULL REFERENCES sites(id),
  waba_id         text NOT NULL,
  phone_number_id text UNIQUE NOT NULL,          -- 1 phone → 1 site (preserved invariant)
  access_token    bytea NOT NULL,                -- AES-GCM encrypted
  app_secret      bytea NOT NULL,                -- AES-GCM encrypted (HMAC verify)
  verify_token    text NOT NULL,
  send_rate       int  NOT NULL DEFAULT 20,      -- msg/s token bucket
  mode            text NOT NULL DEFAULT 'batch', -- 'batch' | 'passthrough'
  allow_unsigned  boolean NOT NULL DEFAULT false,
  enabled         boolean NOT NULL DEFAULT true
);

CREATE TABLE messages (                          -- outbound log + bulk-lane queue
  id              bigint GENERATED ALWAYS AS IDENTITY,
  site_id         int  NOT NULL,
  account_id      int  NOT NULL,
  client_msg_id   text NOT NULL,                 -- site's idempotency key (bulk); gateway-generated ("compat-<uuid>") on the compat lane
  lane            text NOT NULL,                 -- 'compat' | 'bulk'
  to_number       text NOT NULL,
  kind            text NOT NULL,                 -- text|template|template_document|media|interactive
  payload         jsonb NOT NULL,                -- normalized send request
  status          text NOT NULL DEFAULT 'queued',-- queued|sending|sent|failed|delivered|read
  status_rank     smallint NOT NULL DEFAULT 0,
  meta_message_id text,
  error           jsonb,
  attempts        smallint NOT NULL DEFAULT 0,
  next_attempt_at timestamptz NOT NULL DEFAULT now(),
  claimed_at      timestamptz,
  created_at      timestamptz NOT NULL DEFAULT now(),
  sent_at         timestamptz,
  PRIMARY KEY (id, created_at)
) PARTITION BY RANGE (created_at);               -- daily partitions
CREATE UNIQUE INDEX ux_msg_site_client ON messages (site_id, client_msg_id, created_at);
CREATE INDEX ix_msg_queue ON messages (status, next_attempt_at) WHERE status = 'queued';
CREATE INDEX ix_msg_wamid ON messages (meta_message_id) WHERE meta_message_id IS NOT NULL;

CREATE TABLE msg_idempotency (                   -- NON-partitioned: the /v1/bulk replay guard (§5.2)
  site_id       int  NOT NULL,
  client_msg_id text NOT NULL,
  msg_id        bigint NOT NULL,                 -- the messages.id it resolved to
  created_at    timestamptz NOT NULL DEFAULT now(),
  PRIMARY KEY (site_id, client_msg_id)           -- real cross-day uniqueness, safe under concurrent replays
);

CREATE TABLE callbacks (                         -- webhook events + send_results → the sync feed
  id              bigint GENERATED ALWAYS AS IDENTITY,
  phone_number_id text,
  site_id         int,                           -- NULL until resolved
  kind            text NOT NULL,                 -- status|inbound|template_status|send_result|unknown|passthrough_failed
  wamid           text,
  status          text,                          -- for kind=status / send_result
  client_msg_id   text,                          -- for kind=send_result
  raw             jsonb NOT NULL,
  received_at     timestamptz NOT NULL DEFAULT now(), -- webhook rows: flusher ALWAYS sets envelope.rx (§3.2), never now()
  batch_id        uuid,
  claimed_at      timestamptz,
  synced_at       timestamptz,
  sync_attempts   smallint NOT NULL DEFAULT 0,
  PRIMARY KEY (id, received_at)
) PARTITION BY RANGE (received_at);              -- daily partitions
CREATE UNIQUE INDEX ux_cb_status  ON callbacks (wamid, status, received_at) WHERE kind = 'status';
CREATE UNIQUE INDEX ux_cb_inbound ON callbacks (wamid, received_at)         WHERE kind = 'inbound';
CREATE INDEX ix_cb_unsynced ON callbacks (site_id, id) WHERE synced_at IS NULL;

CREATE TABLE sync_batches (
  batch_id    uuid PRIMARY KEY,
  site_id     int NOT NULL,
  event_count int NOT NULL,
  status      text NOT NULL DEFAULT 'pending',   -- pending|delivered|stalled
  attempts    smallint NOT NULL DEFAULT 0,
  last_error  text,
  created_at  timestamptz NOT NULL DEFAULT now(),
  delivered_at timestamptz
);
```

Partition-key columns are appended to the unique indexes because PG requires it — so they only collide on rows with an **identical** timestamp, not merely the same day. They are therefore exactly one thing: the re-flush guard. Because the flusher sets `received_at := envelope.rx` (deterministic, §3.2), a crash-and-re-flush of the same envelope reproduces identical rows and `ON CONFLICT DO NOTHING` dedupes; they are NOT a general replay guard. Dedupe story per kind: `status`/`inbound` → ingress byte-dedup (600 s) catches fast Meta retries; a post-TTL redelivery inserts a new row whose sync is neutralized site-side (rank-guarded UPDATE for `status`, wamid-exists skip for `inbound` — §5.4). `send_result` → no index needed: the row is written in the same transaction as the message's terminal `status` UPDATE, whose `WHERE status='sending'` state-machine guard makes it exactly-once. `template_status`/`unknown` → no natural key; rare post-TTL duplicates tolerated because template handlers apply an absolute status idempotently and `unknown` is diagnostic-only, never processed as an action. `/v1/bulk` replay idempotency lives in the non-partitioned `msg_idempotency` table (§5.2) — NOT in `ux_msg_site_client`.

---

## 5. API contracts (exact JSON)

Conventions: compat endpoints mimic Frappe (`{"message": {...}}` envelope, HTTP 200 with `success:false` for Meta-side failures — the spokes parse exactly this today). New `/v1` + `/admin/v1` endpoints return bare JSON with truthful HTTP status codes and error shape `{"error": {"code": "...", "detail": "..."}}`. Auth on everything except the Meta webhook: `Authorization: token <key>:<secret>`.

### 5.1 Compat surface (site → gateway) — MUST match the hub byte-for-byte

Served at `POST /api/method/frappe_whatsapp_integration.frappe_whatsapp_hub.api.<method>` (the path every spoke hardcodes). Requests/responses exactly as the three code reviews documented; summary:

| Method | Request keys | Success response (`message` envelope) |
|---|---|---|
| `send.send_text` | `to_number, message, account_name, context_message_id?` | `{"success": true, "meta_message_id": "wamid...", "hub_message_id": "<gateway msg id>"}` |
| `send.send_template` | `to_number, template_name, language_code, body_variables (JSON-str), header_variables?, account_name` | same |
| `send.send_template_with_document` | `+ document_id? \| document_url?, document_filename?, header_format: document\|image\|video` | same |
| `send.send_media` | `to_number, media_type, media_id? \| media_url?, caption?, filename?, account_name` | same |
| `send.send_interactive` | `to_number, interactive_type: button\|list, body_text, buttons?, list_sections?, list_button_text?, header_text?, footer_text?, account_name` | same |
| `media.upload_media` | `account_name, file_content_b64, content_type, filename` | `{"success": true, "media_id": "..."}` (≤75 s) |
| `media.download_media` | `account_name, media_id` | `{"success": true, "content_b64": "...", "mime_type": "..."}` |
| `media.get_media_url` | `account_name, media_id` | `{"success": true, "url": "...", "mime_type": "..."}` |
| `templates.sync_templates_from_meta` | `account_name` | `{"synced": <N>, "data": [<Meta template shapes>]}` — NO `success` key (sihma reads `data`; pasarai tolerates list/`data`) |
| `templates.create_template` † | `template_data` (JSON **string** of the Meta-shaped template) + `account_name` | `{"success": true, "template_id": "..."}` (consumers read `template_id`, falling back to `id`) |

† `create_template` does not exist on the real hub today — the consumer flow is dead against it. The gateway implements the consumer-observed wire contract above (what the spokes actually send and read); that contract is the binding spec.

Send-success divergence (deliberate): the old hub also returns `response` — the full Meta reply body — on success. The gateway **drops `response`** (no consumer reads it) and **adds `hub_message_id`**. This is intentional; implementers must not "fix" it back to the hub's shape.

Failure shape (all send methods): `{"success": false, "error": "...", "meta_error": {...}, "request_payload": {...}, "status_code": 4xx}` — sihma persists this whole dict; keep every key.

### 5.2 Bulk send (site → gateway) — NEW

`POST /v1/bulk`
```json
{
  "account_name": "PARTNERS-MAIN",
  "messages": [
    {"client_msg_id": "WBM-00071-017", "type": "template",
     "to_number": "9198xxxxxxxx", "template_name": "order_update",
     "language_code": "en", "body_variables": ["Sakthi", "SO-1042"],
     "header_variables": [], "document_id": null, "header_format": null},
    {"client_msg_id": "WBM-00071-018", "type": "text",
     "to_number": "9197xxxxxxxx", "message": "hello", "context_message_id": null}
  ]
}
```
Limits: ≤1,000 messages, body ≤10 MB, `account_name` overridable per message. Response `202`:
```json
{
  "accepted": 998, "duplicates": 1, "rejected": 1,
  "results": [
    {"client_msg_id": "WBM-00071-017", "gateway_msg_id": 918273, "status": "queued"},
    {"client_msg_id": "WBM-00071-018", "gateway_msg_id": 911001, "status": "duplicate"},
    {"client_msg_id": "WBM-00071-019", "status": "rejected", "error": "invalid to_number"}
  ]
}
```
Idempotent: the replay guard is an application-level check against the NON-partitioned `msg_idempotency` table (§4.1) — `PRIMARY KEY (site_id, client_msg_id)`, inserted in the same transaction as the message row; a conflict returns the existing row's state as `"duplicate"`, never double-queuing. The partitioned `ux_msg_site_client` index cannot carry this guarantee (its key includes `created_at`, so it only rejects duplicates bearing an identical timestamp). Send outcomes arrive later as `send_result` events (§5.4) — the site sets `meta_message_id` then.

### 5.3 Meta → gateway webhook (as consumed)

`POST /webhook/meta`, header `X-Hub-Signature-256: sha256=<hmac-hex-of-raw-body>`. Fields the gateway reads (everything else passes through untouched inside `raw`):
```json
{
  "object": "whatsapp_business_account",
  "entry": [{
    "id": "<waba_id>",
    "changes": [{
      "field": "messages",                       // also: message_template_status_update etc.
      "value": {
        "metadata": {"phone_number_id": "981037348424294", "display_phone_number": "..."},
        "contacts": [{"wa_id": "9198...", "profile": {"name": "..."}}],
        "messages": [{"id": "wamid.IN...", "from": "9198...", "type": "text|image|document|interactive|button|...", "timestamp": "1753...", "text": {"body": "..."}}],
        "statuses": [{"id": "wamid.OUT...", "status": "sent|delivered|read|failed",
                       "timestamp": "1753...", "recipient_id": "9198...",
                       "errors": [{"code": 131026, "title": "..."}]}]
      }
    }]
  }]
}
```
Response: `200 {"status":"ok"}` (≈1 ms) | `401` bad signature | `503` only when Redis AND disk spool both fail.

### 5.4 Gateway → site bulk sync AND the Frappe bulk-ingest endpoint (one contract)

`POST {site.base_url}/api/method/<app-specific ingest path>` — e.g. `essdee_partners_api.whatsapp_integration.api.gateway_ingest.bulk_ingest`. Auth: site API user token. Gateway timeout `(10, 60)s`.

```json
{
  "batch_id": "7f9c2a4e-2b1d-4c1e-9a77-0e51c2f0a111",
  "site": "PARTNERS",
  "gateway_sent_at": "2026-07-21T10:14:02Z",
  "event_count": 300,
  "events": [
    {"callback_id": 184532, "kind": "status", "phone_number_id": "9810...",
     "wamid": "wamid.OUT-abc", "status": "delivered", "timestamp": 1753092841,
     "errors": [], "raw": { "...the single Meta status object..." }},
    {"callback_id": 184533, "kind": "inbound", "phone_number_id": "9810...",
     "wamid": "wamid.IN-xyz",
     "raw": { "metadata": {...}, "contacts": [...], "messages": [ {...one message...} ] }},
    {"callback_id": 184534, "kind": "send_result",
     "client_msg_id": "WBM-00071-017", "wamid": "wamid.OUT-def",
     "status": "sent", "error": null},
    {"callback_id": 184535, "kind": "template_status",
     "raw": {"event": "APPROVED", "message_template_name": "order_update",
              "message_template_language": "en", "reason": null}}
  ]
}
```
Events are ordered by `callback_id` (chronological). `kind=inbound` `raw` is exactly the Meta `value` shape the apps' existing `inbound_processor` code already parses — deliberate, so adapters are thin.

**Required site behavior** (identical pattern in all three apps):
1. Frappe token auth (normal whitelist, `allow_guest` NEVER); permission-gate to the dedicated gateway API user's role.
2. Dedupe on `batch_id` (unique field on the app's Webhook Log doctype): duplicate → return the success response again (idempotent replay), do nothing.
3. Insert ONE log row (raw batch JSON) + `frappe.enqueue(process_gateway_batch, queue="short", job_id=f"wagw::{batch_id}", deduplicate=True, enqueue_after_commit=True)`.
4. Return immediately — target < 2 s:
```json
{"message": {"success": true, "batch_id": "7f9c2a4e-...", "received": 300, "duplicate": false}}
```
5. The job processes IN BULK (this is the 300× win): group `status` events by target status → per group ONE rank-guarded query, e.g. `UPDATE \`tabWhatsApp Message\` SET status='Delivered' WHERE meta_message_id IN (...) AND status IN ('Queued','Sent')` (failed events processed individually to store `error_log`); `send_result` → one query per group matching `client_msg_id` → set `meta_message_id` + status; `inbound` → MANDATORY duplicate guard first: skip any event whose `wamid` already exists in the app's message doctype (Meta redelivers for up to ~7 days — far past the gateway's 600 s byte-dedup — and neither essdee's `create_inbound_message` nor sihma's `_process_inbound_message` checks wamid today; without this skip a replay creates duplicate customer rows and double bot auto-replies), then loop the app's EXISTING `create_inbound_message` (fine — it's in a worker); `template_status` → the app's existing template-status handler; unknown kinds → log + skip (forward compatible). Throttle realtime publishes (one summary event per batch, or per touched conversation — not 300 socket emits). Processing errors are caught per-event, logged with the correlation IDs, and NEVER fail the batch (the batch was already ACKed; site-side errors are site-side bugs to fix, not reasons to re-deliver 300 events).

### 5.5 Admin API (Frappe management UI → gateway)

All under `/admin/v1`, admin token, nginx IP-allowlisted, every Frappe-side call with timeout `(5, 15)s`:
- `PUT /admin/v1/sites/{name}`, `PUT /admin/v1/accounts/{name}`, `DELETE` same — upsert config (push-on-save from doctypes).
- `POST /admin/v1/cache/invalidate` — auth/account cache bust.
- `GET /admin/v1/stats?window=24h` → `{queue_depth_redis, unsynced_by_site, oldest_unsynced_age_s, outbound_by_status, sends_today_by_site, batches: {pending, stalled}, callbacks_today}`.
- `GET /admin/v1/messages?site=&status=&limit=&before_id=` / `GET /admin/v1/callbacks?...` / `GET /admin/v1/batches?status=stalled` — paginated (server-enforced max 200).
- `POST /admin/v1/batches/{batch_id}/redrive`, `POST /admin/v1/messages/{id}/retry`.
- `GET /healthz` (Redis ping + PG ping + flusher heartbeat), `GET /metrics` (Prometheus).

---

## 6. Frappe-side changes per app

Standing rules applied: smallest standard change; controller/whitelist patterns; every endpoint permission-gated; no core overrides; **nothing existing is removed** — old webhook.receive endpoints, retry crons, hub settings all stay (they are the rollback path and serve the old hub during coexistence).

### 6.1 `frappe_whatsapp_integration` (management + visibility UI — new module `gateway_admin`)

The existing `frappe_whatsapp_hub` module is **untouched** (it keeps serving passthrough-mode sites until the last cutover; then LEGACY-OFF, never deleted).

New app-owned doctypes (ship via normal migrate — no fixtures needed):
- **WA Gateway Settings** (Single): `gateway_url`, `admin_api_key`, `admin_api_secret` (Password), `enabled`; buttons *Test Connection*, *Push All Config*.
- **WA Gateway Site**: `site_name`, `base_url`, `ingest_path`, `api_key`, `api_secret` (Password — plaintext shown once for pasting into the consumer site; gateway stores only the hash), `push_key`/`push_secret` (Password — the site-side API user the gateway posts batches as), `mode` (Select: Batch/Passthrough), `enabled`.
- **WA Gateway Account**: `account_name`, `site` (Link), `waba_id`, `phone_number_id`, `access_token` (Password), `app_secret` (Password), `verify_token`, `send_rate` (Int, default 20), `mode` (Batch/Passthrough), `enabled`.
- Controllers: `on_update`/`on_trash` → push to `/admin/v1/...` with timeout `(5, 15)s`; failure → `frappe.msgprint` with the error (config push is admin-interactive; no silent retry loop).
- **WhatsApp Gateway Dashboard** (Page): renders `/admin/v1/stats` + stalled batches + failed messages + unresolved callbacks via whitelisted server-side proxy methods (each `frappe.has_permission`-gated to System Manager, each with `(5, 15)s` timeouts). No new role (System Manager gates it — no over-engineering).

### 6.2 `essdee_partners_api`

- **NEW** `whatsapp_integration/api/gateway_ingest.py`: `bulk_ingest` endpoint + `process_gateway_batch` job per §5.4. Adapters reuse `inbound_processor.process_inbound_message_entry`, `update_message_status` (replaced by grouped rank-guarded UPDATEs for bulk), `_apply_template_status_update`. `send_result` handler matches `WhatsApp Bulk Message Item`/`AI WhatsApp Queue` rows by `client_msg_id` convention (phase 2).
- **WhatsApp Webhook Log** doctype: add fields `batch_id` (Data, Unique) + `source` (Data) — app-owned JSON edit, needs migrate.
- Settings: `SD WhatsApp Hub Settings.hub_url` → gateway URL (manual UI value change, no code).
- Unchanged: `hub_client.py`, `outbound_sender.py`, all crons (bulk/AI-queue/poll/retry), old `webhook.receive`, Personal WhatsApp path.
- **Phase 2 (optional, after cutover, separate job)**: switch `bulk.py`, `ai_queue.py`, `poll.py` to ONE `/v1/bulk` call per tick instead of per-message sends with `time.sleep(1)`.

### 6.3 `pasarai_rotary`

- Same **NEW** `gateway_ingest.py` pattern (thin — reuses `inbound_processor._handle_status`-equivalent logic as grouped UPDATEs + `_handle_inbound` per message). `WhatsApp Webhook Log` + `batch_id` unique field (migrate).
- `WhatsApp Hub Settings.hub_url` → gateway URL (manual UI step).
- Unchanged: `hub_client.py` (hardcoded module path now served by the gateway), bulk runner (5 msg/s pacing still fine on the compat lane), `message_retry` cron, old `webhook.receive`.
- Phase 2 optional: `run_bulk` → `/v1/bulk`.

### 6.4 `sihma`

- Same **NEW** `gateway_ingest.py` pattern; status groups update `Sihma WhatsApp Message`; inbound reuses `conversations.create_inbound_message`; template events reuse the existing handlers. `WhatsApp Webhook Log` + `batch_id` unique field (migrate).
- `Sihma WA Hub Settings.hub_url` → gateway URL (manual UI step).
- **Invariant honored**: compat lane never auto-retries → one `send_receipt_whatsapp` call still produces at most one delivery; idempotency stamps (`whatsapp_receipt_sent_at`) keep working untouched.
- Unchanged: all receipt/invoice/campaign/payment-link flows, `hub_client.py`.

---

## 7. Failure modes & responses

| # | Failure | Behavior | Data loss? |
|---|---|---|---|
| 1 | **Meta down / 5xx on send** | Compat lane: `success:false` returned to caller within 30 s (site's own retry crons take over — today's behavior). Bulk lane: retry w/ backoff (§3.4), then `failed` + `send_result` event to the site. | No |
| 2 | **Meta webhook silence** | Nothing to do — Meta's side. Dashboard shows callbacks/min going to zero. | — |
| 3 | **Target site down** | Batches retry 1m→2m→5m→15m→30m→hourly forever; rows durable in PG; `stalled` flag + alert at 48 h; manual redrive. Meta was ACKed but nothing is lost (unlike the old hub's fire-and-forget). | No |
| 4 | **Redis down** | Webhook handler falls back to disk spool, still ACKs 200 in ~1 ms; flusher drains spool. Dedup fails open (byte-dupes then caught by PG unique indexes). Redis crash (not down): AOF everysec → ≤1 s of ACKed envelopes lost → worst case a status stays one state behind; visible, accepted. | ≤1 s edge |
| 5 | **PostgreSQL down** | Webhook path unaffected (Redis buffers; 2 GB ≈ 700k callbacks, then spool). Flusher/senders/sync pause and retry with backoff; compat sends return `success:false` (site retries own it). Recovery = automatic drain. | No |
| 6 | **Gateway restart/crash** | systemd `Restart=always`. Redis list + spool survive. `LRANGE→INSERT→LTRIM` + `ON CONFLICT` ⇒ no loss, no dupes. `sending` messages without `meta_message_id` swept back to `queued` after 5 min; claimed batches reclaimed after 10 min. | No |
| 7 | **Duplicate callbacks** (Meta redelivers) | Layer 1: byte-hash dedup at ingress. Layer 2: PG partial unique indexes `(wamid,status)` / `(wamid)` — the re-flush guard (deterministic `received_at`, §4.1). Layer 3: site-side batch_id dedupe + rank-guarded UPDATEs + inbound wamid-exists skip (§5.4) — the guard for Meta redeliveries past the 600 s byte-dedup TTL. | — |
| 8 | **Out-of-order statuses** (read before delivered) | Rank map (queued=0<sending=1<sent=2<delivered=3<failed=4<read=5, §3.3) enforced in gateway UPDATE and in site bulk UPDATE `WHERE status IN (...)` guards. | — |
| 9 | **Poison inbound payload** (unparseable) | `kind='unknown'`, raw kept, never synced, never blocks the flusher (per-envelope try/catch), counted in dashboard. | No |
| 10 | **Poison outbound message** (permanent Meta error) | Fail-fast, no retry, full error JSON stored + `send_result` to site. | No |
| 11 | **Site-side processing bug** | Batch is ACKed then processed in a job; per-event errors logged site-side with `batch_id`/`callback_id`, batch never re-delivered (no poison-loop). Replay = re-enqueue from the site's stored batch log row. | No |
| 12 | **Backpressure** (site slow / DB slow) | Queues are pull-based at every stage: Redis absorbs webhook bursts; PG absorbs sync backlog; per-tick batch cap bounds site load; token buckets bound Meta load. Watermarks: Redis list > 100k or oldest-unsynced > 10 min → alert (Prometheus). Nothing ever leaks synchronous pressure back to a Frappe site — the sites only ever see ≤20 small POSTs per 2 min. | No |
| 13 | **Ambiguous send timeout** | Exactly one flagged retry (§3.4); rare duplicate delivery possible and explainable — documented trade-off (Meta Cloud API has no idempotency key). | — |
| 14 | **Forged webhook** | HMAC strict-by-default → 401; dedup cache no longer poisonable pre-auth (verify happens first — fixes hub ordering flaw). | — |

---

## 8. Throughput analysis (the arithmetic)

**Webhook ACK path** — per request: read ≤4 KB body (µs) + HMAC-SHA256 (~10 µs) + 2 Redis ops (~100–200 µs local) → **~0.3–0.5 ms app time ⇒ meets the ~1 ms target**. Go `net/http` on a 4–8 core VM: conservatively **15,000–30,000 req/s** (no DB, no locks, no parsing).
- 5,000-callback burst: **acked in ~0.3–0.5 s** vs ~294 s today → **~600–900× headroom on the measured bottleneck**.
- Redis buffer: 5k × ~3 KB = **15 MB**. Even a 700k-callback backlog (PG down for hours) ≈ 2 GB = the maxmemory line, then disk spool takes over. Nothing is refused.

**Flusher** — 1,000-row `INSERT ... ON CONFLICT` statements: 10–30k rows/s on a modest VM. 5k burst drained to durable PG in **< 1 s**. Millions/day: 3M callbacks/day = **35/s average** → flusher duty cycle < 1%.

**Site sync (the 300× claim, shown)** — 1M outbound messages/day ⇒ ~3M status callbacks/day to one big site:
- Old: 3,000,000 spoke HTTP requests/day, each a full Frappe request + auth + doc writes.
- New: 3,000,000 ÷ 300 = **10,000 batch POSTs/day ≈ 7/min** — a 2-min tick sends ~14 batches (~20–30 s serial at 1–2 s/POST, cap is 20/tick = 6,000 events/site/tick = 4.3M/day ceiling per site at default settings; raise cap or shrink tick if ever needed). **300× fewer requests**, and site-side processing collapses ~300 per-request status writes into ~3 grouped UPDATEs + one log insert + one job. Lag stays ≈ one tick (2–4 min) ≪ 10-min allowance.

**Outbound** — /v1/bulk ingest: 1,000-message batch = one request + one batched INSERT < 100 ms. Sending is Meta-policy-bound, not gateway-bound: default pacing 20 msg/s/number (Meta standard tier 80/s) ⇒ 1M/day needs 3.5 h at 80/s on one number, or spread across numbers. Gateway CPU at 80 msg/s ≈ idle.

**Storage** — 1M msgs/day: messages ~1 KB × 1M = 1 GB/day (90-day retention ≈ 90 GB), callbacks ~0.5 KB × 3M = 1.5 GB/day (30-day retention ≈ 45 GB) → provision **~200 GB** disk; partition drops keep it flat. Today's real volume (~thousands/day) rounds to zero — this is all headroom.

**No lag leaks into Frappe** (requirement 9): sites are never called synchronously from the hot path; their total gateway-inflicted load is ≤20 small POSTs + ≤20 short jobs per 2 minutes regardless of burst size.

---

## 9. Rollout — coexistence, migration order, verification, deploy checklist

### 9.1 Coexistence model

Meta's webhook subscription is **per Meta App** (not per phone number) — assume one Meta App today (§10 Q2). So the webhook URL flips to the gateway ONCE, early, and the gateway's **per-account `mode`** does the gradual work:
- `passthrough`: gateway forwards the raw callback to the old hub unchanged (≤30 s timeout, ×3 retry, park-and-redrive) — the old hub and its spokes behave exactly as today.
- `batch`: gateway processes + batch-syncs to the site directly.
Outbound never conflicts: each site points its `hub_url` at either the old hub or the gateway independently. Old hub stays fully operational until the last account is `batch`.

### 9.2 Build & test gates (engineering protocol: build the env, observe E2E)

1. **Unit + integration**: docker-compose (PG16 + Redis 7) + a **fake Meta server** (records sends, emits sent/delivered/read callbacks with real payload shapes, injects 429/130429/5xx/timeouts) + a **fake spoke server** (records batches, injects 500s/timeouts). Cover: dedup layers, rank ordering, claim/reclaim, retry ladders, Redis-down spool, restart mid-flush.
2. **Load test (acceptance)**: `vegeta`/`hey` fire **5,000 webhook POSTs in ≤1 s** → assert p99 ack < 10 ms, 0 non-2xx, all 5,000 rows land in PG (expected-vs-actual counts), synced to fake spoke within 2 ticks. Soak: 1M callbacks over an hour.
3. **Observed E2E on real infra**: dev consumer site + real Meta test number through the full path — send template → watch sent/delivered/read arrive in the site's `WhatsApp Message` rows within 2–4 min; then a 500-message bulk with expected-vs-actual reconciliation. No stubbed demo data in this gate.

### 9.3 Per-site migration order

| Order | Site | Why |
|---|---|---|
| 1 | **pasarai_rotary** (dev/reference spoke) | lowest risk, cleanest hub_client, validates the whole pattern |
| 2 | **sihma** | low volume, strict idempotency invariants — proves no-duplicate guarantee |
| 3 | **essdee_partners_api** | highest traffic + most flows (chat, campaigns, AI queue, polls, cross-site PDFs) — migrate last with the pattern proven |

Per site: deploy `gateway_ingest.py` + migrate → register WA Gateway Site + Account in the Frappe UI (push config) → flip `hub_url` in the app's settings → flip the account's `mode` to `batch` → verify (test template, statuses land ≤4 min; one bulk run; compare counts old-vs-new). **Rollback = flip `hub_url` back + `mode` back to `passthrough`** — two UI edits, zero code.

### 9.4 Deploy / manual-steps checklist (ordered — run each block separately)

> Placeholders: `<GW-HOST>` = gateway VM, `<gw-domain>` = public TLS name for the webhook. Sakthi runs these one at a time; each numbered step is one action.

**A. Infrastructure (once)**

1. Provision the gateway host (separate small VM recommended — §10 Q1) on **Ubuntu 24.04 LTS** — its stock repos ship PostgreSQL 16. On Ubuntu ≤22.04 the `postgresql-16` package needs the PGDG repo first (run these two separately):
```
sudo apt install -y postgresql-common
```
```
sudo /usr/share/postgresql-common/pgdg/apt.postgresql.org.sh -y
```
   Then install PostgreSQL 16 + Redis 7:
```
sudo apt install -y postgresql-16 redis-server
```
2. Configure Redis for the queue (edit `/etc/redis/redis.conf`): `appendonly yes`, `appendfsync everysec`, `maxmemory 2gb`, `maxmemory-policy noeviction` — then:
```
sudo systemctl restart redis-server
```
3. Create the database and user (implementers supply `schema.sql` + migrations):
```
sudo -u postgres createuser wagateway -P
```
```
sudo -u postgres createdb -O wagateway wagateway
```
4. Deploy the `wagateway` binary + `/etc/wagateway/env` (DATABASE_URL, REDIS_URL, ENCRYPTION_KEY, ADMIN keys) + systemd unit (`Restart=always`), then:
```
sudo systemctl enable --now wagateway
```
5. nginx: TLS vhost `<gw-domain>` → `:8081` (webhook path only) and internal/allowlisted server → `:8082`; reload nginx.
6. Verify health:
```
curl -s https://<gw-domain>/healthz
```
7. Add nightly `pg_dump` cron for the `wagateway` DB.

**B. Frappe management UI (whatsapp.site)**

8. Pull the updated `frappe_whatsapp_integration` (new `gateway_admin` module), then:
```
bench --site whatsapp.site migrate
```
```
bench restart
```
9. Manual UI: open **WA Gateway Settings** → set gateway URL + admin key/secret → *Test Connection*.
10. Manual UI: create **WA Gateway Account** rows for every phone number (copy waba_id / phone_number_id / access_token / app_secret / verify_token from the existing Hub WABA / Hub WhatsApp Account docs), all with mode = **Passthrough** initially, passthrough target = the old hub webhook URL. Create **WA Gateway Site** rows per consumer site (generate api key/secret; copy each site's existing spoke-API-user creds into push_key/push_secret). Save = auto-push to gateway.
11. **Meta App dashboard (manual, browser)**: change the webhook callback URL to `https://<gw-domain>/webhook/meta` with the configured verify token. From this moment the gateway receives everything and passthrough keeps all sites working unchanged. Verify: old spokes still receive callbacks.

**C. Per consumer site (repeat in §9.3 order — shown for one site)**

12. Pull the app update (adds `gateway_ingest.py` + `batch_id` field), then:
```
bench --site <site> migrate
```
```
bench restart
```
13. Manual UI on the consumer site: open the app's Hub Settings (SD WhatsApp Hub Settings / WhatsApp Hub Settings / Sihma WA Hub Settings) → change `hub_url` to the gateway base URL. (Key/secret: set to the WA Gateway Site credentials generated in step 10.)
14. Manual UI on whatsapp.site: flip that site's **WA Gateway Account** rows to mode = **Batch** → save (auto-push).
15. Verify (observed E2E): send one template from the site's UI → confirm `success` + `meta_message_id`; within ≤4 min confirm the message row reaches Delivered/Read; run one small bulk (≥50) and reconcile counts on the Gateway Dashboard vs the site.

**D. Decommission (only after ALL sites are Batch and stable ≥1 week)**

16. LEGACY-OFF comment-out the old hub's forwarding path (do NOT delete; standing rule) — the `gateway_admin` UI module keeps running on whatsapp.site.

---

## 10. Open business questions for Sakthi (max 5, each with a recommended default)

| # | Question | Recommended default |
|---|---|---|
| 1 | **Where does the gateway run** — a separate small VM, or the bench box with resource limits? | **Separate small VM** (2–4 vCPU, 8 GB, 200 GB disk). Isolation from the Frappe box is the point of the project; a gateway burst must never compete with gunicorn/MariaDB. |
| 2 | **Meta App topology** — do all WABAs/phone numbers live under ONE Meta App (one webhook URL), or several? | **Assume one App** — the passthrough design handles it either way; if there are multiple Apps, each can be flipped to the gateway independently (even simpler). Confirm from the Meta dashboard before step B-11. |
| 3 | **Retention** in the gateway DB? | **Callbacks 30 days, outbound message log 90 days** (daily partition drops). Site-side doctypes remain the permanent record, as today. |
| 4 | **Compat sync-send lane** — keep permanently, or deprecate after all bulk flows move to `/v1/bulk`? | **Keep permanently.** Chat UI and single-document sends genuinely need the synchronous `meta_message_id`; the lane is cheap and it is the zero-code-change guarantee. |
| 5 | **Per-site metering/billing** — the hub's `Hub Message Count` (Count Based plans) was never used (0 rows). Carry billing into the gateway? | **Counters only, no billing logic**: per-site daily sent/received counts come free in `/admin/v1/stats`; build actual billing only if a paid tenant materializes (YAGNI). |

---

*End of blueprint. Implementation agents: read §3–§6 as the spec, §9.2 as the acceptance gates, and honor the compat contracts in §5.1/§5.4 byte-for-byte — three production apps parse them.*
