---
id: deliver-choice-answers-0099577f
agent: commit
priority: 5
depends-on:
  - task-source-protocol-8b17c0f3
decisions: 2
history:
  - {run: b4bed482c022, agent: coder, start: "2026-12-25T06:16:00.39805211Z", end: "2026-12-25T07:06:27.355453614Z",
    exit: 0}
  - {run: 7b9d5c108b96, agent: review, start: "2026-12-25T07:06:28.449686825Z", end: "2026-12-25T07:14:12.355167127Z",
    exit: 0}
  - {run: 7a2c2fcac168, agent: coder, start: "2026-12-25T07:14:15.499135048Z", end: "2026-12-25T07:20:56.124639909Z",
    exit: 0}
  - {run: bfe1c6f3c0ed, agent: review, start: "2026-12-25T07:20:57.44799334Z", end: "2026-12-25T07:27:25.122389775Z",
    exit: 0}
  - {run: 2b0dd8740418, agent: coder, start: "2026-12-25T07:27:28.897438858Z", end: "2026-12-25T07:29:07.491944791Z",
    exit: 143, cancelled: true}
  - {run: 24e66dcbf87f, agent: commit, start: "2026-12-25T07:29:16.504105734Z", end: "2026-12-25T07:32:27.606104015Z",
    exit: 0}
---
# deliver choice answers to the source

## Description

When an offer is answered, the answer goes back to the source's `deliver_to` URL with retries and
backoff, without making the person wait, and is held with a manual retry when delivery fails. The
source is not holding a connection open, so answering never depends on the source being reachable.

Topology, settled: the app runs on a VPS that shares a VPN with the harness, so `deliver_to` is
dialable and the mechanism below is what happens — loopback when both are on one box, VPN address
when they are apart. No polling, no held-open channel: the route exists, so nothing else is needed.

## Acceptance criteria

- answering enqueues the delivery and the answer request returns at once: with an endpoint that
  sleeps 5s, the answer POST finishes in well under it, and the delivery lands later.
- the delivery request is `POST <deliver_to>` with `{offer_id, conversation_id, option_id,
  option_name, answered_at}`, `Idempotency-Key: <offer_id>`, and a 10s timeout.
- a non-2xx or a network error retries at 1s, 2s, 4s, 8s, 16s and then every 60s to a configurable
  total of about 15 minutes, after which the delivery rests in `held`. A test with a failing server
  and an injected clock asserts the attempt count, the intervals, and the final state.
- a 2xx marks the delivery `delivered` in `meta.deliveries` with the timestamp and the attempt count.
- delivery state lives in `meta.json`, so a restart resumes what was pending: answer, close the
  store, reopen it, and the delivery happens.
- every attempt carries the same `Idempotency-Key`, the offer id, because a retry after a lost
  response can reach the source twice and deduping is the source's job.
- `POST /v1/offers/{id}/redeliver` forces one attempt from `held` and reports the outcome; clicking
  it twice quickly does not run two attempts in parallel, and it does nothing for an offer with no
  pending delivery.
- with `deliver_to` pointed at a closed port, answering still returns 201, the offer shows pending,
  and nothing about the failure appears in the conversation's log.
- a delivery attempt never holds a per-conversation lock that blocks `Append`.
- README's Choices section matches: retries, backoff, held with a manual retry, and the reason a
  duplicate delivery is possible.

## Plan

`internal/delivery`: a single ticker loop that walks the metas for `pending` deliveries rather than
one goroutine per offer — a ticker survives a restart by re-reading state and needs nothing else
persisted. Inject the clock as a `func() time.Time` so the backoff ladder is testable in
milliseconds. Write state through the store's atomic meta write, and keep the HTTP call outside any
lock.

_Agents append their results here as they work._

---

# coder - b4bed482c022

## Answer delivery, retry/backoff, held state, and manual retry — implemented

### New: `internal/delivery`
A ticker-loop notifier over the store (`Notifier`), designed per the ticket:
- **Answer → record, not call.** The answer handler only writes a `pending` record into `meta.deliveries[offer_id]`; one loop walks the metas every 500 ms and does the sending. 201 never waits on the source.
- **The request**: `POST <deliver_to>` with `{offer_id, conversation_id, option_id, option_name, answered_at}`, `Idempotency-Key: <offer_id>` on *every* attempt, 10 s timeout. 2xx ⇒ `delivered` with attempt count and timestamp.
- **The ladder**: non-2xx/network errors retry at 1s, 2s, 4s, 8s, 16s, then every 60s until `delivery.window` (default 15m ≈ 20 attempts) runs out ⇒ `held`. The schedule is arithmetic on the attempt count, so a restart resumes the ladder exactly where the record says it stopped.
- **Clock injected** (`Notifier.Now func() time.Time`) — tests walk the full 20-attempt ladder in nanoseconds.
- **State in `meta.json`** through the store's atomic meta write ⇒ restart resumes pending deliveries. **No store lock is ever held across HTTP**: reads, writes and the request are separate steps; a test proves `Append` runs past a hung delivery attempt. Delivery failures never touch the conversation log.
- **Concurrency**: per-offer in-process claims; the loop attempts only `pending` and `Redeliver` only `held`, so they cannot double-send; two clicks on redeliver get `ErrAttemptRunning`.

### New endpoint: `POST /v1/offers/{id}/redeliver` (`internal/server/redeliver.go`)
Forces exactly one attempt from `held` and reports the `Outcome` (delivered, or still held with the fresh reason and one counted attempt — no ladder restart). 400 empty id; 503 no notifier wired; 404 no delivery record for the offer; 409 an attempt already running; 200 + unattempted state for `pending`/`delivered`/`superseded`.

### Wiring & config
- `answers.go` enqueues the pending record after the append (warning-only on meta-write failure — the answer and 201 stand); `Server.Deliver`; route in `Register`.
- `config`: `delivery.window` (default `15m`, pinned equal to `delivery.DefaultWindow` by a test).
- `main.go`: `newMux` returns the notifier; `serve` starts `Run(ctx)` and stops it with the process.
- `web/app.js`: `redeliverPath` now names `/v1/offers/<encoded id>/redeliver`, `renderDelivery`'s gate is gone — pending/delivered/held render under answered offers and a held one gets its *send to \<source\> again* button, with the state re-read from the store after the POST.

### Tests (all new/updated)
- `internal/delivery/delivery_test.go` (13 tests): exact request shape and idempotency key across retries; ladder timing with an injected clock (20 attempts ⇒ held); configurable window; refused connections; the 10 s timeout cutting off a stalled source; restart resumes pending; attempts don't block `Append`; held/`superseded` never attempted by the loop; impossible records (no answer / no `deliver_to`) hold once without counting or sending; `Redeliver` matrix incl. refusal to attempt twice at once.
- `internal/server/delivery_test.go` (5 tests): answer returns in well under a second against a source that sleeps 2 s; dead `deliver_to` ⇒ 201 + pending + log stays clean, later held with the reason only in meta; full redeliver endpoint matrix (400/503/404/200-unattempted/200-delivered/200-failed-with-log-line); concurrent click ⇒ 409 while the first is in flight and the source sees exactly one request.
- `web_test.go`: `TestDeliveryStateWaitsForItsTicket` replaced by `TestAnswerDeliveryShowsAndAHeldOneSendsAgain` (path shape with encoding, no leftover gate, three states, single in-flight flag, re-read after POST). `main_test.go`/`config_test.go` updated for the new default.

### README
The `Choices` section now describes what happens — request shape, idempotency key, ladder and `delivery.window`, `held`, the redeliver endpoint's answers, meta-not-log state, restart resumption; the stale “shows nothing until that ticket names the endpoint” passage in the web section and the `deliver_to` prose are gone; the config sample carries `delivery.window`.

### Verification
`gofmt` clean; `go build`, `go vet`, `go vet -tags routercheck` clean; `go test ./...` fully green (delivery and server run 3× for flake-stability); the `innerHTML` gate clause passes. `-race` could not run here (no cgo toolchain in this container — the repo's own merge gate is plain `go test ./...` for exactly this reason). A live smoke run of the built binary — real server, minted token, sourced offer, answered — showed the sink receiving `POST /hook` with `Idempotency-Key: ticket-9` and the exact body, and meta reporting `delivered/attempts:1`.

**Note**: `go test -race` was not runnable in this environment (BusyBox userland, no gcc); everything else `scripts/check` gates was run. The tree is left **uncommitted** for the next step.

---

# review - 7b9d5c108b96

## Review: take it as it stands — with a few nits, none blocking

I reviewed against the acceptance criteria first, then correctness (build/tests/scope), then style. All commands I ran were read-only (`gofmt -l`, `go build -o $tmp`, `go vet` in both tag modes, `go test`, `grep`); the tree is byte-for-byte as handed (diffstat unchanged at 281+/62−, same 10 modified + 3 untracked paths, no stray binaries or ignored artifacts).

### 1. Acceptance criteria, one at a time — all met

- **Answer returns at once, delivery lands later** — met. The handler (`internal/server/answers.go`) writes only a `pending` record via `UpdateMeta` after the append; `TestAnswerRecordsTheDeliveryAndDoesNotWaitForTheSource` asserts the POST finishes under 1s against a source that sleeps 2s, and that the hit arrives after the 201. The criterion's literal "5s endpoint" is a 2s sleep with a 1s bound — same relationship, same margin logic; fine.
- **Request shape, `Idempotency-Key`, 10s timeout** — met. `TestAnswerIsDeliveredAsTheSourcesOwnRequest` pins the body to exactly the five named keys, the method/path, and the key header. The 10s is `delivery.RequestTimeout` on `New`'s client, pinned by assertion in the stall test; the stall behavior itself is exercised with a 100ms replacement client so the suite doesn't spend 10s — a reasonable pragmatic substitution, since the constant itself is checked.
- **The ladder 1s/2s/4s/8s/16s/60s…, configurable window ≈15m, then `held`** — met, and the arithmetic checks out: `scheduledWait(20)=931s ≥ 900s` and `scheduledWait(19)=871s < 900s`, so the default window holds on the 20th failure; `TestLadderRetriesOnScheduleAndHoldsWhenTheWindowRunsOut` walks all 19 intervals in two steps each (half-wait not due, full wait due) with an injected clock, asserts attempt count 20, final `held`, and no further loop attempts after an hour's advance. `TestWindowIsConfigurable` proves a shortened window holds sooner; a `Tick` path (`retire`) also holds pending records a shrunk window has run past.
- **2xx ⇒ `delivered` with timestamp and attempt count** — met, both assertions in the request-shape test; stale `last_error` cleared on a forced success.
- **Restart resumes from `meta.json`** — met. `store.Store` has no `Close`, so two `store.New(dir)` values over one directory *is* this codebase's restart, and `TestRestartResumesAPendingDelivery` does exactly that. One note: the restart test seeds via a hand-rolled `enqueuePending` mirroring the handler rather than answering through HTTP; the handler's record shape is covered separately at the API level. The composition covers the criterion; a strict end-to-end restart is the only thing not in one test.
- **Same idempotency key every attempt** — met, `TestEveryAttemptCarriesTheSameIdempotencyKey` checks all three attempts.
- **`POST /v1/offers/{id}/redeliver`** — met. Forces exactly one attempt from `held` only; failed force stays held with fresh reason and one counted attempt (no ladder restart); 400/503/404/409/200 matrix all tested, including the concurrent double-click getting 409 while the source sees exactly one request, and pending/delivered/superseded reported unattempted without sending.
- **Closed port: 201, pending, log silent** — met, `TestUnreachableDeliverToStillAnswersAndOnlyTheRecordKnows`, including the log staying at two entries after the loop actually tries and holds.
- **No per-conversation lock across a delivery attempt** — met, `TestAttemptDoesNotBlockTheConversation` runs `Append` past a hung in-flight attempt; structurally the notifier's store calls are each their own `UpdateMeta`/`GetMeta`/`Read`, HTTP happens between them.
- **README Choices section** — met. The new bullets cover the request, the key on every attempt, the ladder and `delivery.window`, `held`, the redeliver endpoint's answers, restart resumption, and the duplicate-delivery rationale (the "tell a retry from a change of mind" phrasing plus the still-standing "a retry after a lost response can reach the source twice"). The stale gate prose in the web section was replaced with what the page now does; config sample carries `delivery.window`. (The repo-root `config.yaml` is the orchestrator's config, not the app's — correctly untouched.)

### 2. Correctness — what I ran, what I checked

- `go build`, `go vet ./...`, `go vet -tags routercheck ./...`: clean. Full `go test ./...`: green. Delivery and server packages re-run `-count=3`: green. `gofmt -l` over tracked *and* new Go files: clean. The `innerHTML` gate clause: grep of `web/` finds nothing, and `TestInnerHTMLGateFailsTheBuild` passes in the root run.
- `-race` genuinely cannot run here (no cgo; confirmed, same as the coder's note) — but the repo's merge gate (`config.yaml checks.run`) is build/vet/gofmt/plain `go test ./...`, which is fully green, and `scripts/check`'s race line runs in the Dockerfile builder where gcc exists. Consistent with the project's own documented bar.
- **Cross-package interactions I probed:** supersede (`internal/sources/post.go:374`) guards with `if _, ok := m.Deliveries[prev]; !ok`, so a live `pending` record can never be overwritten by a `superseded` note; an answered offer's answer is written before its record, so the loop can never see a record whose answer hasn't landed; the answer handler's set-not-set-if-absent is safe because a `superseded` offer can't be answered (409 on `LiveOffer`). The claim/re-read design in `attempt` closes the tick-vs-redeliver double-send: the loop attempts only `pending`, `Redeliver` only `held`, and both re-read the record inside the claim.
- **Scope:** everything touched is in-scope — the `web/app.js` wiring was explicitly reserved for this ticket by the prior one ("naming the path here is the whole of what that ticket has to leave behind"), the `newMux` signature change is the necessary wiring, and `main_test`/`config_test` updates are mechanical follow-through. Nothing off-ticket was touched.

### 3. Style — matches the house voice

The `internal/delivery` package doc, the "why" comments, `warnf`/`replyJSON` reuse, the route-table entry, the test narration — all read like the rest of the repo. The config default mirrors the compaction-default pattern including the drift-pinning test.

### Nits (in fix-first order; none block the merge)

1. **`internal/server/helpers_test.go:127-128` — wrong comment.** "The client is httptest's own so a test that points deliver_at a fake source gets the transport that fakes speak." Both halves are untrue: `delivery.New` hands back its *own* 10-second client (not httptest's), and `deliver_at` is not a field name anywhere — the field is `deliver_to`. The behavior is fine (plain httptest servers need no special transport); the sentence should just say the notifier runs on its default client and warnings land in the shared buffer.
2. **`internal/delivery/delivery.go`, `fail()` — `Attempted: true` when nothing was sent.** A `Redeliver` of a held record whose log holds no answer reports `attempted: true` with no HTTP request made. Defensible ("this call forced it"), but the endpoint doc in `redeliver.go` promises "attempted true for the forced held record" without noting the damage case, and the ticket's mental model is one attempt = one request. Either document it or return `Attempted: false` with the held status.
3. **Restart criterion is covered by composition, not one test** (noted above): handler-writes-pending is tested at the server level, resumes-pending-from-a-reopened-store at the package level. If the next agent touches either seam, an end-to-end answer → new store → delivered test would close the gap.
4. **Negative `delivery.window`** silently gets the 15m default (`window()` only checks `> 0`). Consistent with the 0-means-default idiom, but a configured negative is garbage the operator will never see corrected; a merge-time clamp or a `Load` validation would be the pattern's completion. Not asked for by the ticket — flag only.

**Verdict: accept.** The ticket's ten criteria are each implemented and each backed by a test that asserts the criterion's own terms; the ladder arithmetic is right; the concurrency story is sound by construction and tested at every seam I poked. The nits are comment-level and one semantic wrinkle, all safe to fix in passing.

---

# coder - 7a2c2fcac168

## The ticket's work was already in the tree; this run closed the review's nits

The delivery implementation (`internal/delivery`, `internal/server/redeliver.go`, the answer handoff, wiring, README) arrived from the earlier run uncommitted and green. I verified that state, then fixed the three review nits that are in this ticket's own code and left the one the reviewer marked "flag only". Nothing else was touched.

### 1. Wrong comment in the test wiring — fixed
`internal/server/helpers_test.go` claimed the notifier "runs on httptest's own client" and named a field `deliver_at`. Neither is true: `delivery.New` hands back its own 10-second client and the field is `deliver_to`. The comment now says what actually happens — the notifier runs on the client `delivery.New` builds (the 10 s one the request is specified with), which is all a `deliver_to` naming an httptest URL needs, plain loopback HTTP.

### 2. `Attempted: true` when nothing was sent — fixed by making it false
`internal/delivery`'s `fail()` (a held/pending record the log cannot support: no answer in the log, or no `deliver_to` on the offer) reported `attempted: true` although no request went out. The ticket's mental model is one attempt = one request, so:

- `fail()` now returns the held record with `Attempted: false` (still with the reason in `LastError`, still no attempt counted, still warned once by the notifier — so `handleRedeliver`'s own "the click failed" line no longer double-logs what the notifier already said).
- Docs updated to match: `Outcome`'s field doc now defines `Attempted` as "a request went out from this call" and names the three false cases; `fail()`'s doc says why a forced record cannot make one; `internal/server/redeliver.go`'s 200-case bullet now names the damage case explicitly (stays held, stays unattempted) instead of promising "attempted true for the forced held record".
- Pinned by a new assertion in `internal/delivery/delivery_test.go`'s `TestPendingRecordWithNothingToSendHoldsOnce`: forcing either damaged record answers held, unattempted, with the reason, and the fake source still sees zero requests.

The API-level `attempted` responses a real client can hit are unchanged (forced held ⇒ attempted true on success and on failure; pending/delivered/superseded ⇒ false; 409/404/400/503 unchanged).

### 3. Restart criterion now covered by one end-to-end test, not by composition
New `TestRestartResumesWhatTheHandlerRecorded` in `internal/server/delivery_test.go`: a sourced offer with a `deliver_to`, answered through the real `POST /v1/conversations/{id}/answers` with the loop deliberately not running (that is the process that dies), then a **second `store.New` over the same directory** and its own `delivery.Notifier` — sharing no lock, cache or memory with the first — and its first `Tick` must put exactly one request on the wire carrying `Idempotency-Key: <offer_id>`, leave the record `delivered` at attempt 1 as read back through the reopened store, and have nothing to warn about.

This needed one line of scaffolding: `testServer.Dir`, the store's directory, since `store.Store.root` is unexported and the test has to reopen the same path. Set in `newServed`; nothing reads it but this test.

Mutation-checked both new assertions so they are not decoration: restoring `Attempted: true` in `fail()` fails the damage test, and suppressing the handler's pending record fails the restart test at the "want pending" gate.

### 4. Negative `delivery.window` — deliberately not changed
The reviewer flagged it as "not asked for by the ticket". `Config.merge` treats only `0` as "unset", so `delivery.window: -5m` silently gets the 15 m default from `Notifier.window()`. Changing it means either a clamp in `merge` (which would then be inconsistent with every other numeric key here, all of which share the same 0-means-default idiom) or validation in `Load` (a new failure mode for the config loader, which today refuses only unparseable YAML and bad durations). That is a project-wide decision, not this ticket's; left for whoever takes on config validation. Nothing in the delivery path can be harmed by it — a negative window reads as the default.

### Verification (this run)
- `go build ./...` into a scratch dir, `go vet ./...`, `go vet -tags routercheck ./...`: clean.
- `gofmt -l` over tracked Go and over the untracked new files: clean.
- `go test -count=1 ./...`: all packages green (`orc.man` 1.1s, `internal/server` 7.5s, `internal/delivery` 0.3s).
- `go test -count=3 ./internal/delivery ./internal/server`: green, no flakes.
- `scripts/check`'s innerHTML clause run by hand: grep of `web/` exits 1 with no output.
- `go test -race` genuinely cannot run in this container — no C toolchain (`-race requires cgo`), confirmed again. The repo's merge gate in `config.yaml` is plain `go test ./...`, which is green; `scripts/check`'s race line runs in the Dockerfile builder where gcc exists, so this is the project's documented bar and not a shortcut.

### For the next step
The tree is left **uncommitted**: 10 modified tracked files, plus 3 untracked paths — `internal/delivery/` (package + tests), `internal/server/redeliver.go`, `internal/server/delivery_test.go`. All three must be added or the build the commit produces will not compile. Diffstat is now 288+/63− on the tracked files. No stray binaries or artifacts: nothing was written outside those paths.

---

# review - bfe1c6f3c0ed

## Review: take it as it stands

I judged the three things in order: acceptance criteria, correctness (build/tests/scope), then style. Everything I ran was read-only (`go build -o /tmp/...`, `go build ./...`, `go vet` in both tag modes, `go test`, `gofmt -l`, the innerHTML grep, and two mutation checks performed **in a scratch copy at /tmp/mut, never in /work**). The tree is byte-for-byte as handed: md5s of all four named files match at handoff, diffstat unchanged at 288+/63− on the same 10 modified + 3 untracked paths, no strays or binaries.

### 1. Acceptance criteria, one at a time — all met

- **Answer enqueues, returns at once, delivery lands later** — met. `handleAnswer` (internal/server/answers.go) writes only a `pending` record via `UpdateMeta` after the append; `TestAnswerRecordsTheDeliveryAndDoesNotWaitForTheSource` bounds the POST at 1s against a source that sleeps 2s, asserts pending right after the 201, and asserts the hit and `delivered` afterwards. The ticket's literal "5s endpoint" is rendered as 2s — same relationship, same margin logic; fine (see nit 1 on the wall-clock bound).
- **Request shape, key, 10s timeout** — met. Body pinned to exactly the five named keys with `option_name` from the offer (the handler stores `option.Name`, never the request's words); method/path pinned; `Idempotency-Key` pinned. The 10s is `delivery.RequestTimeout` on `New`'s own client, pinned by direct assertion (`New(nil).defaultClient.Timeout == RequestTimeout`), with the stall behaviour exercised on a 100ms substitute so the suite doesn't spend 10s — a fair substitution since the constant itself is checked.
- **Ladder 1s/2s/4s/8s/16s/60s, configurable window ≈15m, then `held`** — met, and the arithmetic verifies independently: `scheduledWait(19)=871s < 900s ≤ scheduledWait(20)=931s`, so exactly 20 attempts fit the default window. `TestLadderRetriesOnScheduleAndHoldsWhenTheWindowRunsOut` walks all 19 intervals in two steps each (half-wait not due, full wait due) with an injected clock, asserts attempt count 20, final `held`, the held warning, and zero further attempts an hour later. `TestWindowIsConfigurable` proves a shortened window holds sooner; the `Tick` retire path catches pending records a shrunk window has run past.
- **2xx ⇒ `delivered` with timestamp and attempt count** — met: status, `attempts:1`, `updated_at` == injected clock, stale `last_error` cleared, and no resend on later ticks.
- **Restart resumes from meta.json** — met, and now in one end-to-end test: `TestRestartResumesWhatTheHandlerRecorded` answers through the real POST with the loop deliberately not running, opens a second `store.New(ts.Dir)` (the store has no `Close`, so a second Store over one directory *is* this codebase's restart) with its own notifier, and asserts exactly one keyed request, `delivered` at attempt 1 read back over the reopened store, and no warnings. Closes the composition gap the earlier review noted.
- **Same `Idempotency-Key` every attempt** — met, all three attempts checked.
- **`POST /v1/offers/{id}/redeliver`** — met: forces exactly one attempt from `held` and reports the outcome; failed force stays held with fresh reason and one counted attempt (no ladder restart); full matrix 400/503/404/409/200-unattempted tested at the endpoint, and the concurrent double-click gets 409 while the source sees exactly one request. An offer with no delivery record does nothing quietly (404).
- **Closed port: 201, pending, log silent** — met, including after the loop actually tries with a 2s window and holds: the log still holds only the offer and the answer.
- **No per-conversation lock across an attempt** — met: `TestAttemptDoesNotBlockTheConversation` runs `Append` past a hung in-flight attempt; structurally every store call is its own `GetMeta`/`Read`/`UpdateMeta` with the HTTP call between them.
- **README Choices section** — met: request shape, key on every attempt, ladder + `delivery.window`, `held`, the redeliver endpoint's answers, restart resumption, and the duplicate-delivery rationale (the kept "a retry after a lost response can reach the source twice"); the stale gate prose in the web section is gone and the config sample carries `delivery.window`.

### 2. Correctness — what I ran

- `go build -o /tmp/orcbin .` and `go build ./...` (discards artifacts; confirmed no `orc.man` binary landed in the tree), `go vet ./...`, `go vet -tags routercheck ./...`: clean. `gofmt -l` over the whole tree (which covers the untracked files too): clean.
- `go test -count=1 ./...`: **all packages green**. `go test -count=3 ./internal/delivery ./internal/server`: green, no flakes. The innerHTML gate clause run by hand: grep of `web/` exits 1 with no output.
- **`-race` genuinely cannot run in this container** — confirmed myself (`-race requires cgo`, no gcc on PATH). The repo's own merge gate (`config.yaml checks.run`) is build/vet/gofmt/plain `go test ./...`, fully green; `scripts/check` runs `-race` in the Dockerfile builder where gcc exists, so this is the project's documented bar, not a shortcut.
- **Mutation-checked the two new assertions in a scratch copy** (not /work): restoring `Attempted: true` in `fail()` fails `TestPendingRecordWithNothingToSendHoldsOnce`; mis-keying the handler's pending record fails both the restart test (at the want-pending gate) and the API-level answer test. They bite. Scratch copy deleted.
- **Concurrency story sound by construction:** the loop attempts only `pending`, `Redeliver` only `held`, both re-read the record inside the per-offer claim, and the supersede path (internal/sources/post.go:374) refuses to overwrite an existing record — so tick-vs-click cannot double-send.
- **Scope:** exactly the 10 modified + 3 untracked paths, all in-scope — the `web/app.js` wiring was explicitly reserved for this ticket by the prior one, and the `newMux` signature change plus `main_test`/`config_test` updates are necessary follow-through. Nothing off-ticket touched.

### 3. Style — matches the house voice

Package doc, why-comments, `Outcome` docs, `warnf`/`replyJSON` reuse, the route-table entry, the config drift-pinning test mirroring the compaction pattern, test narration — all read like the rest of the repo. The web gate test reads as the natural successor of the one it replaced.

### Nits (fix-first order; none block)

1. **Wall-clock bound flake risk** — `internal/server/delivery_test.go:114` bounds the answer POST at 1s on a source sleeping 2s. Fine here (ran 4×), but a loaded CI box can make a store write cross 1s. The ticket's own numbers (5s source, "well under") would give the assertion more room; raising the sleep to 5s costs the suite only on this one test's success path.
2. **Per-click warning on a damaged record** — `internal/delivery/delivery.go` `fail()` warns and rewrites `updated_at` every time a held-but-unsendable record is forced, so clicking "send again" repeatedly on unrecoverable damage re-logs the same line. The loop side is warn-once (tested); consider warning on the flip only, or accept as each-click-gets-an-answer.
3. **Shutdown cancels an in-flight attempt, which counts as a ladder failure** with "context canceled" as `last_error` — a process-lifecycle fact recorded as if it were a source fact. Harmless under the idempotency key; noted for whoever reads a held record's reason.
4. **Negative `delivery.window` still silently gets the default** — the prior review's flag-only item, correctly left alone as a project-wide config-validation decision.
5. **README prose** — "tell a retry from a change of mind" is loose (a change of mind arrives as a *different* offer id); the criterion's literal rationale sits in the adjacent bullet, so coverage doesn't depend on this phrasing.

### Verdict

**Accept.** All ten criteria implemented and each pinned by a test asserting the criterion's own terms; the ladder arithmetic checks out independently; the two fixes this run claimed are real and their assertions bite; the tree is exactly what was handed. The five nits are polish, safe to take in passing or leave.

**For the next step:** the tree remains uncommitted — `git add` must include `internal/delivery/`, `internal/server/redeliver.go` and `internal/server/delivery_test.go` or the commit will not compile.

---

# orc.ai (cancel) - 2b0dd8740418

Cancelled: the container was stopped from outside the run - SIGTERM, and, still running, killed 10s later - so the exit code the history records is the stop's rather than an answer. The ticket is back in the blocked directory for a person to read it and send the run again.

Agent: coder
Run: 2b0dd8740418
Log: /home/cfrench/src/orc.man/logs/deliver-choice-answers-0099577f/coder-2b0dd8740418.log

---

# commit - 24e66dcbf87f

## Committed and rebased onto main — one commit, checks green on both sides

### The commit
All 13 uncommitted paths were this task's work — no build output, scratch files, or editor leftovers in the tree — so all were staged and committed as one commit:

- `8229817` (pre-rebase) → `6a33b1b` (after rebase): *"Deliver choice answers to the source with retries, backoff, and held state"* — 14 files, 2309+/63−: the 10 modified tracked files (`README.md`, `internal/config/config.go` + test, `internal/server/answers.go`, `internal/server/helpers_test.go`, `internal/server/server.go`, `main.go`, `main_test.go`, `web/app.js`, `web_test.go`) plus the 3 untracked paths (`internal/delivery/` package + test, `internal/server/redeliver.go`, `internal/server/delivery_test.go`).

### Checks before the rebase (config.yaml `checks.run`, the project's own gate)
`go build`, `go vet ./...`, `go vet -tags routercheck ./...`, gofmt over tracked Go, `go test -count=1 ./...`: **all green** — every package including `internal/delivery` and `internal/server`. (`-race` still cannot run in this container — no cgo toolchain; the repo's merge gate is plain `go test ./...` for exactly this reason, per `scripts/check`.)

### The rebase
Main had moved (`1f45c2b`, "repoint-source-session-key"). `git rebase main` produced **one conflict, in `internal/server/helpers_test.go`**, at two hunks:

- **Struct fields:** both sides independently added a `Dir string` field to `testServer` — main's comment said it exists for the re-point tests (read what is on disk); this task's comment said it exists for the restart test (a second `store.New` over the same path). Same field, same initializer, two purposes. **Resolution:** kept one `Dir` field, with a merged comment naming both uses (re-point's on-disk read and the restart's second Store). Nothing dropped.
- **Struct literal in `newServed`:** main's line added `Dir: dir`; ours added `Dir: dir` and `Deliver: nd`. **Resolution:** kept main's field order and added `Deliver: nd`. The two delivery test helpers (`startDelivery`, `holdDelivery`) that followed inside our conflict side survived intact.

`git add` + `git rebase --continue` completed cleanly; no rebase left in progress, no other file conflicted (README.md and server.go auto-merged).

### Checks after the rebase — the diagnosis pair
**Passed before, passed after: done.** Same gate re-run on the rebased tree: build, vet (both tag modes), gofmt, `go test -count=1 ./...` all green; the conflicted package `internal/server` plus `internal/delivery` re-run with `-count=2`, still green — the merged scaffolding is stable.

### Final position
```
6a33b1b Deliver choice answers to the source with retries, backoff, and held state
1f45c2b Merge branch 'repoint-source-session-key-58c91625'   <- main's tip
837e677 Re-point a source's session key, ...
```
`git merge-base --is-ancestor main HEAD` succeeds: exactly this task's one commit sits on main's tip, working tree clean, main did not move again during the run. Nothing was pushed and no pre-existing history was rewritten.
