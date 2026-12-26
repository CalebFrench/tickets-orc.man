---
id: conversation-http-api-f0f50202
agent: commit
priority: 2
depends-on:
  - conversation-log-store-4d2e91ba
  - config-and-data-dir-0ae6fb60
decisions: 1
history:
  - {run: bb70e75d1f4a, agent: coder, start: "2026-12-22T06:25:54.15536655Z", end: "2026-12-23T18:21:16.733098726Z",
    exit: 0}
  - {run: 6100f04fea72, agent: coder, start: "2026-12-23T19:07:49.658034744Z", end: "2026-12-23T19:18:29.014899101Z",
    exit: 0}
  - {run: c89c451692b3, agent: review, start: "2026-12-23T19:18:30.427748457Z", end: "2026-12-23T19:26:57.567908347Z",
    exit: 0}
  - {run: b2ef0c8cdbb1, agent: commit, start: "2026-12-23T19:51:10.735210659Z", end: "2026-12-23T19:53:04.024045622Z",
    exit: 0}
---
# conversation HTTP API

## Description

The JSON endpoints the front end uses: open a conversation, list them, read a transcript, post a
message. No model call in this ticket — a posted message is stored and comes back, and the
assistant's turn arrives in `model-wiring-and-budget-c97e3b18`.

## Acceptance criteria

- `POST /v1/conversations` `{title?, model?}` → 201 `{id, title, model, created}`, owned by
  `app`, with `meta.title` defaulting to `"general"` when no title is given.
- `GET /v1/conversations` → `[{id, title, updated, last}]`, newest touched first, where `last`
  is the text of the newest entry, for the list row.
- `GET /v1/conversations/{id}` → `{meta, entries: [...]}` with every entry in `seq` order,
  `seq`, `ts`, `role`, `author` present.
- `POST /v1/conversations/{id}/messages` `{content}` → 201 with the stored entry, `author` set by
  the server to `app` and never taken from the body.
- non-JSON, a body over 4KiB of envelope, and unknown JSON fields all give 400 with a JSON
  `{"error": "..."}` body; `GET` or `POST` on an unknown conversation id gives 404, also JSON.
- `content` is trimmed of leading and trailing whitespace, must be non-empty, and is at most
  32KiB; longer gives 413 naming the limit.
- content is stored raw: the server does not HTML-escape, the front end escapes at render time.
  A round trip of `<img src=x onerror=alert(1)>` comes back byte-identical.
- 20 concurrent POSTs to one conversation each get a distinct `seq` and all 20 survive a re-read
  (`-race` test).
- every `/v1` response sets `Content-Type: application/json`, and errors all come from one
  `replyError`, so the shape never drifts between handlers.
- routing lives in `internal/server`; `main.go` is left with config, listen, shutdown.

## Plan

`internal/server`: a `Server` struct holding `*store.Store` and a `Register(mux)` using the same
method-and-path patterns `main.go` already uses. Keep the `httptest` helpers and a fake upstream
in one shared `_test.go` file that `stream-assistant-replies-7e8bc4e8` and
`model-wiring-and-budget-c97e3b18` can reuse rather than each inventing their own.
`GET /` keeps returning 404 until `pwa-chat-shell-2a6fd54c` owns it.

_Agents append their results here as they work._

---

# orc.ai - bb70e75d1f4a

Stopped without calling SubmitResults, after 2 nudge(s), so nothing it did reached the user. The run is recorded as a failure.

Its log: /home/cfrench/src/orc.man/logs/conversation-http-api-f0f50202/coder-bb70e75d1f4a.log

---

# coder - 6100f04fea72

## conversation HTTP API — done

All ten acceptance criteria are implemented and tested; `go build`, `go vet`, `gofmt` and `go test ./...` are green, plus a live smoke test of the running binary. Tree left uncommitted.

### Starting point
A prior run (bb70e75d1f4a) had left `internal/server/server.go` and `internal/server/helpers_test.go` untracked but had failed the ticket: `helpers_test.go` did not compile (`fakeUpstream.s` was the alias *value* `srvHandle`, assigned a `*httptest.Server`), there were **no endpoint tests at all**, and nothing was wired into `main.go`. I completed it on top of that code rather than rewriting it.

### What changed
- **`internal/server/server.go`** (from the prior run, reviewed against every criterion, one change): a `Server{Store, Warn}` with `New` and `Register(mux)` using the same `METHOD /path` patterns as `main.go`; handlers for create / list / get / post-message; one `replyError` (`{"error": "..."}`) and one `replyJSON` that sets `Content-Type: application/json` on every `/v1` answer with `SetEscapeHTML(false)`; a JSON catch-all under `/v1` so unknown paths 404, wrong methods 405 with `Allow`, and the trailing slash of a real path 301s — all in JSON. My only edit: the 301 now also sets `Content-Type: application/json`, so the criterion "every `/v1` response sets `Content-Type: application/json`" holds for the one body-less response too.
- **`internal/server/helpers_test.go`**: fixed the compile error (`s *srvHandle`). The `httptest` helpers (`testServer`, `request`, `mustCreate`, `mustPost`, `mustDecode`, `errorOf`, `assertError`, `warnings`) and the fake OpenAI-compatible upstream (`startFakeUpstream`, canned completion, request recording) are shared scaffolding for `stream-assistant-replies-7e8bc4e8` and `model-wiring-and-budget-c97e3b18`, as the plan asked.
- **`internal/server/api_test.go`** (new, 18 tests): create defaults (`general`, owner `app` checked in `meta.json`, `created` matches meta); title/model kept and whitespace-title defaulted; list rows `{id,title,updated,last}` newest-*touched* first, `[]` not `null` when empty; transcript `{meta, entries}` in seq order with `seq`/`ts`/`role`/`author` present as raw JSON keys; posted entry (seq, role `user`, server-set `author`, trimmed content); bodies carrying `author`/`role`/`seq`/extra fields → 400 and nothing stored; empty/blank content → 400; 32 KiB content boundary both ways — including content of exactly 32 KiB arriving as `\u003c` escapes (six times the body bytes) still accepted, and a body past the read cap → 413 naming the "32 KiB content limit"; `<img src=x onerror=alert(1)>` round-trips byte-identical in the decoded value *and* in the raw response bytes; non-JSON bodies (empty, prose, truncated, number, array, two values) → 400 JSON on both POST endpoints; create envelope over 4 KiB → 400 with nothing stored; unknown ids (well-shaped-but-absent and invalid shapes) → 404 JSON on GET and POST; 20 concurrent POSTs each get a distinct seq and all 20 survive the re-read; `Content-Type: application/json` on a sweep of success and error responses; 405+`Allow` and the 301 trailing-slash behaviour.
- **`main.go`**: left with config, listen, shutdown — the routing hand-off is one line in `newMux`: `server.New(store.New(dataDir)).Register(mux)`. This wiring is necessary for the endpoints to exist at all, and it puts the store on the data dir the process actually opened and locked.
- **`main_test.go`**: added `TestV1APIIsWiredToTheDataDir` — POST then GET through `newMux`, and the conversations dir appears under the opened data dir. `GET /` and `/health` behaviour untouched, existing tests pass unchanged.
- **`README.md`**: replaced the store's "It is not wired into the server yet" with a short `internal/server` paragraph describing the `/v1` API and the no-model-call-yet status.

### Notes for the next agents
- **`-race` was not run here**: this container has no cgo/gcc, and `-race` requires cgo. The concurrency test is written race-clean (per-index slice writes, `WaitGroup`-synchronised, shared recorder state mutex-guarded) and ran 20× without failure; `devenv shell check` runs `go test -race ./...` and will exercise it for real. (Per `devenv.nix`, the merge gate itself runs plain `go test ./...` and never ran `-race`.)
- **`GET /`**: the plan says it "keeps returning 404 until `pwa-chat-shell-2a6fd54c` owns it", but the tree today answers `hello from orc.man` (200), and a committed main test requires that. I changed nothing at `/`; this ticket added no shell. The next ticket owns that route either way.
- Message POSTs cap the raw body at `32 KiB × 6 + 4 KiB` because JSON escapes can turn one byte into six; a body past even that cannot hold under-limit content, so it answers the same 413. A create envelope over 4 KiB is 400, matching the ticket.
- Store errors are logged via `Server.Warn` (they may quote store paths) and the client only ever sees the conversation id; `store.ErrInvalidID` answers the same 404 as `ErrNotFound` so id shapes don't leak.
- Create with no `model` leaves `meta.model` empty — `model-wiring-and-budget-c97e3b18` is where the config default gets applied.
- Live smoke test through the built binary confirmed: 201 create, raw HTML echo, transcript in seq order, JSON 404, and `/health`/`GET /` untouched.

---

# review - c89c451692b3

## Verdict

**I would take this as it stands.** All ten acceptance criteria are implemented and hold up under reading, testing, and live probing; build, vet, gofmt and `go test ./...` are green; nothing outside the ticket's scope was touched. Two items are worth recording — a documented non-JSON edge under `/v1` that Go's `ServeMux` structurally produces, and the fact that `-race` could not be run in this (or the coder's) container — neither is a defect to fix before merge.

## What I ran

- `go build -o /tmp/gobuild/ ./...` — clean (built into /tmp so nothing lands in the tree).
- `go vet ./...` — clean. `gofmt -l .` — no files named.
- `go test ./...` — all five packages pass (`orc.man`, `internal/config`, `internal/server`, `internal/store`, `internal/transcript`).
- `go test ./internal/server/ -run TestConcurrent -count=30` — passes; the server package reports exactly the 18 tests the submission claims.
- `go test -race ./internal/server/` — **fails to even start**: `-race requires cgo; enable cgo by setting CGO_ENABLED=1`, and there is no gcc in this container. Same constraint the coder reported; it is environmental, not something they skipped.
- Live smoke test against the built binary (config, data dir and binary all under /tmp): 201 create with `general` default; raw `<img src=x onerror=alert(1)>` echoed byte-identical in POST reply, transcript and list `last`; list newest-touched first; `{"error":"post message: json: unknown field \"author\""}` 400; JSON 405 with `Allow: POST`; JSON 404 for unknown paths. Also probed the edges the suite does not cover — results under criterion 9.
- Final `sha256sum` sweep diffed against the state I was handed: **identical**. `git status` still shows exactly the three modified files (`README.md`, `main.go`, `main_test.go`) plus untracked `internal/server/`, matching the submission.

## Acceptance criteria, one at a time

1. **`POST /v1/conversations` → 201 `{id,title,model,created}`, owner `app`, title defaults `general`** — met. `handleCreate` (`internal/server/server.go:199`) trims the title and defaults it; owner is hard-coded `store.AuthorApp` and `DisallowUnknownFields` refuses an `owner` field rather than ignore it. `TestCreateConversationDefaults` checks the owner in the `meta.json` on disk, not just the reply, and that reply `created` equals `meta.Created`; `TestCreateConversationKeepsTitleAndModel` covers whitespace-only titles defaulting. Live-confirmed.
2. **`GET /v1/conversations` → `[{id,title,updated,last}]`, newest touched first** — met. Ordering is the store's `List` (meta.Updated desc, id tie-break) with no re-sorting; `lastText` reads the log's newest entry. `TestListRowsAreNewestTouchedFirstAndCarryTheLastText` proves *touched*-not-created ordering, and `TestListOnNoStoreIsAnEmptyArray` pins `[]` over `null`. Live-confirmed.
3. **`GET /v1/conversations/{id}` → `{meta, entries}`, seq order, envelope keys present** — met. `TestGetConversationReturnsMetaAndEveryEntry` checks `seq`/`ts`/`role`/`author` as raw JSON keys (`entryObjects` decodes to `map[string]json.RawMessage`), which is the right way to test presence rather than struct fields. Live-confirmed.
4. **`POST .../messages` → 201 stored entry, server-set `author`, never from body** — met. `handlePostMessage` sets `Role: user`, `Author: app` itself; `TestPostMessageRefusesFieldsTheServerOwns` feeds `author`/`role`/`seq`/extra fields, expects 400, and asserts nothing was stored. Live-confirmed.
5. **400 JSON for non-JSON / >4 KiB envelope / unknown fields; 404 JSON for unknown ids** — met. Six malformed-body shapes on both POST endpoints (`TestMalformedBodiesAre400JSON`), create-over-4 KiB with a check that nothing was smuggled in, and unknown ids covering both a well-shaped-but-absent id and an invalid shape (`a%20b`) giving the identical 404 (`TestUnknownConversationIDIs404JSON`) so id shapes don't leak — `replyStoreError` maps `ErrInvalidID` and `ErrNotFound` to the same answer, a nice touch. **Interpretation to be aware of:** the read cap for a *message* POST is `32 KiB×6 + 4 KiB` (escape-expansion headroom) and a body past it is 413, not 400; the ticket's "over 4 KiB envelope" lands 400 on create, which is the natural referent, and the choice is documented at `maxMessageBodyBytes` and tested both sides.
6. **Trim, non-empty, ≤32 KiB, longer → 413 naming the limit** — met. Checked against decoded+trimmed content, and `TestContentSizeLimit` is the standout test: exactly-32 KiB accepted, +1 is 413 containing "32 KiB content limit", 32 KiB of content arriving as `\u003c` escapes (6× body bytes) still accepted and one escape more refused, and a past-the-cap body 413s without decoding.
7. **Raw content, byte-identical round trip** — met, and done properly: `SetEscapeHTML(false)` in `replyJSON` means the raw response *bytes* contain `<img…>` unescaped, not just the decoded value. `TestHTMLContentRoundTripsByteIdentical` asserts both levels; live-confirmed.
8. **20 concurrent POSTs, distinct seqs, all survive re-read, `-race`** — the test exists (`TestConcurrentPostsEachGetADistinctSeq`) and asserts exactly that; it is written race-clean (per-index slice writes, `WaitGroup`-synchronised, the shared `warnings` recorder is mutex-guarded). **`-race` could not be executed in this container** (no cgo — verified myself), so this is the one criterion I can only vouch for structurally plus 30 plain runs. `devenv.nix`'s `check` runs `go test -race ./...` and will exercise it; the merge gate in `config.yaml` runs plain `go test ./...` and never ran `-race`, exactly as both the devenv comment and the coder's note say.
9. **Every `/v1` response is `application/json`; one `replyError`** — met for every response the handlers produce: `replyJSON` is the single writer of status+body, `replyError` the single writer of error bodies (grep confirms no other `WriteHeader`/`http.Error` in the package), and `TestEveryV1AnswerSaysJSON` sweeps successes, errors, 404s and the 405. Two `/v1` requests answer non-JSON, and both are responses **Go's `ServeMux` emits before any registered pattern can see them** — I verified both live: `TRACE /v1/conversations` → 405 `text/plain`, and `GET /v1//conversations` (dirty path) → 307 `text/html`. The comment at `Register` acknowledges the odd-method case as a deliberate limit; the double-slash case isn't mentioned and cannot be fixed inside `Register` — it would need a path-cleaning wrapper around the whole mux, which the ticket neither asks for nor forbids. (`HEAD` — the one non-exotic case — is fine: `ServeMux` falls back HEAD→GET; live it returns 200 with `Content-Type: application/json`.) A strict reading of the criterion is broken by these two; I consider the reading, not the code, the problem.
10. **Routing in `internal/server`; `main.go` left with config, listen, shutdown** — met. The hand-off is the one line `server.New(store.New(dataDir)).Register(mux)` in `newMux`, and it uses the store on the *opened and locked* data dir, which `TestV1APIIsWiredToTheDataDir` checks end-to-end including the conversations dir appearing under it.

## Correctness and scope

- Build/vet/gofmt/tests all green (ran them; see above). 18 API tests, and each one checks what it claims — the raw-key and raw-bytes assertions are the kind that catch encoder regressions, and the refused-bodies tests assert *nothing was stored*, not just the status code.
- Scope is exactly as submitted: `git diff` touches only `README.md` (+11, a store paragraph replaced in the existing prose style), `main.go` (+8/-2: two imports, one `Register` line, comment), `main_test.go` (+25, the wiring test), plus the new untracked `internal/server/` (server.go, helpers_test.go, api_test.go). `internal/store`, `internal/config`, `internal/transcript` untouched. The shared fake upstream in `helpers_test.go` is unreferenced today — that is the plan's explicit ask for `stream-assistant-replies-7e8bc4e8` and `model-wiring-and-budget-c97e3b18`, not dead weight to delete.
- The `GET /` question: the plan line says it "keeps returning 404", but the committed tree answers 200 `hello from orc.man` and two committed main tests require that (I checked `git show HEAD`). The coder changed nothing there and flagged it — the right call; changing it would have rewritten committed behavior outside this ticket.

## Style

Matches the house style closely: the comment density and rationale-first voice of `server.go` read like `store.go` (both packages document *why* at each decision, down to crash orders); `warnf`/`Warn` mirrors `store.Store`'s pattern including the set-after-`New` convention; error privacy (store detail to the log, id-only to the client) follows the store's documented contract that its errors may quote paths. Test helpers follow `main_test.go` idioms (`t.Helper`, loops over tables, `t.Fatalf` on arrange failures). Naming (`replyJSON`, `replyError`, `decodeBody`, `Register`) is consistent with the ticket's own vocabulary.

## For the next agent, in priority order

1. **`-race` remains unexercised** — no container here has cgo. The test is structurally clean; run it wherever `devenv shell check` can, once, for the record.
2. **Non-JSON edges under `/v1`** (TRACE → `text/plain` 405; dirty double-slash paths → `text/html` 307, from `ServeMux` itself before routing). If a later ticket wants `/v1` to be *universally* JSON, it needs a cleaning+method wrapper around the mux in `main.go`'s construction; doing it inside `Register` is impossible for the double-slash case.
3. **`transcript.meta` is the whole `store.Meta`** — `next_seq` (and one day `deliveries`) go to the browser. Literal to the ticket ("meta"), harmless now; the front-end tickets may want a narrower view.
4. **`handleList` fully reads every conversation log per call** for `last` — fine at this scale, worth remembering if a list-per-keystroke UI arrives.
5. **`GET /` still answers 200 hello**, contrary to this ticket's plan sentence; `pwa-chat-shell-2a6fd54c` owns it and must also update the two committed main tests.
6. Trivia: a message-POST body past the read cap that *also* holds trailing garbage answers 413 rather than 400 (`isOverLimit` wins the branch) — an absurd-shape-only wrinkle.

---

# commit - b2ef0c8cdbb1

## Commit and rebase — done

### What was committed
One commit on `conversation-http-api-f0f50202`:

- **`b3c781a`** — "Add the /v1 conversation JSON API in internal/server" — 6 files, 1324 insertions(+), 2 deletions(-):
  - `internal/server/server.go` (new)
  - `internal/server/helpers_test.go` (new)
  - `internal/server/api_test.go` (new)
  - `main.go`, `main_test.go`, `README.md` (modified)

`git status --porcelain` showed exactly these six paths and nothing else — no build output, scratch files or editor leftovers to leave behind. All were staged individually (not `git add .`). Commit message follows the repo's style (imperative summary, rationale body).

### Checks before the rebase (on the commit as it stood)
Ran the project's own gate exactly as `config.yaml` `checks.run` describes it:

```
go build -o /dev/null ./...   → clean
go vet ./...                  → clean
gofmt -l .                    → empty
go test ./...                 → all 5 packages ok (orc.man, internal/config, internal/server, internal/store, internal/transcript)
```

**Result: passed.**

### Rebase
`git main` was at `992652e`, which was already the merge-base — the branch sat directly on main's tip. `git rebase main` reported "Current branch conversation-http-api-f0f50202 is up to date": no replay, no conflicts, nothing to resolve, nothing dropped.

### Checks after the rebase
Same gate, re-run with `-count=1` to defeat the test cache: **all green again.**

**Diagnosis: passed before, passed after — done.** The tree never moved, so the pairing was trivially identical, but both sides were measured independently.

### Final confirmation
- `git log --oneline -3`: `b3c781a` (this commit) → `992652e Merge branch 'config-and-data-dir-0ae6fb60'` → `2ca60bf`
- `git merge-base --is-ancestor main HEAD` → true; `git rev-list --count main..HEAD` → **1**: exactly one commit on top of main's tip.
- Working tree clean; no rebase in progress; nothing pushed, forced or rewritten.

### For the next agent
- **`-race` still unexercised here too**: this container also has no C toolchain (`-race requires cgo`), the same environmental limit the coder and review runs reported. The project's merge gate is plain `go test ./...` per `config.yaml` and is green; `devenv shell check`'s `-race` leg remains something to run once where cgo exists.
- Everything the review run recorded (ServeMux's non-JSON TRACE/dirty-path edges under `/v1`, `meta` exposing `next_seq`, `GET /` still answering 200 hello until `pwa-chat-shell-2a6fd54c`) is unchanged by this commit-and-rebase — it is all still accurate for the committed code.
