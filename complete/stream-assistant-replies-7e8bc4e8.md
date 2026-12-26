---
id: stream-assistant-replies-7e8bc4e8
agent: commit
priority: 4
depends-on:
  - model-wiring-and-budget-c97e3b18
  - conversation-http-api-f0f50202
decisions: 3
history:
  - {run: ee42f07a396a, agent: coder, start: "2026-12-24T05:28:20.4006149Z", end: "2026-12-24T06:17:54.765723869Z",
    exit: 0}
  - {run: 115a45e6d6a9, agent: review, start: "2026-12-24T06:17:56.551743655Z", end: "2026-12-24T06:40:17.161650861Z",
    exit: 0}
  - {run: f4a12cc09dcf, agent: coder, start: "2026-12-24T07:34:21.98756276Z", end: "2026-12-24T07:53:53.610907285Z",
    exit: 0}
  - {run: 65d588d096c5, agent: review, start: "2026-12-24T07:53:55.515905794Z", end: "2026-12-24T08:02:47.652010679Z",
    exit: 0}
  - {run: 1474d88273ee, agent: review, start: "2026-12-24T09:07:20.564747628Z", end: "2026-12-24T09:17:51.045508423Z",
    exit: 0}
  - {run: 8e9050ea215c, agent: commit, start: "2026-12-24T09:23:04.700840654Z", end: "2026-12-24T09:26:23.536314804Z",
    exit: 0}
---
# stream assistant replies

## Description

Tokens reach the browser as the model produces them, and the full reply is stored once at the
end. The upstream is local-router speaking the OpenAI streaming format; the client side is
newline-delimited JSON, because `EventSource` cannot POST and `fetch` + a reader needs no
polyfill.

## Acceptance criteria

- `POST /v1/conversations/{id}/messages` with `{"content": ..., "stream": true}` answers
  `application/x-ndjson`: zero or more `{"delta": "..."}` lines, then exactly one
  `{"entry": {...}}` line carrying the persisted assistant entry, then end of body.
- the persisted entry's content is exactly the concatenation of the deltas — a test with a fake
  upstream asserts `got == want` rather than eyeballing it.
- the response is flushed per line: a test reads line by line from a live `httptest` server and
  sees a delta before the terminal line, with a fake upstream that blocks until its first delta
  has been read.
- a client disconnect cancels the upstream request (the fake upstream observes its context
  cancelled) and the partial text is stored as one `assistant` entry with `incomplete: true`
  rather than being thrown away.
- `Project` treats an `incomplete` entry as ordinary assistant text: an interrupted reply stays in
  the model's context as what it is.
- an upstream failure mid-stream ends the body with one `{"error": "..."}` line, and the partial is
  stored `incomplete: true`.
- one request appends one entry: the terminal path cannot double-append, which a test proves by
  counting entries after a streamed turn.
- `stream: false`, and a request with no `stream` key, behave exactly as
  `model-wiring-and-budget-c97e3b18` left them.
- when the model calls `ask_user` mid-stream the deltas stop and the body ends with one
  `{"offer": {...}}` line carrying the appended `choice` entry — id, prompt, options — then closes.
  No `{"entry": ...}` line accompanies it. The turn is **finished**, not suspended: nothing waits on a
  connection, and nothing is held in memory between the question and the answer.
- the answer arriving later is an ordinary append, and the next request carries the completed pair out
  of `Project`. A test does the whole cycle — ask, answer, ask again — and asserts the second request's
  messages contain `ask_user` and its result, so the agent continues with the pick and needs no memory
  of the earlier request.
- sending a plain message while an offer is still live produces a valid request with no dangling call,
  because a live unanswered offer contributes nothing to the projection. That case is tested here, not
  only in the projection table.
- the ndjson framing lives in one helper used by the handler and the test, so the client and the
  server cannot drift apart on the protocol.
- no test reaches the router or the network; the fake upstream from `model-wiring-and-budget-c97e3b18`
  serves deltas on its own.

## Plan

Add `Stream(ctx, req)` to `internal/model`, scanning the upstream `data:` lines and stopping at
`[DONE]`. In the handler, assert `http.Flusher` and write through the framing helper. Keep the
"append once, at the end" rule in the same function that writes the terminal line, so a
half-written stream cannot append early.

_Agents append their results here as they work._

---

# coder - ee42f07a396a

# Streamed assistant replies — `stream-assistant-replies-7e8bc4e8`

Assistant replies now stream to the browser as `application/x-ndjson` while exactly one assistant entry is persisted at the end of the turn. Tree left uncommitted; `go vet ./...` and `go test -count=1 ./...` are green (run twice to rule out flakes in the live-connection tests).

## What was built

### `internal/model` — streaming client (`model.go`)
- `Client.Stream(ctx, req, onDelta)` posts `/chat/completions` with `stream: true` **and `stream_options.include_usage: true`** (without it a streamed reply carries no usage), parses OpenAI-style SSE, and hands every non-empty content delta to `onDelta` in arrival order.
- Returns a `*Reply` shaped exactly like `Complete`'s: `Content` = concatenation of deltas, `ToolCalls` assembled from fragments by index (id/name/argument pieces joined in order), `FinishReason` and `PromptTokens` from the stream's chunks, session headers read as usual.
- `[DONE]` is the only attestation of the end: a body ending without it is `*UpstreamError`, never a short success; malformed payload chunks and over-long lines are upstream failures too. Framing lines (comments, non-`data` fields) and empty deltas are skipped.
- Errors from `onDelta` stop the stream immediately and are returned **unchanged**, so the caller can tell its own write failure from the router's.
- The caller's context is the upstream request's context: cancelling it cancels the router's call (verified from the stub's side).
- `Complete`'s request bytes are unchanged (shared request builder; a test asserts `stream:false` and no `stream_options` on waited requests, byte-checked).

### `internal/server` — streamed endpoint (`stream.go`, `server.go`)
- `POST /v1/conversations/{id}/messages` with `"stream": true` routes to `streamTurn`; **absent or false is the waited endpoint, unchanged**. Sources get it too (shared `postMessage`).
- One framing helper, `ndjson` (one JSON value per line, `EscapeHTML(false)`, **flush after every line**), used by the handler and by the tests' expected-line builders (`wantLine`/`readNDJSON`) — the client and the server cannot drift because both sides encode the same structs through the same framer.
- Wire shape: zero or more `{"delta": "..."}` lines, then exactly **one** terminal line — `{"entry": {...}}`, `{"offer": {...}}`, or `{"error": "..."}` — then the body is over. Status 200 at the head (the turn is created when the head goes out; 201 would be a fiction).
- **Commit point:** the person's message and the response head go out together at the first delta (and before a terminal line for zero-delta turns — e.g. a pure `ask_user`), so anything before the head is still an honest JSON 400/404/502 and any body speaking deltas always has a turn behind it.
- **Terminal append:** the assistant entry or offer is appended once, by `streamTurn` itself, immediately before the terminal line, through the same `appendTurn` the waited path uses — one append per streamed turn, on no refusal path at all.
- **Client disconnect:** upstream cancelled; what reached the connection is stored as one `assistant` entry with `incomplete: true`; empty partials never written.
- **Mid-stream upstream failure:** one terminal `{"error": ...}` line (same `upstreamErrorBody` shape as the waited 502) and the same incomplete partial store.
- **`ask_user` mid-stream:** deltas stop, the `choice` entry is appended, the body ends with one `{"offer": ...}` line, no `"entry"` key anywhere on it; meta `live_offer` set. The answer to a streamed offer is ordinary append, and the next call projects the completed `call_<offer_id>` round-trip; a plain message while the offer is live projects with no dangling call.

### Tests (fake upstream only; loopback `httptest` where timing matters)
- `internal/model/stream_test.go` — SSE stream stub: request shape, delta order/concatenation, `[DONE]`-stops-reading-while-connection-open, tool-call fragment assembly, unattested/`garbage` stream failures, refusal parity with `Complete`, caller-cancellation-reaches-upstream, callback-error passthrough, framing-noise skipping.
- `internal/server/helpers_test.go` — `fakeUpstream` gained `StreamScript` (deltas, streamed tool call, `FailAfter`, `NoDone`, per-chunk `Gate`) plus `testServer.live()`.
- `internal/server/stream_test.go` — content type and exact delta/terminal line bytes; **persisted content == joined deltas, as a string comparison**; flush proof through a real socket (fake cannot write delta 2 until the test has read delta 1's line); exactly-one-append; streamed offer (one offer line, no entry line, log + `live_offer`); streamed offer answered → completed round-trip in next request; live streamed offer + plain message → no `tool_calls`/`tool` in projection; mid-stream failure → two deltas + one error line + incomplete partial + log warning; **live client-disconnect test** (first delta read, cancel, fake observes upstream cancellation, partial stored `incomplete: true`, next call reads it as ordinary assistant text); refusal-before-head → plain JSON 502, nothing appended; `stream:false`/absent → unchanged 201 waited answer, bad key still 400.
- `transcript.Project` needed no change: `incomplete` assistant entries already project as ordinary assistant text (existing unit case, plus end-to-end proof through the API).

### README
Models and API sections updated: streaming call shape, `[DONE]` semantics, the ndjson endpoint contract, and the one deliberate departure from "a failed turn appends nothing" (mid-stream partials stored `incomplete: true`).

## Verification
- `go vet ./...` clean; `gofmt -l .` empty.
- `go test -count=1 ./...` green across all packages; `-count=2` on the two touched packages green (no flake in the gate/live tests).
- `-race` could not run here: `go: -race requires cgo` and no C toolchain in this container. The concurrent paths (gated fake writers, live cancels) were instead exercised twice and are written so a missed flush or missed cancel fails with an explicit `t.Fatal` rather than a hang.
- Tests reach no router and no external network: all model traffic goes to in-process fakes or same-process `httptest` loopback servers. `check.sh` (live-router check, untouched) still compiles its package (`go vet` covers it via the tag-excluded file; `go build ./...` clean).

## Files
- Modified: `internal/model/model.go`, `internal/server/server.go`, `internal/server/helpers_test.go`, `README.md`
- New: `internal/model/stream_test.go`, `internal/server/stream.go`, `internal/server/stream_test.go`
- Not committed, per instruction.

---

# review - 115a45e6d6a9

## Review of stream-assistant-replies-7e8bc4e8

**Verdict: take it with two small fixes** — the feature does what every acceptance criterion asks, verified by running the suite and by mutation-testing the load-bearing claims; but there is one real misclassification race in `streamTurn` and one doc/code inconsistency the coder's own summary asserts, both in `internal/server/stream.go`, either of which can lose a streamed offer or write an empty entry.

### 1. Does it do what the ticket asked (criteria one at a time)

| Criterion | Status | Evidence |
|---|---|---|
| `stream:true` answers `application/x-ndjson`: delta lines, exactly one `{"entry":...}`, then body ends | yes | `streamTurn` writes via `ndjson`; commit sets the content type and status; `TestAStreamedTurnAnswersDeltaLinesThenOneEntryLine` reads the live socket line by line and asserts no line after the terminal one |
| persisted content == concatenation of deltas, `got == want` | yes | string comparison in that test, plus the store itself is read in `TestOneStreamedTurnAppendsThePersonAndTheAnswerAndNothingElse` |
| flushed per line, live httptest, fake blocks until first delta read | yes | gate test fails at 5s when I deleted `n.flusher.Flush()` from `ndjson.write` in a scratch copy — the test is real, not tautological |
| disconnect cancels upstream (fake observes ctx), partial stored `incomplete:true` | yes | fake's gate closes `sawCancellation` on `ctx.Done()`; deleting the `storePartial` call fails the test; deleting `newRequest`'s ctx derivation (mutation to `context.WithoutCancel`) fails the model-level test |
| `Project` reads `incomplete` as ordinary assistant text | yes | already existed (`transcript.go:60`, unit case at `transcript_test.go:154`), now also proven end-to-end through the API |
| mid-stream failure → one `{"error":...}` line + incomplete partial | yes | `TestAMidStreamUpstreamFailureEndsWithOneErrorLineAndStoresThePartial`; error body shared with the waited 502 via `upstreamErrorBody` |
| one request appends one entry, proven by counting | yes | count test fails when I inserted a second `appendTurn` in the scratch copy |
| `stream:false` / absent key unchanged | yes | answered-shape test (201, JSON, unknown-field refusal kept) plus byte-level request parity in the model package (`stream:false` literal, no `stream_options`) |
| `ask_user` mid-stream → one `{"offer":...}` line, no entry line, finished not suspended | yes | offer test asserts no `"entry"` key, `live_offer` set, log holds message+choice |
| answer later, next request carries completed pair; full cycle test | yes | `TestAStreamedOfferIsAnsweredAndProjectedLikeAnyOther` asserts `call_<offer_id>` + tool result; answering via `Store.Append` matches the codebase's existing pattern (`model_test.go:400`) — there is no answer endpoint |
| plain message with live offer → no dangling call, tested here | yes | dedicated test asserts no `tool_calls`/`tool` messages |
| ndjson framing in one helper used by handler and tests | yes | `ndjson`/`wantLine`/`readNDJSON` share the encoder and structs |
| no test reaches router/network | yes | loopback only; the live-router check sits behind the `routercheck` tag, untouched |

### 2. Is it correct

Build, `go vet ./...`, `gofmt -l .` all clean; `go test -count=1 ./...` green, `-count=2` green on the two touched packages. `-race` genuinely cannot run here (no C toolchain), same constraint the coder reported — the gated/channel tests should get a `-race` pass on a machine that has one.

Nothing out of scope changed: the `server.go` refactor (`upstreamErrorBody`, `noteTurn`) is exactly the shared surface the streamed path needs and preserves the waited path's bytes, log lines and meta semantics; the `newRequest` extraction keeps Complete's headers and deadline identical.

Issues to fix, in order:

1. **`internal/server/stream.go`, `streamTurn` switch (~line 240): the disconnect case matches a successful turn.** `case r.Context().Err() != nil:` sits before `case err != nil:` and does not require `err != nil`. If the client disconnects in the window between the upstream's last chunk and this check — a user closing the tab as the reply visibly finishes — a *successfully completed* turn takes the disconnect branch: the full text is stored with `incomplete: true`, `noteTurn` is skipped (no `last_prompt_tokens`), and for a streamed `ask_user` **the offer entry is never appended at all** — the question vanishes and a truncated sentence stands in its place. Right shape: gate the branch on the stream having actually failed (`case err != nil && r.Context().Err() != nil:`) and let `err == nil` fall through to append + terminal line, whose failed write is already logged. No test covers this window; an injection-style test (cancel the ctx after a clean script, before the switch) would pin it.

2. **`storePartial` has no empty guard, contradicting the file's stated invariant.** The header comment and the submission both say "empty partials never written", but both `storePartial(id, st.text.String())` call sites can reach it with `st.text` empty: `commit()` flips `committed` at the first delta, and if that delta's `fr.write` itself fails (client gone; context already or momentarily cancelled), `st.text` is empty while `committed` is true — either the disconnect branch or the mid-stream branch then appends an empty-content `incomplete: true` assistant entry. Harmless to projection, but it makes the documented absolute claim false. One line: return when `text == ""` (or check `st.text.Len() > 0` at the call sites).

Nits, not blockers:

3. `stream_test.go` `countingFlusher.flushes` is incremented and never asserted — drop the counter or assert it; as is it is decoration.
4. `readNDJSON` uses `err == io.EOF`; the codebase idiom (including `scanStream` in the same feature) is `errors.Is`.
5. `scanStream`'s "a stream line is over N bytes" (`bufio.ErrBufferFull`) detail is effectively unreachable for `data:` lines — a long partial line fails JSON parsing first and reports "a stream chunk is not readable" instead. Both are `ErrUpstream`, so the behavior is right and only the wording is unreachable; no test either way.

### 3. Is it written like the rest of the code

Yes, convincingly: the reasoning-first prose comments, error text that names what a person can act on, one-function-one-decision structure (`commit`, `delta`, `noteTurn`, `storePartial`), fakes that extend the existing `fakeUpstream`/`testServer` scaffolding rather than a new harness, and a README update in the established voice that flags the one deliberate departure from "a failed turn appends nothing". Test names are full sentences like the existing ones.

### Verification log

- `go build ./...`, `go vet ./...`, `gofmt -l .`, `go test -count=1 ./...`, `go test -count=2 ./internal/model ./internal/server` — all green in /work.
- Six mutations in /tmp copies, each caught by exactly the test that claims it: drop per-line flush → gate test fails; commit before the model call → refused-before-delta test fails; double `appendTurn` → one-append test fails; ignore `[DONE]` → stop-at-DONE test fails; `WithoutCancel` on the upstream ctx → caller-cancellation test fails; skip `storePartial` on disconnect → disconnect test fails.
- /work confirmed byte-for-byte as handed: same 4 modified + 3 new files, `git diff --stat` identical (592 insertions / 58 deletions), no new files.

The next agent owes the tree two edits in `internal/server/stream.go` — the `err != nil` requirement on the disconnect case (item 1, the consequential one) and the empty-partial guard (item 2) — ideally with a test for the first.

---

# coder - f4a12cc09dcf

# Streamed assistant replies — review fixes (follow-up run)

The two edits the review left owed are in, each pinned by a test, plus the two non-blocking nits in the same files. `go vet ./...`, `gofmt -l .` and `go test -count=1 ./...` are green (touched packages also at `-count=2`). Tree left uncommitted.

## 1. The disconnect case no longer matches a completed turn (the consequential one)

`internal/server/stream.go`, `streamTurn`: the branch is now `case err != nil && r.Context().Err() != nil:`. A model call that returned cleanly falls through to the commit, the single `appendTurn`, `noteTurn` and the terminal line even when the request context has just been cancelled — so a client that closes the tab as the reply visibly finishes no longer has its full text relabelled `incomplete: true`, no longer loses its `last_prompt_tokens` meta write, and a `ask_user` landing on the last chunk no longer vanishes with no offer in the log. The only thing a dead connection costs a completed turn is the terminal line's failed write, which that path already logs. File header gained the paragraph stating this, and the case comment says why `err != nil` belongs there.

**Test:** `TestACancelAsTheStreamCompletesStillAppendsTheWholeTurn` (`internal/server/stream_test.go`) injects the window rather than racing it. `lateCancelContext` is a request-context double that reports `Err() == context.Canceled` on demand while `Done()` stays shut — nothing in `net/http` consults `Err()` on a live exchange, so the upstream stream completes untouched and only the switch after the call can see the hang-up. The fake flips it in its `Gate` immediately before writing the `[DONE]` line (after every content chunk, before `streamTurn`'s next look at the context), making the ordering deterministic: flip < `[DONE]` written < read < `Stream` returns < switch. Two subtests — an answered turn (entry stored whole and *not* incomplete, terminal `{"entry":...}` line present, meta `last_prompt_tokens` recorded, no "hung up" warning) and an `ask_user` that lands last (the `choice` entry appended, `live_offer` set, exactly one bare offer line). Mutation-checked in a scratch copy: reverting the gate to `case r.Context().Err() != nil:` fails both subtests (2 lines instead of 3; 0 lines instead of the offer). The pre-existing live disconnect test and mid-stream failure test still pass unchanged — both are `err != nil`, so their branches are untouched.

## 2. The empty partial is never written — now in code

`storePartial` returns without appending when `text == ""`, making the file's stated invariant self-enforcing rather than a promise about callers (it is reachable: `commit()` flips `committed` at the first delta, and if that first write itself fails, `committed` is true while `text` is empty — either incomplete-store branch would otherwise append an empty assistant entry). The disconnect branch also gained an honest second log line for that shape ("the caller hung up as the stream began; there was no partial to store"), so the log never claims a storage that did not happen.

**Test:** `TestAnEmptyPartialIsNeverStored` — `storePartial(id, "")` appends nothing; `storePartial(id, "…")` appends the one incomplete assistant entry. Mutation-checked: deleting the guard fails it. This needed a `Server *Server` field on the test scaffolding (`helpers_test.go`) so a test can reach the method; the helper constructs the same `srv` the mux serves, nothing else changed.

## Nits taken (same two files, both review-named)

- `countingFlusher` → `nopFlusher`: the never-asserted flush counter is gone; flush assertions remain where they are real, through the live-connection tests.
- `readNDJSON` now uses `errors.Is(err, io.EOF)`, the codebase idiom.

Nit 5 (`scanStream`'s unreachable `bufio.ErrBufferFull` wording) was left alone per the review's own assessment — behavior is right, only wording.

## Verification

- `gofmt -l .` empty; `go vet ./...` clean; `go build ./...` clean.
- `go test -count=1 ./...` green across all packages; `go test -count=2 ./internal/server ./internal/model` green; the four disconnect/completion-race tests run again individually, all pass.
- Both fixes mutation-tested in `/tmp` copies (revert each, confirm exactly the new test fails, restore); the scratch copies were deleted.
- `-race` remains impossible in this container (`-race requires cgo`, no C toolchain) — same constraint both prior runs reported; the new test adds no concurrency (it is fully synchronous through a recorded response).
- No test reaches a router or external network; the new tests ride the existing fake upstream and `httptest` only.

## Files this run

- Modified: `internal/server/stream.go` (both fixes, doc comments), `internal/server/stream_test.go` (two new tests + `lateCancelContext` + `hangUpAsItCompletes` helper, `nopFlusher`), `internal/server/helpers_test.go` (`testServer.Server` field).
- `README.md` needed no change: its streaming section already described the fixed semantics ("a person who hung up mid-stream", the `incomplete: true` partial), never the completion-race misclassification.
- Nothing committed, per instruction.

---

# review - 65d588d096c5

## Review of stream-assistant-replies-7e8bc4e8 (follow-up run)

**Verdict: take it as it stands.** The two fixes the previous review owed are in, each pinned by a test whose failure I reproduced by mutation, the nits it named are gone, and nothing regressed. I found nothing new that needs changing.

### 1. Does it do what the ticket asked (criteria one at a time)

I re-verified the whole acceptance list against the current tree, not the first submission's description. All hold; the items the follow-up run touched are marked:

| Criterion | Status | Evidence (checked by running, not reading) |
|---|---|---|
| `stream:true` → `application/x-ndjson`, delta lines, exactly one `{"entry":...}`, body ends | yes | `TestAStreamedTurnAnswersDeltaLinesThenOneEntryLine` reads the live socket line by line, compares raw bytes against `wantLine` (the handler's own framer), asserts no line after the terminal one |
| persisted content == joined deltas, `got == want` | yes | string comparison in that test, and the store itself is read in the one-append test |
| flushed per line, live `httptest`, fake blocks until first delta read | yes | `TestEachStreamedLineReachesTheClientBeforeTheNextIsWritten` — **mutation-checked by me**: deleting `n.flusher.Flush()` from `ndjson.write` fails exactly this test (the second delta never arrives; the client gets the post-timeout error line instead) |
| disconnect cancels upstream (fake observes ctx), partial stored `incomplete:true` | yes | live-connection test with the gate observing `ctx.Done()`; the projection of the partial as assistant text is asserted in the same test |
| `Project` reads `incomplete` as ordinary assistant text | yes | `internal/transcript` doc + `kindTurn` pass-through; end-to-end proof through the API in the disconnect test |
| mid-stream failure → one `{"error":...}` line + incomplete partial | yes | dedicated test, 3 lines, error body shares `upstreamErrorBody` with the waited 502 |
| one request appends one entry, proven by counting | yes | count test green at `-count=2` |
| `stream:false` / absent key unchanged | yes | 201/JSON answer test, `"Streams"` still 400, byte-level request parity (`"stream":false`, no `stream_options`) in the model package |
| `ask_user` mid-stream → one `{"offer":...}` line, no `"entry"` key, finished not suspended | yes | offer test asserts exactly that, plus `live_offer` and the two log entries |
| ask–answer–ask cycle, second request carries `ask_user` + result | yes | `TestAStreamedOfferIsAnsweredAndProjectedLikeAnyOther` asserts `call_<offer_id>` and the `tool` result in the next upstream request |
| plain message with live offer → no dangling call, tested here | yes | dedicated test asserts no `tool_calls`/`tool` and the exact projected texts |
| framing in one helper used by handler and tests | yes | `ndjson`/`wantLine`/`readNDJSON` over the same encoder and structs |
| no test reaches router/network | yes | in-process fakes and loopback only; the live-router check compiles under its tag (`go vet -tags routercheck ./internal/model` clean) and was untouched |

**The two owed fixes, specifically:**

1. `streamTurn`'s disconnect case is now `err != nil && r.Context().Err() != nil` (`internal/server/stream.go:258` area). `TestACancelAsTheStreamCompletesStillAppendsTheWholeTurn` injects the window deterministically — `lateCancelContext` flips `Err()` at the fake's gate after every content chunk and before `[DONE]`; `Done()` stays nil-channelled so the upstream stream cannot be disturbed. **I mutation-checked it**: reverting to `case r.Context().Err() != nil:` fails both subtests (2 lines instead of 3; 0 lines instead of the offer) and nothing else I ran. The pre-existing disconnect and mid-stream tests take `err != nil` genuinely, so they are untouched by the gate.
2. `storePartial` returns on `text == ""`, and `TestAnEmptyPartialIsNeverStored` pins both arms. **Mutation-checked**: neutralising the guard fails exactly that test.

### 2. Is it correct

- `go build ./...`, `go vet ./...`, `go vet -tags routercheck ./internal/model`, `gofmt -l .` — all clean.
- `go test -count=1 ./...` green; `go test -count=2 ./internal/server ./internal/model` green. `-race` genuinely cannot run here (`-race requires cgo`, no C toolchain) — same constraint all three runs reported; if anyone has a cgo machine, a `-race` pass on the two touched packages is still owed, but the new follow-up test adds no new concurrency.
- I walked the remaining branches for misclassification: first-delta write failure with ctx already cancelled → disconnect branch, empty-text arm, no entry written; write failure with ctx *not yet* cancelled (the net/http cancel race) → falls to the mid-stream branch, `storePartial`'s guard keeps it empty-free either way. No path I could construct double-appends or writes an empty or mislabelled entry.
- Scope: the changed surface is exactly `stream.go` (fixes + doc comments), `stream_test.go` (two tests + `lateCancelContext` + `nopFlusher`), `helpers_test.go` (the `Server` field the empty-partial test needs). `README.md`'s streaming section already described the fixed semantics, so leaving it alone was right.
- **Tree confirmed byte-for-byte as handed** after all my runs: same 4 modified + 3 untracked files, `git diff --stat` identical (599 insertions / 60 deletions), checksums compared before/after — unchanged. All mutations ran in a `/tmp` copy, since deleted.

### 3. Is it written like the rest of the code

Yes. Full-sentence test names, reasoning-first comments (the disconnect-case comment says *why* `err != nil` belongs there, which is what a future reader needs to not "simplify" it away), the guard documented as "the file's promise made code", and the fake extensions ride the existing `fakeUpstream`/`testServer` scaffolding. The injected-race test states plainly that it injects rather than races.

### Remaining nits (non-blocking, nobody owes these)

- The prior nit 5 stands as previously assessed: `scanStream`'s `bufio.ErrBufferFull` detail is effectively unreachable (an over-long `data:` line fails JSON parsing first). Right behaviour, dead wording; deferred by the last review and unchanged — fine.
- `TestStreamFalseAndNoStreamKeyStillAnswerOneWaitedTurn` checks `Content-Type` twice (the `ndjson` substring check is unreachable after the `application/json` prefix check). Decorative.
- `fakeUpstream`'s `FailAfter: 0` means "no failure" rather than "fail before any delta"; documented in the field comment, and a test wanting that shape uses `Reply`, so it is a convention, not a trap.

### What the next agent needs to know

Nothing owed on this ticket. If anything further touches `streamTurn`'s switch, keep the `err != nil &&` on the disconnect case — `TestACancelAsTheStreamCompletesStillAppendsTheWholeTurn` is its guard rail. The only genuinely open thread is a one-time `-race` run of `internal/server` and `internal/model` on a machine with a C toolchain.

---

# review - 1474d88273ee

## Review of stream-assistant-replies-7e8bc4e8 (final review)

**Verdict: take it as it stands.** The two fixes the first review owed are present, each pinned by a test whose failure I reproduced myself by mutation; the full acceptance list holds against the current tree; I found nothing new that needs changing.

### 1. Does it do what the ticket asked (criteria one at a time)

Re-verified against the working tree, by running, not by trusting the submission:

| Criterion | Status | Evidence |
|---|---|---|
| `stream:true` → `application/x-ndjson`: delta lines, exactly one `{"entry":...}`, body ends | yes | `TestAStreamedTurnAnswersDeltaLinesThenOneEntryLine` reads the live socket line by line, compares raw bytes against `wantLine` (the handler's own framer), asserts no line after the terminal one |
| persisted content == concatenation of deltas, `got == want` | yes | string comparison in that test; the store itself is read in the one-append test |
| flushed per line, live `httptest`, fake blocks until first delta read | yes | `TestEachStreamedLineReachesTheClientBeforeTheNextIsWritten` — **mutation-checked by me**: replacing `n.flusher.Flush()` with a no-op fails exactly this test (the gated fake never releases, the client gets the deadline error line instead of delta 2) |
| disconnect cancels upstream (fake observes ctx), partial stored `incomplete: true` | yes | live-connection test with the gate observing `ctx.Done()`; **mutation-checked at the model layer**: `context.WithoutCancel` in `newRequest` fails `TestACallerWhoHangsUpCancelsTheUpstreamStream` |
| `Project` treats `incomplete` as ordinary assistant text | yes | `Project` never reads the flag (`kindTurn` pass-through; no `Incomplete` reference in `internal/transcript` at all), so it holds structurally; also proven end-to-end through the API in the disconnect test |
| mid-stream upstream failure → one `{"error":...}` line + incomplete partial | yes | dedicated test: exactly 3 lines, error body shares `upstreamErrorBody` with the waited 502, partial stored `incomplete: true`, warning logged |
| one request appends one entry, proven by counting | yes | `TestOneStreamedTurnAppendsThePersonAndTheAnswerAndNothingElse` counts exactly two entries with the right seq numbers |
| `stream:false` / absent key unchanged | yes | 201/JSON answer test, unknown key still 400, byte-level request parity (`"stream":false`, no `stream_options`) asserted in the model package against the same stub |
| `ask_user` mid-stream → one `{"offer":...}` line, no `"entry"` key, finished not suspended | yes | offer test asserts one delta + one bare offer line, choice entry in the log, `live_offer` set; nothing waits on the connection |
| ask–answer–ask cycle; next request carries `ask_user` + its result | yes | `TestAStreamedOfferIsAnsweredAndProjectedLikeAnyOther` asserts `call_<offer_id>` and the `tool` result in the follow-up upstream request |
| plain message with live offer → no dangling call, tested here | yes | dedicated test asserts no `tool_calls`/`tool` messages and the exact projected texts |
| ndjson framing in one helper used by handler and tests | yes | `ndjson`/`wantLine`/`readNDJSON`/`trimmedWant` all ride one encoder over the same structs |
| no test reaches the router or the network | yes | grep confirms only `httptest` loopback and closed-port fixtures; the live-router check sits behind the `routercheck` build tag, untouched, and compiles (`go vet -tags routercheck ./internal/model` clean) |

**The two owed fixes specifically:**
1. `internal/server/stream.go` — the disconnect case is now `case err != nil && r.Context().Err() != nil:` with a comment explaining why. `TestACancelAsTheStreamCompletesStillAppendsTheWholeTurn` injects the window deterministically (`lateCancelContext` flips `Err()` at the fake's gate after all content, before `[DONE]`; `Done()` stays shut so the upstream stream is undisturbed). **I mutation-checked it**: reverting to `case r.Context().Err() != nil:` fails both subtests (2 lines instead of 3; 0 lines instead of the offer) and nothing else I ran. The live-disconnect and mid-stream-failure tests take `err != nil` genuinely, so they are untouched by the gate.
2. `storePartial` returns on `text == ""`, making the file's stated invariant self-enforcing; `TestAnEmptyPartialIsNeverStored` pins both arms. **Mutation-checked**: deleting the guard fails exactly that test.

### 2. Is it correct

- `go build ./...`, `go vet ./...`, `go vet -tags routercheck ./internal/model`, `gofmt -l .` — all clean.
- `go test -count=1 ./...` green across all packages; `-count=2` on the two touched packages green; the streaming test subset ran at `-count=3` green (the gated/live tests are not flaky here).
- `-race` genuinely cannot run in this container (`CGO_ENABLED=1` → `C compiler "gcc" not found`) — the fourth run to report the same wall. A one-time `-race` pass on `internal/server` and `internal/model` on a cgo machine remains the single open thread; the tests that matter under race are channel-synchronised rather than sleep-based, so this is diligence, not suspicion.
- I walked the misclassification corners myself: first-delta write failure with ctx cancelled → disconnect branch, empty-text arm, honest second log line, nothing appended beyond the person's message; write failure with ctx not yet cancelled → mid-stream branch, `storePartial`'s guard keeps it empty-free; store refusal at commit → commitErr case matches first, plain JSON, nothing written; completed turn with ctx cancelled → append, note, terminal line, failed write logged. No path double-appends or writes an empty or mislabelled entry.
- Scope: exactly four modified + three new files, all streaming-related. The `server.go` refactor (`upstreamErrorBody`, `noteTurn` extraction) preserves the waited path's bytes and its exact log strings (`"model call for conversation %s: %v"` is character-identical to the old composed subject); `Complete`'s request stays byte-identical (`StreamOptions` is a nil pointer with `omitempty`, tested). `helpers_test.go` gains only the `Server` field the empty-partial test needs.
- **Tree confirmed byte-for-byte as handed** after all my runs: checksums of all seven files compared before/after — unchanged; `git diff --stat` still 599 insertions / 60 deletions. All five mutations ran in a `/tmp` copy, since deleted.

### 3. Is it written like the rest of the code

Yes. Full-sentence test names; reasoning-first comments that say *why* (`err != nil` belongs in the disconnect case, why commit and head travel together); one-decision functions (`commit`, `delta`, `storePartial`, `noteTurn`); the fakes extend the existing `fakeUpstream`/`testServer` scaffolding instead of a new harness; the README update is in the established voice and flags the one deliberate departure from "a failed turn appends nothing". The injected-race test states plainly that it injects rather than races — the right honesty for the trick it pulls.

### Remaining nits (non-blocking, nobody owes these)

- `TestStreamFalseAndNoStreamKeyStillAnswerOneWaitedTurn`: the `ndjson` substring check is unreachable after the `application/json` prefix check. Decorative.
- `scanStream`'s `bufio.ErrBufferFull` detail stays as previously assessed: an over-long `data:` line fails JSON parsing first, so that wording is dead. Right behaviour either way.
- `TestAStreamedOfferIsAnsweredAndProjectedLikeAnyOther` resets `ts.Upstream.Reply = nil` when it is already nil. Decorative.

### What the next agent needs to know

Nothing owed on this ticket. Keep the `err != nil &&` on `streamTurn`'s disconnect case — `TestACancelAsTheStreamCompletesStillAppendsTheWholeTurn` is its guard rail. The only genuinely open item is the one-time `-race` run of the two touched packages on a machine with a C toolchain.

---

# commit - 8e9050ea215c

# Commit & rebase — stream assistant replies

## What was done

1. **Committed the task's work**, once, on the branch. `git status --porcelain` showed exactly the seven files this task's runs produced — no build output or scratch files in the tree — so all seven were staged and committed: `e9da230` "Stream assistant replies to the browser as newline-delimited JSON" (7 files, +2400/−60: `README.md`, `internal/model/model.go`, `internal/server/server.go`, `internal/server/helpers_test.go` modified; `internal/model/stream_test.go`, `internal/server/stream.go`, `internal/server/stream_test.go` new).

2. **Checks before the move** (the project's own gate — `config.yaml` `checks.run` plus the extra `scripts/check` steps): `go build ./...` (into a scratch dir, per `scripts/check`'s read-only-tree rationale), `go vet ./...`, `go vet -tags routercheck ./...`, `gofmt -l .` empty, `go test -count=1 ./...` green across all packages. **Pre-rebase verdict: passed.**

3. **Rebased onto main** (`d7789c0` → `e2fc9a6`, which gained the source-event-protocol and embedded-chat-page work). One conflict, in `internal/server/helpers_test.go`: the `testServer` literal in `newServed`, where main had wrapped the handler (`handler: RejectDotSegments(mux)`) and this task had added a field (`Server: srv`). Resolved by keeping both — the literal now carries `Server: srv` **and** `handler: RejectDotSegments(mux)`. Nothing was dropped from either side; `git show` of the rebased commit confirms its only change to that line is adding `Server: srv`, leaving main's wrapper intact. The struct's `Server` field declaration had auto-merged cleanly. No semantic fallout: the new source-protocol and chat-page code coexists with the streaming path with no test interference.

4. **Checks after the rebase**, same battery: build, vet, vet-routercheck, gofmt all clean; `go test -count=1 ./...` green across all packages (including the new `internal/sources` package main brought in); `go test -count=2 ./internal/server ./internal/model` green. **Post-rebase verdict: passed.**

**Diagnosis pairing: passed before, passed after — done.**

## Caveats

- `./scripts/check` includes `go test -race`, which cannot run in this container (`-race requires cgo`, no C toolchain — the fifth run to hit the same wall; the script itself passed every step before dying at that one). The project's own merge gate in `config.yaml` is the plain `go test ./...`, which is what ran and passed both before and after. The one-time `-race` pass on the two touched packages on a cgo machine remains the single open thread the prior reviews flagged — unchanged by this run.
- `go build -o /dev/null ./...` (config.yaml's literal line) fails on this toolchain for multiple packages writing to a non-directory; the build was run into a scratch directory exactly as `scripts/check` does it. Toolchain quirk, not a tree problem.

## Final state

- `git log --oneline -3`: `0595e91` (this task's single commit) on top of `e2fc9a6` (main's tip, unchanged while I worked — no second rebase needed).
- `git merge-base --is-ancestor main HEAD`: yes.
- Working tree clean; no rebase in progress; nothing pushed.

## For the next agent

The branch carries the reviewed-and-approved streaming work exactly as the final review left it, plus the one-line conflict resolution described above. If anything further touches `internal/server/helpers_test.go`'s `newServed`, both the `Server` field and the `RejectDotSegments` wrapper are load-bearing. Keep the `err != nil &&` on `streamTurn`'s disconnect case (guard-railed by `TestACancelAsTheStreamCompletesStillAppendsTheWholeTurn`). The outstanding `-race` run is still owed wherever a C toolchain exists.
</result>
<parameter name="goal_completed">true
