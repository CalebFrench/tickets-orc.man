---
id: conversation-compaction-e421c72c
agent: commit
priority: 4
depends-on:
  - model-wiring-and-budget-c97e3b18
  - conversation-http-api-f0f50202
decisions: 2
history:
  - {run: 0283b4a7bf4f, agent: coder, start: "2026-12-24T05:44:03.636493768Z", end: "2026-12-24T07:34:22.031197826Z",
    exit: 0}
  - {run: fc1f80d68327, agent: review, start: "2026-12-24T07:34:23.481124564Z", end: "2026-12-24T07:48:55.712029141Z",
    exit: 0}
  - {run: b40ad5ad5ca1, agent: coder, start: "2026-12-24T08:07:21.875852866Z", end: "2026-12-24T09:07:39.546450362Z",
    exit: 0}
  - {run: f6be1211994a, agent: review, start: "2026-12-24T09:07:41.076276331Z", end: "2026-12-24T09:14:46.384402346Z",
    exit: 0}
  - {run: b2f8f5c61d4b, agent: commit, start: "2026-12-24T09:26:58.984304974Z", end: "2026-12-24T09:41:39.78865388Z",
    exit: 0}
---
# conversation-compaction

<!-- A `depends-on:` line in the frontmatter above holds this ticket until the tasks its
     references reach complete/, and a reference there names a ticket in this project's
     mailbox and no other: there is no `<project>:<id>` form for a dependency, and a
     reference with one on the front matches nothing here, so the poll refuses the ticket
     rather than run it as though it waited on nobody. -->

## Description

A conversation never ends and the store never deletes, so a long one eventually outgrows the
model's context. The answer here is not to drop old turns from every request: it is to close the
conversation over and start a new one that opens with a **handoff** — what we are doing, what we
have done, what is in the middle of. Nothing is deleted and the old log is untouched, so what is
lost is only what the model holds, and a person can still read the whole thread.

The one method is meant to be swappable. A strategy decides *what the handoff says* and nothing
else; creating the conversation, writing the handoff entry, linking the two, refusing a cut with
an offer live and recording the numbers are written once, outside the strategy. Otherwise a new
method re-implements the cut-over too, and comparing methods tells you nothing about which
summariser won — you would be comparing two different cut-overs that happen to differ in one place.

Today's method: force one turn whose only tool is `compact`, and take its arguments as the handoff.
Because a forced `tool_choice` is not honoured the same way by every OpenAI-compatible backend, a
second method asks for the same text as ordinary assistant content with no tools offered at all —
nearly free to have, one config value apart, and the first thing to compare against.

**Known gap, deliberately not closed here.** A source names its conversation by its own session
key, and compaction changes which conversation that is. Until `repoint-source-session-key-58c91625`
exists, a source keeps appending to the *old* conversation while the person reads the new one. Say
so in the README rather than leaving it to be discovered: the cut-over is still correct, it is the
source's side that lags.

## Acceptance criteria

- `internal/compact` exposes one interface whose single method returns the handoff text for a log,
  and a config key `compaction.method` names the implementation, default `tool`. An unrecognised
  value fails at start naming the key and the values it accepts, the way an unset
  `router.base_url` does. Nothing outside that package knows which one it got.
- the `tool` method sends one request carrying the projected history, offers `tools` of exactly one
  function `compact` (parameters `{summary: string}`), and `tool_choice` forcing that function; the
  handoff is the `summary` from the returned `arguments`. A test asserts the fake upstream received
  exactly one tool and the `tool_choice` naming it.
- the `text` method sends the same history with no `tools` and takes the assistant's `content` as
  the handoff. Both methods are tested, and this ticket records which `tool_choice` forms
  `http://fwd1:8192/v1` actually honours — if it does not honour the named form, that is the finding
  to write here, not a reason to delete the method.
- the compaction request offers no other tool. A model that answered with `ask_user` would open an
  offer across the boundary, which is the one state this ticket refuses to create.
- compaction appends **nothing** to the conversation it is compacting: a test asserts that log has
  the same entries and the same meta sequence number before and after. The endpoint that triggers it
  does not answer the person with the handoff.
- the new conversation's first entry is the handoff, written once, and its meta holds
  `continues: <old id>` while the old conversation's meta gains `continued_by: <new id>`. A test
  asserts both directions, and that compacting an already-compacted conversation creates no second
  child.
- projecting the new conversation twice yields byte-identical messages: the handoff is stored text,
  never recomputed, so `transcript.Project`'s determinism survives the cut-over.
- compaction refuses when the conversation has a live offer, naming the `offer_id` and saying why,
  and creates nothing. This is also why the trigger fires after a reply is appended: that is the one
  moment with nothing live, so the cut lands on a clean seam and no question/answer pair is split.
- the new conversation's meta records `compaction.method`, the `last_prompt_tokens` the old
  conversation last reported, and the handoff's own token count from the compaction call's reported
  `usage`. All three are asserted present: without them a method cannot be compared to another, and
  swapping methods becomes opinion.
- the handoff is asked for in a fixed shape — doing, done, in the middle of, open questions — with a
  stated cap of 500 tokens. Over the cap it is stored as it came and logged once naming the
  conversation, because a handoff truncated mid-sentence is worse than one slightly over.
- `GET` on the new conversation reports its `continues` id, so the client has the link to render
  "continued from…" whenever the front end exists.
- no test reaches the router or the network: both methods run against the shared fake upstream, and
  `go test ./...` passes with no route to any model.

## Plan

`internal/compact`: the `Strategy` interface, `tool.go`, `text.go`, and one exported entry point the
server calls. The cut-over itself — create the conversation, write the handoff entry, set both meta
links, refuse a live offer, record the three numbers — is one function that takes a `Strategy` as
its only variable, so no method can reach around it.

The trigger belongs to this ticket, not to `model-wiring-and-budget-c97e3b18`: after a reply is
appended, compare the `last_prompt_tokens` that ticket persists against `context length × 0.8` for
the model the *next* call will use, and compact when crossed. A 4xx naming a context overflow is the
second trigger — compact once and retry once, which is what makes an over-tight estimate unnecessary
rather than merely absent.

The threshold protects this ticket's own request, not the chat call: the compaction turn has to
carry the whole history, so it must fire while the history still fits, with the remaining twenty per
cent as room for the handoff to come back. That is the argument for 0.8, and the reason not to raise
it.

It is 0.8 of the **working window** (`model.max_context_tokens`), not of the engine's `n_ctx`. The
reported `n_ctx` on the llm models here is 262144, and 80% of that is a conversation nobody should
want to re-prefill; the window is the small number that decides, `n_ctx` is the big number the
overflow path reacts to. Where no working window is configured, compaction falls back to 0.8 of
`n_ctx` and says so once in the log, so a missing setting shows up as a choice rather than a surprise.

_Agents append their results here as they work._

---

# coder - 0283b4a7bf4f

## Conversation compaction — implemented

`go test -count=1 ./...` passes (no network, no real router). Tree left uncommitted on `conversation-compaction-e421c72c`.

### New package `internal/compact`

**Strategy interface** (`compact.go`) — one swappable interface, `Handoff(ctx, conversation, modelID, history) (Handoff, error)` plus `Method()`. `NewStrategy(method, caller)` is the only place the name becomes behaviour, and the only thing that can refuse it: an unrecognised value wraps `ErrUnknownMethod` and names `compaction.method`, the value supplied and both accepted values. `Methods()` exposes the accepted list so config and startup refuse from the same source.

- **`tool`** — one request, the projected history, exactly one declared function `compact` taking `{summary: string}` (required), `tool_choice` pinned to `{"type":"function","function":{"name":"compact"}}`. Handoff is `arguments.summary`; a reply with no `compact` call, no/empty summary, malformed or absent `arguments` is refused with `ErrNoHandoff` rather than a guess.
- **`text`** — same history, `tools` and `tool_choice` keys absent entirely (not empty), handoff is the assistant `content`.
- Neither offers `ask_user`; an invented `ask_user` call in a `tool` reply is ignored in favour of the `compact` call. Both request the handoff in the fixed shape (`doing:`, `done:`, `in the middle of:`, `open questions:`, under 500 tokens, facts over retelling) and record prompt/completion tokens from the call's `usage`. The instruction is appended to a copy of the projection, never to the caller's slice.

**Cut-over** (`compactor.go`) — outside the strategy. Read meta and log, project, ask for a handoff, then: create the child (owner and model inherited, title + ` (continued)`), append the handoff as its first entry, set child `continues` = old id, and last, old `continued_by` = child id. Child records `compaction = {method, from_prompt_tokens, handoff_tokens}` — old conversation's own `last_prompt_tokens`, handoff length from the compaction call's `usage.completion_tokens`.

- Refused before any model call, creating nothing: a live offer (`LiveOfferError` names conversation and `offer_id` and why) and a conversation that already has a child (`AlreadyCompactedError` names the existing child). A failed compaction call creates nothing and passes the router error through.
- The old conversation gains one meta field and nothing else — its log, seq counter and every other field are unchanged, so it still projects exactly as before.
- `Threshold(window)` = 0.8 of the working window; `Due` returns false with no window and warns once per model when the window is the model's own `n_ctx` because `model.max_context_tokens` is unset or no narrower. A handoff over 500 tokens is stored verbatim, reported as `Result.OverCap`, logged once naming the conversation.

### Wiring

- `compaction.method` added to config, default `tool` (`DefaultCompactionMethod`); unknown YAML keys already error, empty value leaves the default standing. `internal/config` does not import `internal/compact` in production code (import-cycle risk via `internal/model`); a config test cross-checks the default and every value against `compact.Methods()`/`NewStrategy`.
- `main.serve` resolves the strategy after building the model client and before the data dir or listener, so a bad `compaction.method` refuses startup naming the key and both values; the startup log line now reports the method. `newMux` builds one store for the server and the compactor. `Server.Compact == nil` keeps the pre-compaction behaviour (over-window warning, no second call).
- `internal/model` gained a caller-declared request path (`ChatRequest`, `Client.Chat`, exported `Schema`, `ForceTool`) so a compaction call can declare only `compact` or nothing at all; `Complete` keeps offering `ask_user` with `tool_choice: auto`. `Reply.CompletionTokens` carries the handoff's length.

### Triggers (`internal/server`)

- After a reply is appended: `last_prompt_tokens` past 0.8 × working window for the model the next call will use ⇒ compact, and the response reports `compacted_into`. A failed compaction is a log line, not a failed turn.
- On a 4xx context-overflow: compact once, retry once against the child (handoff + the posted message, child's `prompt_cache_key`), storing the turn there — nothing was appended to the old conversation yet. A retry that retried would loop, so if the cut-over or the retry fails the caller keeps the original overflow refusal, mark and detail included, and no second compaction is attempted on a conversation that already has a child.
- Response body now carries `conversation` (where the entry was actually stored) and `compacted_into`. Both are reports: no repoint endpoint exists, so a source keeps posting to the id it holds, that log keeps growing, and when it overflows the refusal names the child that exists. README states this as the limitation the separate repoint ticket resolves.
- `GET /v1/conversations/{id}` returns `meta.continues` on a child and `meta.continued_by` on the parent.

### Tests — 33 new test functions, all against the shared fake

`internal/fakeupstream` (shared loopback fake, records raw `tools`/`tool_choice` JSON) is used by the new tests and by the rewired server helpers; no test contacts a real router and `routercheck` still builds (`go vet -tags routercheck ./...`).

- `internal/compact/compact_test.go` (12): exact wire shape for both methods, one call each, same history both ways, `ask_user` absent, forced object `tool_choice`, schema is one required string, instruction shape and cap, first `compact` call wins, refusals with no summary/text, router error unchanged, the conversation's own model, unknown method naming key and values, caller's history untouched.
- `internal/compact/cutover_test.go` (11): lineage and record, nothing appended to the parent (log and projection compared as bytes), live-offer refusal creating nothing, no second child, child of a child, byte-identical re-projection and independence from the parent, over-cap stored whole and warned once, failed call creating nothing, threshold at exactly 4/5, fallback warning once per model, method recorded = method used.
- `internal/server/compaction_test.go` (7): turn past threshold compacts and says where it went (two calls, second offers only `compact`), turn inside the window compacts nothing, no-compactor server only warns, overflow compact-once/retry-once, refused retry keeps the overflow, already-child conversation keeps the overflow, GET reports `continues` and the child projects identically twice.
- Plus `store` (lineage text refusals + `Create` copies the record so a later caller mutation cannot rewrite it), `config` (key, default, accepted values), and `main` (startup refusal naming key and values, both real methods start).

### Notes

- `go test -race` cannot run here: `-race requires cgo` and no `gcc` in the image. Normal suite, `go vet ./...` and `gofmt -l` are clean.
- `transcript.Fit` was not added: compaction shortens a conversation by writing a new log rather than by cutting a projection, so `Project` keeps no notion of a window. README updated to say that instead of pointing at this ticket as future work.

---

# review - fc1f80d68327

## Review of conversation-compaction-e421c72c

**Verdict, in one line:** I would take almost all of this as it stands — the implementation and its tests meet the acceptance criteria and are built and verified clean — but the ticket carries one deliverable that is genuinely missing: the required record of which `tool_choice` forms `http://fwd1:8192/v1` actually honours appears nowhere in the tree or in the coder's submission. That is the thing in the way; it is a writing task, not a code task, and I supplied the fact it should record (below).

### What I ran

- `go build ./...`, `go vet ./...`, `go vet -tags routercheck ./...`, `gofmt -l .` — all clean, all rc 0.
- `go test -count=1 ./...` — all packages pass (orc.man 7.9s, compact 0.4s, server 3.3s — no network latency anywhere). `netstat -ltn` shows nothing on port 8000 (the default router address), and no test or non-test file references `fwd1`; `routercheck` is tag-excluded from the plain suite. The "no route to any model" criterion holds.
- `go test -race` genuinely cannot run here — `-race requires cgo` and there is no gcc in the image. The coder's note about this is accurate.
- **Live router probe (disclosure):** the ticket's third acceptance bullet names `http://fwd1:8192/v1` and asks for a finding, and the router is reachable from this container, so I probed it directly with curl (key via the documented `llama.cpp`-object mechanism from the harness auth file, never printed). Two completions sent, `prompt_cache_key` `review-probe-1/2`; nothing in the tree was touched. The finding: **the named object form `tool_choice: {"type":"function","function":{"name":"compact"}}` IS honoured** — `finish_reason: "tool_calls"`, a `compact` call whose `arguments` were exactly `{"summary": …}` with the four labelled lines. The no-tools form also answers correctly in prose. One wrinkle the probe exposed: this router's `usage.completion_tokens` **includes reasoning tokens** (`completion_tokens: 285` of which `reasoning_tokens: 165`, for a ~120-token summary), and with a small `max_tokens` the reply came back `finish_reason: "length"` with empty content and no call — the handoff call's cap accounting and over-cap warning therefore count tokens that are not in the stored handoff on this deployment.
- Tree left byte-for-byte as I was handed it: `git status --porcelain` before and after my run is identical (12 modified files, the same four untracked paths); no formatter, autofix or dependency command was run.

### Acceptance criteria, one at a time

1. **One interface, `compaction.method` names it, default `tool`, unrecognised value fails at start naming key and values** — met. `Strategy` in `internal/compact/compact.go` is one method plus `Method()`; `NewStrategy` refuses unknowns wrapping `ErrUnknownMethod` and names the key, the value and both accepted values; `main.serve` resolves it after `modelClient` and before the data dir or listener (asserted: the refused start makes no data dir, `TestServeRefusesAnUnrecognisedCompactionMethod`). Default `tool` in `internal/config`; the config test cross-checks the default and every value against `compact.Methods()`, which is the right answer to the import-cycle constraint the coder noted.
2. **`tool` method: one request, projected history, exactly one function `compact` with `{summary: string}`, forced `tool_choice`; handoff from `arguments.summary`; test asserts exactly one tool and the naming `tool_choice`** — met. `TestToolStrategySendsOneForcedCallToCompact` asserts on the raw recorded wire JSON: one tool, the forced object, `ask_user` absent from the raw tools bytes, one completion call, cache key, handoff equals the summary.
3. **`text` method: same history, no `tools`, content is the handoff; both methods tested; ticket records what `fwd1:8192` honours** — **partially met.** The method, its tests, and the "neither key present, not empty ones" wire assertion (`tools`/`tool_choice` absent via `omitempty`) are all there, and `TestBothMethodsSendTheSameProjectedHistory` compares the two requests' messages directly. But the record of what the live router honours is absent from the README, from `check.sh`, and from the coder's ticket submission. See "What to fix" item 1.
4. **No other tool offered; an `ask_user` answer must not open an offer** — met. The request offers only `compact`; `TestTheFirstCompactCallIsTakenAndAnyOtherIgnored` feeds a reply with an invented `ask_user` call and asserts the compact call wins and the request still offered one tool.
5. **Appends nothing to the source conversation; test asserts same entries and same meta seq; trigger endpoint doesn't answer with the handoff** — met. `TestACutOverAppendsNothingToTheConversationItReads` compares the log and the projection as JSON bytes and field-checks every meta field, allowing exactly `continued_by` to change. The POST response (`messageReply`) carries `conversation`, `compacted_into`, `last_prompt_tokens` — no handoff text anywhere.
6. **First entry is the handoff once; `continues` on child, `continued_by` on parent; both directions tested; no second child** — met. `TestACutOverOpensAChildWithTheHandoffAndTheLineage` (one entry, seq 0, assistant/app, both pointers), `TestACompactedConversationGetsNoSecondChild` (second request refused before any model call, refusal names the existing child), plus `TestAChildCanItselfBeCarriedOn`.
7. **Byte-identical re-projection of the child** — met at both levels: `TestTheChildProjectsTheSameBytesEveryTime` (including after the parent keeps growing) and `TestGETReportsTheConversationAChildContinues` compares the API-level projection twice.
8. **Live-offer refusal names the `offer_id` and why, creates nothing; trigger fires after the reply** — met. `TestALiveOfferRefusesCompactionAndCreatesNothing` checks the store holds only the parent, zero completions, the offer untouched, and the message contains conversation id + offer id + reason. The code order in `postMessage` is append-user → append-reply → `UpdateMeta` → compaction, exactly the clean seam the ticket argues for; a turn that ended in an offer sets `LiveOffer` first, so the window trigger refuses rather than opening an offer across the boundary.
9. **Child meta records `compaction.method`, old `last_prompt_tokens`, handoff tokens; all three asserted** — met. `TestACutOverOpensAChildWithTheHandoffAndTheLineage` asserts all three values (6120/184/tool), `TestTheMethodWrittenIsTheMethodRecorded` for both methods, and the overflow test pins `from_prompt_tokens` to the old conversation's own last reported number rather than anything invented from the retry.
10. **Fixed shape, 500-token ask, over-cap stored whole and logged once naming the conversation** — met. `handoffInstruction` carries the four labels and the cap; `TestAHandoffOverTheCapIsStoredWholeAndSaidOnce` asserts verbatim storage, one warning, conversation and both numbers named.
11. **`GET` reports `continues`** — met: `handleGet` serializes the meta (which now carries `continues`/`continued_by`/`compaction`) and the test decodes both ends of the lineage from GET bodies.
12. **No test reaches the router or network; `go test ./...` passes with no route** — met, verified as described above.

### Correctness beyond the checklist

- **The cut-over ordering is right**: nothing is created until the handoff is in hand; the child is created with `continues` and the record in its first meta write; the parent's `continued_by` is written last, with a re-check inside `UpdateMeta` that refuses to overwrite a different child. A failed strategy call leaves the store holding one conversation (tested for both methods).
- **The overflow path** is the piece most likely to be subtly wrong and is not: nothing is appended before the refusal is noticed, the retry goes to the child with the child's own cache key, the turn (user + reply) lands in the child, the old conversation keeps the earlier turn's `last_prompt_tokens` untouched, and a failed retry hands the caller back the router's original overflow refusal with mark and detail (all tested; the refused-retry case correctly leaves the child holding its handoff and nothing else, which is the documented "recoverable, said out loud" state).
- **The `model` refactor is honest**: `Complete` and `Chat` share one `complete` body, so the cache key, session note, redaction and error shape can't drift; `Tools`/`ToolChoice` became `omitempty`/`any`, and the ordinary turn's wire body is unchanged (existing tests including `TestTheToolsDeclarationOffersOnlyAskUser`, updated to `ToolChoiceString()`, still pin it).
- **Two observations, neither a criterion violation, both worth the next agent's attention, in order:**
  1. **Concurrent cut-overs can orphan a child.** `Compact` reads `meta.ContinuedBy` and only writes it after the model call returns; two overlapping turns past threshold on one conversation both pass the check, both write handoffs, and the loser's `UpdateMeta` re-check errors out — leaving a child that holds a handoff but that no parent names (the code comment concedes this). The ticket's "no second child" is a sequential property and is tested as one, so this is not a failed criterion, but the cheap fix is a per-conversation mutex in `Compactor.Compact` keyed by conversation id, since the orphan breaks the one-child invariant a future repoint ticket will want to rely on.
  2. **`from_prompt_tokens` has `omitempty`.** A first-turn overflow compaction records `0`, and the wire JSON then carries no `from_prompt_tokens` key at all. The tests assert the fields on the decoded struct with nonzero fixtures, so they pass; only the stored JSON differs. Minor, but a consumer told "all three are there" should get all three.
- **Scope discipline is good.** Everything touched is in service of the ticket: `store` (lineage fields + text-validation of them), `model` (caller-declared tools + `CompletionTokens`), `config`, `main`, the README, and the extraction of the server's old inline fake into `internal/fakeupstream` — which the ticket's "shared fake upstream" wording calls for, and the old server helpers now alias into it rather than duplicating it. Nothing unrelated was edited.

### Style

It reads like the rest of the repository — long doc comments that argue rather than describe, sentence-named tests, errors that carry their own types with sentinels for `errors.Is`, refusals that name the key/value they refuse. The `fakeupstream` extraction preserved the old comments' intent instead of thinning them. The one doc claim the probe *confirms* rather than contradicts is "the `tool` method's forced object form" being the default worth shipping — on `fwd1` it works.

### What the next agent must do, in order

1. **Write the record the third bullet demands.** `http://fwd1:8192/v1`, model `Qwen3.8-Flash-Next`, 2026-12-24: the named object `tool_choice` **is honoured** (a `compact` call returned with `arguments.summary` exactly as declared, `finish_reason: "tool_calls"`); the no-tools form answers in the requested four-line shape. So `tool` stays the default with evidence. Put it where the project keeps such claims — the README's Status section and/or a tagged `check.sh` probe (`ORCMAN_CHECK_OVERFLOW` is the precedent for an opt-in live check) — so it is renewable, not anecdote.
2. **Record the reasoning-token caveat with it:** on this router `usage.completion_tokens` includes reasoning tokens (measured: 285 total for a ~120-token summary), so `compaction.handoff_tokens` overstates the stored text and the over-cap warning can fire on a handoff that is not actually over cap. The ticket said to take the number from `usage`, and the code does exactly that — the finding belongs in the record, not in a silent deviation; if anything, `completion_tokens_details.reasoning_tokens` (which this router reports) is the honest correction to reach for later.
3. **Then** the concurrency fix (per-conversation lock in `Compactor.Compact`) and dropping `omitempty` from `Compaction.FromPromptTokens`, both small.

Neither `go test -race` nor a formatter could run here; nothing needed one — `gofmt -l` is empty and the suite is green with `-count=1`. The tree in `/work` is byte-for-byte what the run left, uncommitted on the branch, as reported.

---

# coder - b40ad5ad5ca1

## What this run closed

The implementation was already in the tree from the previous run; this run closed the three findings left by the review and left the tree uncommitted.

**1. Concurrency — two overlapping cut-overs of one conversation could orphan a child.** Fixed in `internal/compact/compactor.go`:

- `Compactor` gained `mu sync.Mutex` + `cutting map[string]bool`, and `lockConversation(id) func()` which returns a no-op for an id already held and otherwise holds a per-conversation channel until the cut-over finishes.
- `Compact` takes that lock *before* the pre-flight read of `continued_by`, so the second arrival sees the first one's child and is refused by the existing `ErrAlreadyCompacted` rule instead of paying a second model call and writing a child no parent names.
- Comment records the scope: one conversation is cut over one at a time, **different conversations are cut over in parallel** — the lock is per conversation, not global. The server shares one `*compact.Compactor` for the process (`main.go:455`), so the lock is shared across requests, as it must be.

Test `TestTwoCutOversOfOneConversationLeaveOneChild` (`internal/compact/cutover_test.go`): the fake holds the first handoff open, so the second cut-over arrives while the first is inside its model call — the only moment the two can disagree about whether a child exists. Asserts: one model call, one child in the store, the parent names that child, the child names the parent, the child holds exactly the handoff, the loser is refused with an `AlreadyCompactedError` naming the child that won, nothing warned, and the lock was not left held (the child is compactable on its own account). The test's own `Warn` sink is mutex-guarded because two cut-overs log to one compactor. Ran `-count=5` green.

**2. `omitempty` dropped from the compaction numbers** (`internal/store/meta.go`): `Compaction.FromPromptTokens` and `HandoffTokens` are now always written, zeros included (`method` never had it). Test `TestTheCompactionRecordIsStoredWholeEvenAtZero` writes a child whose parent has `last_prompt_tokens = 0` and whose compaction call answered without `usage`, then reads the meta file as raw JSON and requires all three keys present, with the reasoning recorded: a key left out would read as a record that was never made rather than as a measurement that came out at nothing.

**3. Which `tool_choice` forms the router actually honours — measured, and now renewable.**

`check.sh` previously checked only `./internal/model`. It now runs `go test -tags routercheck -count=1 -v ./internal/model/ ./internal/compact/`, and `internal/compact/router_check_test.go` (257 lines, behind the `routercheck` tag, so `go test ./...` never compiles it and nothing offline reaches out) asks the live router the two shapes this application can send: the forced named object pinning `compact` (`{"type":"function","function":{"name":"compact"}}`, the `tool` default) and the same history with neither `tools` nor `tool_choice` present (the `text` method), plus a side-by-side comparison. The request goes through `NewStrategy` — the production path, not a copy written for the check.

**The finding, from `http://fwd1:8192/v1` with `Qwen3.8-Flash-Next`, 2026-12-24 (this is where the address is recorded; see the note below):**

- The **named object form is honoured**: `finish_reason: tool_calls`, `function.name == "compact"`, `arguments.summary` carrying exactly the four labelled lines. So `compaction.method: tool` — the default — is right on this router.
- The **no-tools form** answered in prose, also in the four labelled lines. Both shapes produce a usable handoff; only the container differs.
- The `tool` request measured **673 prompt tokens for a history the `text` request measured at 338** — the tools declaration is charged to the prompt (~335 tokens), so switching methods saves part of a compaction call's prompt and nothing else.
- **`usage.completion_tokens` counts more than the stored text**: 334 reported for a summary of ~176 tokens, 977 for one of ~101. That model reasons before it answers and this router counts the reasoning. Consequence recorded rather than worked around: `meta.compaction.handoff_tokens` is an upper bound on the stored handoff, not its length, and **the 500-token over-cap line can fire about a handoff that is nowhere near 500 tokens of text**. The value stored is still the router's own count of what it charged; the correction, if it ever matters, is `usage.completion_tokens_details.reasoning_tokens`, which this router reports and this application does not read.
- Scope of the claim, stated so nobody over-reads it: the application only ever sends those two shapes, so those are the two probed. `required`, `"none"` and the legacy name-string form were deliberately not probed — nothing in this application sends them, and a finding about a form no code path uses would be knowledge with no use.

The README's Compaction section now carries this as two bullets ("Why `tool` is the default, and what that was measured on" plus the two `usage` observations), naming the **model and the date** but not the router address — the repo's own rule is that the address of the router that answered is not written into the tree (`check.sh` takes it from `ORCMAN_CHECK_BASE_URL`, and the existing model check says the same thing). The ticket record above is where the address belongs, so it is stated here; `./check.sh` is how the claim gets renewed after a router, model or handoff-request change. `check.sh`'s header was rewritten to say what the compaction half checks, that it fails and names `compaction.method: text` on a router that ignores the named form, and that it logs the reasoning-token gap. Two more README edits: the one-child refusal now states that a conversation is cut over one at a time (and why that matters for two turns crossing the threshold together), and the `meta.compaction` description states that all three numbers are always stored.

## Verification

- `go build ./...`, `go vet ./...`, `go vet -tags routercheck ./...` — clean.
- `gofmt -l .` — empty.
- `go test -count=1 ./...` green across all packages; `go test -count=2 ./...` and `go test -count=5 ./internal/compact/` green (the new concurrency test is the timing-sensitive one).
- Live check run twice, both green: `-run 'Compact'` (forced form, 6.9s) and `-run 'TestTheRouterWritesAHandoffWithNoToolsOffered|TestBothMethodsAskTheSameHistoryOfThisRouter'` (46.5s, 5 completions). Output quoted in the finding above.

## Not done, and why

- **`-race` was not run.** No cgo toolchain here (`gcc`, `cc`, `clang` all absent) and installing one is not possible as uid 1000 (`apk add` denied; `apk fetch` works, so I fetched and then removed a 60 MB `gcc-15.2.0-r9.apk` it had dropped into `/work` — `git status` is clean of it). The new test avoids the unsynchronised pattern for its own shared state, but note for whoever next runs the Docker builder's `go test -race ./...`: the shared fake's knob fields (`Reply`, `CannedReply`, `CompletionTokens`, …) are plain fields written by the test goroutine after `Start` and read from the handler goroutine, with no synchronisation edge across the socket. That pattern predates this ticket (it is in the committed `internal/server/helpers_test.go`) and was only moved to `internal/fakeupstream`; making it race-clean means guarding the knobs in the fake and touching call sites in three packages, which is outside this ticket's scope.
- The `text` method's `Handoff.Tokens` still comes from `usage.completion_tokens` unchanged, per the reasoning above; I documented the consequence instead of silently switching to a local estimate, which would have made the number mean something the router never said.
- Nothing committed, as the ticket asked.

---

# review - f6be1211994a

## Review of conversation-compaction-e421c72c (run 3, reviewing coder run b40ad5ad5ca1)

**Verdict, in one line:** I would take this as it stands — all twelve acceptance criteria are met, the three findings left by the previous review are each closed with a test behind them, the build/lint/test suite is green, and I independently renewed the central live-router claim through the very check that now keeps it honest.

### What I ran

- `go build ./...`, `go vet ./...`, `go vet -tags routercheck ./...`, `gofmt -l .` — all clean, nothing to report.
- `go test -count=1 ./...` — every package passes (orc.man 13.8s, compact 0.4s, server 3.6s; loopback fakes only). The timing-sensitive `TestTwoCutOversOfOneConversationLeaveOneChild` passes at `-count=5`; compact and server suites pass at `-count=2`.
- `go test -race` genuinely cannot run here — no `gcc`, `cc` or `clang` in the image. The coder's disclosure of this is accurate.
- **Live probe (disclosure):** to renew rather than trust, I ran `ORCMAN_CHECK_BASE_URL=http://fwd1:8192/v1 ORCMAN_CHECK_AUTH_FILE=<harness auth file> ./check.sh -run TestTheRouterHonoursTheForcedCompactChoice` — one completion, `prompt_cache_key routercheck-compact-tool-091203`, key never printed. **PASS in 6.9s:** the forced named-object `tool_choice` is honoured, the `compact` call came back with `arguments.summary` carrying exactly the four labelled lines. The run also re-exposed the reasoning-token gap (343 reported completion tokens for a ~190-token handoff) — exactly the caveat the README and code comments state. The record in the tree is true today.
- Tree left byte-for-byte as I was handed it: `git status --porcelain` identical at start and end (13 modified files, 4 untracked paths), and `find` shows no file under `/work` modified after the coder's run ended. No formatter, autofix or dependency command was run; build/test artifacts live in the module/build cache outside the tree.

### Acceptance criteria, one at a time

1. **One interface, `compaction.method` names it, default `tool`, unknown value refused at start naming key and values** — met. `Strategy` (`internal/compact/compact.go`) is one method plus `Method()`; `NewStrategy` refuses with an error naming `compaction.method`, the value and both accepted values; `main.serve` resolves it before the router check, data dir and listener, and `TestServeRefusesAnUnrecognisedCompactionMethod` asserts the refused start makes no data dir while both real methods start. Default `tool` in config, cross-checked against `compact.Methods()` from the config test — the right resolution of the import-cycle constraint, and `go vet -tags routercheck` confirms no cycle even with the tagged file importing config.
2. **`tool` method wire shape; test asserts exactly one tool and the naming `tool_choice`** — met. `TestToolStrategySendsOneForcedCallToCompact` asserts on the raw recorded JSON: one tool named `compact`, the forced object, `tool_choice` not a string, `ask_user` absent from the raw tools bytes, one completion call, cache key, handoff equals `arguments.summary`.
3. **`text` method; both tested; the ticket records what `fwd1:8192` honours** — met, and this closes the previous review's blocking finding. The method sends neither `tools` nor `tool_choice` (asserted as key-absence, not empty, on the wire), and `TestBothMethodsSendTheSameProjectedHistory` compares the two requests' messages. The record now exists in three renewable places: the README's "Why `tool` is the default, and what that was measured on" bullet (model and date named; the address deliberately kept out of the tree per the repo's own rule), `internal/compact/router_check_test.go` behind the `routercheck` tag wired into `check.sh`, and the address itself stated in the coder's ticket submission. I renewed the claim live rather than trusting it — see above — and the check goes through `NewStrategy`, the production path, not a copy.
4. **No other tool offered; an `ask_user` answer must not open an offer** — met. Only `compact` is declared; `TestTheFirstCompactCallIsTakenAndAnyOtherIgnored` feeds an invented `ask_user` call, takes the `compact` call, and re-asserts the request still offered one tool.
5. **Appends nothing to the source conversation; same entries and same meta seq; trigger endpoint does not answer with the handoff** — met. `TestACutOverAppendsNothingToTheConversationItReads` compares log and projection as JSON bytes and field-checks every meta field (including `next_seq`) allowing exactly `continued_by` to change. `messageReply` carries `conversation`, `compacted_into`, `last_prompt_tokens` — no handoff text.
6. **Handoff as first entry once; `continues`/`continued_by` both directions; no second child** — met: lineage test asserts one entry at seq 0 with both pointers; `TestACompactedConversationGetsNoSecondChild` refuses before any model call and names the existing child; `TestAChildCanItselfBeCarriedOn` shows the chain is walked, not stored twice.
7. **Byte-identical re-projection of the child** — met at both the package level (`TestTheChildProjectsTheSameBytesEveryTime`, including after the parent keeps growing) and the API level (`TestGETReportsTheConversationAChildContinues` pins the projection to exactly the handoff, twice).
8. **Live-offer refusal names `offer_id` and why, creates nothing; trigger after the reply** — met: the refusal test checks store contents, zero completions, untouched offer, and the message text; `postMessage` orders append-user → append-reply → `UpdateMeta` → compaction, and a turn ending in an offer sets `LiveOffer` first so the window trigger refuses rather than cutting across the seam.
9. **Child records `compaction.method`, old `last_prompt_tokens`, handoff tokens; all three asserted** — met, and strengthened since the last review: `omitempty` is gone from both numbers and `TestTheRecordCarriesAllThreeNumbersEvenWhenOneIsZero` reads `meta.json` as raw JSON and requires all three keys at zero, which is exactly what the earlier review asked for ("a consumer told 'all three are there' should get all three").
10. **Fixed shape, 500-token ask, over-cap stored whole and logged once naming the conversation** — met: `handoffInstruction` carries the four labels and the cap (asserted), and the over-cap test asserts verbatim storage, exactly one warning, conversation id and both numbers named.
11. **`GET` reports `continues`** — met; both ends of the lineage decoded from GET bodies.
12. **No test reaches the router or network** — met: the whole suite runs on the loopback fake in ~14 s, the live file is tag-gated so `go test ./...` never compiles it, and `check.sh` is the only opt-in live path.

### Correctness beyond the checklist

- **The concurrency fix (previous review item 1) is real and reviewed, not just asserted.** `lockConversation` is a refcounted per-conversation mutex taken before the `continued_by` read and held to the end; `c.mu` is never held across `l.mu`, and entries are deleted under the map lock when the wait count drops, so there is no deadlock or use-after-free path I could find. The test holds the first handoff open inside the model call — the only window in which the two could disagree — and asserts one paid handoff, one child, the loser refused naming the winner, and the lock not left held. Same-process only, which is the deployment here.
- **The cut-over ordering** remains right: nothing created until the handoff is in hand, the parent's `continued_by` written last with a re-check inside `UpdateMeta`, a failed call leaving one conversation (tested for both methods).
- **The overflow path** holds: refused call reports nothing appended, retry goes to the child with the child's cache key and the child's own projection (pinned by `TestAnOverflowIsCompactedOnceAndTheMessageAskedAgainOnce`, including `from_prompt_tokens` taken from the old conversation's own reported number), a failed retry hands back the router's original overflow with mark and detail, and an already-childed conversation keeps the overflow with one call only.
- **The `model` refactor is honest**: `Complete` and `Chat` share one body, so cache key, session note, redaction and error shape cannot drift; `Tools`/`ToolChoice` became `omitempty`/`any` but an ordinary turn always sends both, and the existing wire tests still pin the turn's body.
- **Scope discipline holds**: everything touched (store lineage fields, model caller-declared tools + `CompletionTokens`, config, main, README, `check.sh`, the `fakeupstream` extraction the ticket's "shared fake upstream" wording calls for) is in service of the ticket; the old server fake was aliased into the new package rather than duplicated, and existing assertions ride along unchanged.

### Style

Reads like the repository: doc comments that argue rather than describe, sentence-named tests, refusals that name the key and value they refuse, typed errors with `errors.Is` sentinels, and the new `omitempty` decisions each carry a paragraph saying why. The routercheck file follows the existing `internal/model` check's environment conventions exactly; the README's Compaction section matches the surrounding bullet voice. Nothing stylistically out of place.

### Observations for the next agent (none blocking, in priority order)

1. **A live offer can appear during a compaction of the same conversation.** The new lock covers cut-over against cut-over, but a window-triggered compaction reads `LiveOffer` before its model call; a concurrent second turn on that conversation can set `LiveOffer` while the handoff call is in flight, and the cut-over's final `UpdateMeta` then closes a conversation that has a question on screen — the split the ticket's seam argues against. The cheap mirror of the existing `ContinuedBy` re-check: re-check `LiveOffer` inside the final `UpdateMeta` closure and refuse the pointer write, saying so, rather than closing a conversation mid-answer. This is a concurrent-edge case; the ticket's criterion is sequential and is tested as one.
2. **`fakeupstream`'s knobs are plain fields** set after `Start` and read from the handler goroutine — not race-clean under `-race`. Correctly disclosed and pre-existing (moved, not introduced), but whoever next runs the Docker builder's `go test -race ./...` will hit it in three packages at once; guarding the knobs is its own small ticket.
3. `TestAConversationThatAlreadyHasAChildKeepsTheOverflow` arranges the compaction by calling `ts.srv.compactConversation` directly — white-box for setup only, with the assertions through the API; acceptable, worth knowing if that helper's signature moves.

### Bottom line

Take it as it stands. The implementation, its 32+ new tests, the closed findings (concurrency lock, always-written compaction numbers, and the measured-and-renewable `tool_choice` record), and the repo conventions around them all hold up under inspection and execution. The only things left are the three forward-looking notes above, none of which is a criterion violation.

---

# commit - b2f8f5c61d4b

## Committed, then rebased onto main — one commit, tree clean, checks green on both sides

### 1. What was committed

`git status --porcelain` showed 13 modified files and 8 untracked paths, all of them this ticket's work (the `internal/compact` package, the `internal/fakeupstream` extraction, `internal/server/compaction{.go,_test.go}`, and the store/model/config/main/README/check.sh wiring). No build output, scratch file or editor leftover was in the tree — the gcc apk the previous run said it fetched and removed is gone — so everything listed was staged, nothing was left behind.

One commit on `conversation-compaction-e421c72c`, message "Compact a full conversation into a new one that opens with a handoff", 24 files, ~4.6k insertions.

### 2. Checks on the commit as it stood, before anything moved

The project's own gate (`config.yaml` `checks.run`: build, vet, gofmt-list-empty, `go test ./...`; `scripts/check` adds `go vet -tags routercheck` and `-race`):

| check | result before the rebase |
|---|---|
| `go build ./...` | clean |
| `go vet ./...` | clean |
| `go vet -tags routercheck ./...` | clean |
| `gofmt -l .` | empty |
| `go test -count=1 ./...` | all packages pass (orc.man, authz, compact, config, model, server, store, transcript) |
| `go test -race` | **cannot run here**: `-race requires cgo`, no gcc/cc/clang in this image. This matches the merge gate, which runs plain `go test ./...`; `-race` runs in the server image's builder. |

So: **passed before.**

### 3. The rebase

`main` had moved from `d7789c0` (the branch's base) to `60b3b04`, gaining the source event protocol, the embedded chat page and streamed assistant replies. `git rebase main` conflicted in five files; `README.md` auto-merged. All five resolved keeping both sides, and the resolution is inside the commit being rebased (the message records it too):

- **`main.go`** — main turned `newMux` into something returning `http.Handler` wrapped in `server.RejectDotSegments` and set `srv.Web = webFS`; this task added a `strategy compact.Strategy` parameter and built one `store.Store` shared by the endpoints and the cut-over. Kept both: the strategy parameter and shared store, main's `srv.Web = webFS`, main's return type and wrap. Both doc paragraphs survive.
- **`main_test.go`** — `newMuxWithModel` now returns `http.Handler` (main) and still resolves the strategy and passes it (ours).
- **`internal/model/model.go`** — one conflict inside `chatRequest`: this task made `Tools`/`ToolChoice` `omitempty` and `any`, main added `StreamOptions` plus the stream chunk types in the same block. Kept this task's field forms and main's `StreamOptions` and stream types. main's `Stream` still sends `ToolChoice: "auto"`, which marshals byte-identically through `any`.
- **`internal/server/server.go`** (`postMessage`) — kept main's `if body.Stream { s.streamTurn(...) }` branch ahead of the turn, and this task's `conversation` / `compactedInto` after it. This task's inline meta-write was replaced by main's shared `noteTurn`, **called with `conversation` rather than `id`** so a turn the overflow retry answered in the child records its count on the child and not on the parent. The post-reply compaction trigger switch survived; its `s.Compact == nil` case no longer warns, because `noteTurn` does (see next point).
- **`internal/server/stream.go`** (main's new file — touched only because of where the two met) — main's `noteTurn` warned unconditionally over the working window with "…nothing here does". With compaction wired that line would print beside the turn that is being carried on, contradicting it, so the warning is now `s.Compact == nil`-guarded and reads "this server has no compaction wired". The streamed terminal line also now sets `Conversation: id`, since `messageReply` gained that field on this branch and an empty one would be a lie by omission. No test asserted the old wording; nothing else in main's stream behaviour was altered.
- **`internal/server/helpers_test.go` + `internal/fakeupstream`** — the real work. This task moved the fake upstream into `internal/fakeupstream` and left the server tests on aliases; main had extended the inline copy with streaming (`StreamScript`, `serveStream`, the SSE chunk builders, the gate that makes "this delta was observable before the next existed" an assertion). Those were ported into `internal/fakeupstream` — same semantics, `Gate`/`FailAfter`/`NoDone` and all — and the duplicated inline fake on main's side of the conflict was dropped, so there is still exactly one fake. The alias block gained `streamScript = fakeupstream.StreamScript`, plus a `jsonString` shim (main's `stream_test.go`/`static_test.go` use that name; this branch had moved it to `fakeupstream.JSONString`), and main's tests were renamed mechanically from the fake's old unexported methods to this branch's exported ones (`.lastRequest(` → `.LastRequest(`, `.texts()` → `.Texts()` in `events_test.go` and `stream_test.go`). Assertions untouched.

Nothing was dropped that was not replaced elsewhere; no conflict needed an unmakeable decision, so no `--ours`/`--theirs`, no abort.

### 4. Checks on the rebased tree

| check | before | after |
|---|---|---|
| `go build ./...` | clean | clean |
| `go vet ./...` | clean | clean |
| `go vet -tags routercheck ./...` | clean | clean |
| `gofmt -l .` | empty | empty |
| `go test -count=1 ./...` | pass | pass (all packages, now including main's `internal/sources`) |
| `go test -count=2 ./internal/compact ./internal/server` | — | pass (covers the timing-sensitive two-cut-overs test) |
| `go test -race` | unavailable (no cgo) | unavailable (no cgo) |

**Passed before, passed after.** The pairing is clean: nothing main brought in broke, and nothing this task wrote broke under the move.

### 5. Where it ended

    23d4642 Compact a full conversation into a new one that opens with a handoff
    60b3b04 Merge branch 'stream-assistant-replies-7e8bc4e8'   <- main
    0595e91 Stream assistant replies to the browser as newline-delimited JSON

`git merge-base --is-ancestor main HEAD` → yes: one commit on top of main's tip. `git status --porcelain` empty, no rebase in progress, no push, no force, no history from before this run rewritten. `main` did not move again while I worked.

### 6. What the next agent needs to know

- **The compaction triggers are wired on the waited POST path only.** Main's streamed path (`streamTurn`) has neither the window trigger nor the compact-once/retry-once on overflow: a streamed turn now reports `conversation` but never `compacted_into`, and a streamed call refused for want of context gets the plain refusal. I did not add it in a rebase because firing the cut-over inside `streamTurn` is a real decision — the handoff call either delays the terminal line by a full model round-trip, or lands after the body is closed and the client is never told — and it needs a test, which is a ticket, not a conflict resolution. The over-window line in `noteTurn` still fires on a streamed turn when no compactor is wired.
- The over-window warning now fires only when `s.Compact == nil`, because with a compactor the trigger's own "compacted into" line is the true statement. No test asserted the older wording.
- The shared fake is `internal/fakeupstream`, and it now carries streaming too; if a later ticket extends one package's fake, that is the single place.
- Still open and still not run anywhere here: `go test -race` (no cgo toolchain in this image), and the review's forward-looking note that a live offer can appear during an in-flight compaction of the same conversation — the per-conversation lock covers cut-over against cut-over only.
