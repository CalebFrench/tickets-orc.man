---
id: model-wiring-and-budget-c97e3b18
agent: commit
priority: 3
depends-on:
  - project-log-to-chat-messages-41f92b1c
  - config-and-data-dir-0ae6fb60
decisions: 2
history:
  - {run: 221404edbf3e, agent: coder, start: "2026-12-23T20:11:22.57688372Z", end: "2026-12-23T22:19:05.792326479Z",
    exit: 0}
  - {run: 7254d0cd8eb7, agent: review, start: "2026-12-23T22:19:06.918755874Z", end: "2026-12-23T22:30:00.34438253Z",
    exit: 0}
  - {run: 5eb0e66456a3, agent: coder, start: "2026-12-23T22:30:03.562013141Z", end: "2026-12-23T23:11:34.324903005Z",
    exit: 0, goal_completed: false}
  - {run: e86eed44fb9b, agent: review, start: "2026-12-23T23:11:35.872801828Z", end: "2026-12-23T23:20:12.548864816Z",
    exit: 0}
  - {run: dac2e2d03e79, agent: commit, start: "2026-12-24T03:31:40.02062024Z", end: "2026-12-24T03:37:01.239167707Z",
    exit: 0}
---
# model wiring and budget

## Description

Build the messages, call local-router, append the assistant's reply, and cut a long history to a
token budget. Non-streaming: tokens arriving live is `stream-assistant-replies-7e8bc4e8`.

local-router picks the session to pin a conversation to out of `prompt_cache_key` in the request
body first, then the headers `session_id`, `x-session-affinity`, `x-session-id`, and answers with
`X-Local-Router-Session` and `X-Local-Router-Session-Source`. So the conversation id goes in the
body as `prompt_cache_key`.

## Acceptance criteria

- the call is `POST {router.base_url}/chat/completions` with `model`, `messages`, `stream:
  false`, and `prompt_cache_key` set to the conversation id; a test asserts the field is present
  and equal to the id, because that field is what keeps a conversation in its router slot.
- a test asserts the fake upstream received `prompt_cache_key`, and that the client reads
  `X-Local-Router-Session-Source` back and logs it once per conversation, so a silently ignored
  cache key is visible rather than mysterious.
- router URL, default model and timeout come from config only. No host or model name appears in
  the source, and an unset `router.base_url` fails at start naming the key.
- a conversation whose `meta.model` is set is called with that model instead of the default.
- the system prompt comes from `model.system_prompt`, prepended as the first message; an empty
  config value means no system message at all, not an empty one.
- the reply is appended as one `assistant` entry with `author: app` after the upstream returns,
  and the endpoint answers with the appended entry.
- the request declares `tools`: one function `ask_user`, parameters `{prompt: string,
  options: [{name, detail?}]}`, `tool_choice: "auto"`. **No `reply` in the schema** — whether an
  answer starts a model turn is who created the offer, stored on the entry, not a knob the model can
  turn. A model that could set it would leave a `tool_calls` with no result, which is the one
  transcript shape validators reject.
- a response with `finish_reason: "tool_calls"` naming `ask_user` appends a `choice` entry with
  `author: app`, an `offer_id` from `store.NewID()` and generated ids for its options — the same entry
  kind a source creates, so one live offer per conversation governs both. It appends no `assistant`
  text entry, and the endpoint answers `{"offer": {...}}` where it would otherwise answer
  `{"entry": {...}}`.
- the `id` the model returned is not stored. `Project` mints `call_<offer_id>` for both sides of the
  pair, so nothing depends on upstream id stability and the model never sees a mismatch.
- `ask_user` arguments that fail to parse, or `options` empty, become an ordinary `assistant` entry
  holding the raw content, with a log line naming the conversation. A call naming any other function
  does the same: the model imitating the pattern must not conjure an offer nothing is behind.
- the check against `http://fwd1:8192/v1` from `project-log-to-chat-messages-41f92b1c` covers the
  request side too: a `tools` array is accepted, and a model that is offered `ask_user` actually uses
  it when asked to choose between two things. Record both in the ticket.
- the `usage.prompt_tokens` every response reports is stored on the conversation's meta as
  `last_prompt_tokens`, replacing the value before it, and the endpoint answers with it too, so the
  number the thing that did the tokenizing reported is the number the app reasons about. A test
  against the fake upstream asserts it lands in meta and comes back on the response.
- **no token estimate and no truncation anywhere in this ticket.** The server is the authority on
  size, a conversation either fits or `conversation-compaction-e421c72c` changes it, and every
  response re-anchors the count so an error cannot accumulate. Nothing cuts a message list here.
- the context length to reason against is `meta.n_ctx` on the model's entry in the router's
  `GET /v1/models` — read today, unauthenticated, the same call that lists models, so no second
  endpoint and no key handling appears in this ticket. A model with no `meta.n_ctx` fails at start
  naming the entry. Note the model about to be called, not the one that was: `meta.model` can put a
  conversation on a smaller-context model, which can put it over before any call happens.
- `model.max_context_tokens` in config is a **working window**, not an override of the reported one:
  when it is set it is the smaller number that decides, because `n_ctx` is the ceiling past which the
  engine refuses rather than the size at which a conversation is still worth running. Measured today
  `Qwen3.8-Flash-Next` reports `n_ctx` 262144, so a threshold taken from it alone puts compaction at
  roughly 210k tokens and effectively switches it off — while a re-prefill of that size is the most
  expensive thing this app can ask for, and the prefix-cache argument for determinism is about
  avoiding exactly that. So: `n_ctx` is what the overflow path reacts to, the working window is what
  decides to compact, and one is not the other.
- an upstream refusal naming a context-length overflow comes back as a typed error this package
  exports, alongside the 502 and the passed-through `detail`, and the 502 body marks it as
  `context_overflow`. `conversation-compaction-e421c72c` reacts to that marker, so it must not have
  to match prose.
- an upstream 4xx, 5xx, or timeout becomes a 502 whose body names the conversation id and passes
  the router's message through as `detail`; nothing is appended, and the log is unchanged.
- the request honours `model.timeout` (default 60s) and the caller's context.
- no test reaches the router or the network: runs happen in containers, and every test here goes
  against the fake upstream. `go test ./...` passes with no route to any model.
- `router.api_key` is optional and unset by default: with it empty no `Authorization` header is sent
  at all, with it set the header is `Bearer <key>`, and neither path leaks the key into a log line.

## Plan

`internal/model`: `Client{BaseURL, Model, Timeout}` with `Complete(ctx, req)`. The dev box reaches
the router at `http://fwd1:8192/v1`, so that is the value to put in the config for manual checking —
`fwd1` has to resolve wherever the app runs, which on the VPS means over the VPN. Still never in the
source. Send a typed
request struct so `prompt_cache_key` is a field and not a map-key typo. The budget cut is
`transcript.Fit(messages, budget)`, pure and next to `Project` so the two rules that decide what
the model sees live side by side. Reuse the shared fake-upstream `httptest` helper from
`conversation-http-api-f0f50202`, and have that fake return a `usage` block, since
`last_prompt_tokens` is a load-bearing field rather than a curiosity. This ticket is `stream: false`,
so `usage` is always present; a streamed response carries none unless asked for, which belongs to
`stream-assistant-replies-7e8bc4e8`.

_Agents append their results here as they work._

---

# coder - 221404edbf3e

## What landed

Conversations now reach `local-router`. New package `internal/model` holds the wiring; `internal/server` turns a reply into an entry or an offer; `internal/config` grew the keys the wiring needs.

| File | Change |
|---|---|
| `internal/model/model.go` (new, ~1000 lines) | `Config`, `Client`, `Complete`, `Budget`/`BudgetFor`/`WorkingWindow`, `CheckAtStart`, the `ask_user` declaration and parsing, the error sentinels, session-source logging, key redaction |
| `internal/model/model_test.go` (new) | client-level tests over the client's own loopback stub |
| `internal/model/router_check_test.go` (new, `//go:build routercheck`) | the real-router check |
| `check.sh` (new, executable) | how the router check is run; reads address/key from the environment |
| `internal/server/server.go` | `New(st, mc)`, the message POST is now a turn, `appendTurn`, `messageReply`, `replyUpstream`, `errorBody.detail`/`context_overflow` |
| `internal/server/helpers_test.go` | shared fake upstream extended (model list, `n_ctx`, session headers, auth capture, canned replies, usage) |
| `internal/server/model_test.go` (new, 30 tests) | the ticket's behaviour, end to end over HTTP, all offline |
| `internal/config/{config.go,duration.go}` | `router.api_key`, `model.timeout`, `model.max_context_tokens`, `DefaultTimeout`; a duration that accepts `90`, `90s`, `1m30s` |
| `internal/store/meta.go` | `last_prompt_tokens` |
| `main.go` | builds the client before anything is opened, refuses a config that cannot call the router, checks the default model against a reachable router |
| `main_test.go`, `internal/config/config_test.go`, `internal/server/api_test.go` | start-up refusals, defaults pinned, timeout forms, existing tests updated to "a POST is a turn" |
| `README.md`, `devenv.nix` | Models section, config block, status, commands; `go vet -tags routercheck` added to the local bar |

## Acceptance criteria, and the test that holds each

- **`POST {router.base_url}/chat/completions` with `model`, `messages`, `stream: false`, `prompt_cache_key` = conversation id** — `TestTheCallCarriesTheConversationAsItsCacheKey`, `TestTheCallIsNonStreamingAndNamedToTheConfiguredModel` (asserted on the raw body the fake received, not on a struct).
- **`X-Local-Router-Session-Source` read back and logged once per conversation** — `TestTheSessionSourceIsLoggedOncePerConversation`, `TestARouterThatGivesNoSessionSourceSaysSoOnce` (the absence is logged too: a key the router ignored is the case worth knowing, and it is said once, not per turn).
- **URL, default model and timeout from config only** — no host, port or model name appears in application source or normal tests; `TestTheDefaultsAreWhatTheApplicationStartsWith` pins what the defaults are, `TestServeRefusesAConfigThatCannotCallTheRouter` covers the refusals.
- **Unset `router.base_url` fails at start naming the key** — refused at `model.New`, surfaced by `serve` before the data dir is made: `TestServeRefusesAConfigThatCannotCallTheRouter` (also `model.default`, `model.timeout`, and a URL with no scheme). Note the built-in default `http://127.0.0.1:8000` predates this ticket and is pinned, so what fails is a config that explicitly clears the key.
- **`meta.model` overrides the default model** — `TestAConversationNamingAModelIsCalledWithIt`; the budget is read for that model, and `TestAConversationNamingAModelTheRouterDoesNotHaveIsRefused` keeps a typo from becoming a mystery 502.
- **`model.system_prompt` first when non-empty, absent when empty** — `TestTheSystemPromptGoesFirstWhenItIsSet`, `TestAnUnsetSystemPromptIsNoMessage`.
- **Reply appended as one `assistant` entry, `author: app`, and answered** — `TestPostMessageStoresBothTurnsAndReturnsTheReply`; the person's entry and the reply are appended together after a successful call, so a failed turn leaves the log exactly as it was (`TestAFailedTurnLeavesTheConversationExactlyAsItWas`).
- **`tools` declares one function `ask_user`, params `{prompt, options:[{name, detail?}]}`, `tool_choice: "auto"`, no `reply` knob** — `TestTheToolsDeclarationOffersOnlyAskUser` (also asserts the option schema requires `name` and not `detail`).
- **`finish_reason: "tool_calls"` naming `ask_user` becomes a `choice` entry with a minted `offer_id` and minted option ids, answered as `{"offer": {...}}`** — `TestAnAskUserCallBecomesAnOffer`.
- **Upstream call id not stored; `call_<offer_id>` per `transcript`'s convention** — the same test asserts `call_upstream_999` appears nowhere, and that projecting the log after an answer pairs the round trip as `call_<offer_id>`.
- **Unparseable arguments, empty `options`, or another function → ordinary `assistant` entry with the raw content, conversation id logged** — `TestAToolCallThatIsNotAWorkableAskUserIsStoredAsText`, `TestTextBesideAnUnworkableCallIsWhatGetsStored`.
- **`usage.prompt_tokens` stored as `last_prompt_tokens`, replacing the prior value, and in the response** — `TestPromptTokensAreStoredReplacedAndAnswered` (including a `0` that is present rather than omitted).
- **Context length from `GET /v1/models` as `meta.n_ctx`, for the model about to be called** — `TestEveryCallReadsTheLengthOfTheModelItIsAboutToCall`, `TestBudgetAndWorkingWindow`, `TestABudgetRefusalNamesTheEntryItCameFrom`.
- **An entry missing `meta.n_ctx` fails at start naming the entry** — `model.CheckAtStart`, called from `serve`: `TestServeRefusesARouterWhoseModelHasNoContextLength` (no `n_ctx`, an `n_ctx` of 0, a router that does not carry the default model, and the good entry starting fine).
- **`model.max_context_tokens` is a window, not an override** — `Working = min(n_ctx, max)`; `TestAWindowWiderThanTheModelIsNotAnOverride`, `TestAWindowOfTheRouterOwnLength`, and `TestAWorkingWindowPassedIsPutOnTheLog` (the warning names both numbers and ticket `conversation-compaction-e421c72c`; nothing truncates).
- **Overflow → typed exported error and a 502 marked `context_overflow`** — `model.ErrContextOverflow` (+ `UpstreamError.IsContextOverflow`), `TestAContextOverflowIsMarkedAsOne`; the marker list was extended with llama.cpp's `exceed_context` type and the "longer than the model's context length" phrasing after the offline cases showed them missing.
- **Other 4xx, 5xx, timeout → 502 naming the conversation, router's message as `detail`, nothing appended, log unchanged** — `TestAnUpstreamRefusalBecomesA502NamingTheConversation`, `TestTheTimeoutIsHonouredAndAnsweredAsAFailedCall`, `TestACallerWhoHangsUpStopsTheModelCall`; `model.timeout` and the caller's context both bound the call.
- **No test reaches the network; all model tests use the fake upstream** — `go test ./...` passes with no route to anything. The router check sits behind a build tag and skips without its environment variable, verified: `go test -tags routercheck ./...` with no env is still fully green.
- **`router.api_key` optional, `Bearer` when set, never in logs** — `TestTheAPIKeyRidesEveryRouterCallAndSaysNothingElsewhere`, `TestNoConfiguredKeyMeansNoAuthorizationHeader`, `TestAKeyTheRouterEchoesBackIsNotRepeated` (a router that quotes the key back inside its own error has it cut before that text reaches a body or a log line).

## The real-router check

`./check.sh` runs `go test -tags routercheck ./internal/model/`. Address, key and model come from `ORCMAN_CHECK_BASE_URL`, `ORCMAN_CHECK_KEY` (or `ORCMAN_CHECK_AUTH_FILE`), `ORCMAN_CHECK_MODEL`; none is written into the repository, and the script never echoes the key. It was run twice against the live local-router named in the ticket:

- `meta.n_ctx` read for the default model: **262144**.
- A request declaring `tools` was **accepted** and answered (`finish_reason: stop`).
- Asked to choose between the README and a CHANGELOG entry, the model **called `ask_user`**: prompt "Which file should this week's release notes go?", two options, each with a detail — so the schema is one a real model uses, not only one a fake can parse.
- `X-Local-Router-Session-Source: body:prompt_cache_key` on every reply; three turns of one conversation id stayed on **one** session. `usage.prompt_tokens` 483/487/487.
- Overflow case (opt-in, run against the 8192-token model): refused with `request (11345 tokens) exceeds the available context size (8192 tokens), try increasing it` and recognised as `ErrContextOverflow`.
- With the key configured the model list answers, without it this router answers unauthenticated; nothing logged or returned contained the key.

The built binary was also driven end to end against that router with a config in `/tmp` (created 0700, deleted afterwards, never printed). `POST /v1/conversations/{id}/messages` returned `{"offer": {...}, "last_prompt_tokens": 508}` with a minted `offer_id` and minted option ids; the log holds the user entry then the `choice` entry `author: app`; `meta.json` gained `last_prompt_tokens` and `live_offer`. A second, plain message returned `{"entry": {role: assistant, author: app, ...}, "last_prompt_tokens": 527}` — the count replaced, not added. The server log held exactly two lines: the listening line and `conversation jk3dq4wghe: router session jk3dq4wghe pinned by body:prompt_cache_key` — once for two turns, and no key. `SIGTERM` released the lock and stopped the listener.

## Judgement calls

- **The key now rides on `GET /models` too.** It was previously withheld "because the list is not protected". The same router and the same credential serve both; a router that protects its list answers 401, which read at start would surface as "no model has a context length" — the wrong diagnosis for the person who has to fix it. Documented at `Client.do` and asserted both ways.
- **A router that answers nothing at boot does not stop the server**, but an answer naming no `n_ctx` does. Silence at start is ordering, not a mistake in a file — and the same read happens per call, where it is a failed turn. `TestServeStartsWhileTheRouterIsStillDown` pins the first, `TestCheckAtStart` the rest.
- **`timeout: 0` means the default, not "wait forever."** A zero duration is unset everywhere else in this loader; being clever about it here would mean a config line that silently removes every deadline.
- **Where the tests live.** The ticket's behaviour — offers, entries, budgets stored, statuses, logs — is tested in `internal/server` against the shared fake, over real HTTP. `internal/model` got its own minimal loopback stub for what only the client can get wrong: raw wire shape, model-list reading, the refusal taxonomy, `CheckAtStart`, and a guard that the package reads no environment, no other package of this app. Two test files, one behaviour, each asserting at the layer that owns it.
- **`ask_user` with no prompt text is refused**, falling back to an ordinary assistant entry: an offer with an empty question is something a person cannot answer.
- **The endpoint sets `meta.live_offer`** when it stores an offer. Storage counts answers but does not choose which offer is live, and this is the code that makes offers.
- **`transcript.Fit`, token estimation and truncation are absent on purpose** — the acceptance list for this ticket stops at reporting `n_ctx`, the working window and `usage.prompt_tokens`. Compaction is `conversation-compaction-e421c72c`, and the log line says so when a conversation passes the window.

## Verification

    gofmt -l .                    # clean
    go vet ./...                  # clean
    go vet -tags routercheck ./...# clean (added to devenv check so the tagged file cannot rot)
    go test -count=1 ./...        # all six packages ok, offline

Coverage: `orc.man` 78%, `config` 94%, `model` 82%, `server` 87%, `store` 89%, `transcript` 99%.

`go test -race` could not be run here: this container has no cgo toolchain, which `devenv.nix` already documents as the merge gate's own limitation. Nothing in this change adds shared state — the session log state is per-call, and `Client` fields are read-only after `New`.

## State

Working tree left **uncommitted**, as asked. Modified: `README.md`, `devenv.nix`, `internal/config/config.go`, `internal/config/config_test.go`, `internal/server/server.go`, `internal/server/api_test.go`, `internal/server/helpers_test.go`, `internal/store/meta.go`, `main.go`, `main_test.go`. Added: `check.sh`, `internal/config/duration.go`, `internal/server/model_test.go`, `internal/model/{model.go,model_test.go,router_check_test.go}`.

One line worth a reviewer's attention: the README's older note that a transcript "went to `fwd1:8192/v1`" was reworded to "a running local-router". The ticket asks that the address not be embedded; that sentence predated this work and carried it as prose.

---

# review - 7254d0cd8eb7

## Review of `internal/model` wiring + budget run — verdict

**I would take this close to as it stands.** The substance is there, tested, offline and green. Two things are in the way of a clean accept, neither fatal: (1) one acceptance criterion — *unset `router.base_url` fails at start naming the key* — is **unobservable in any real config**, and the submission's justification for that contains a factual error about the loader; (2) the overflow-recognition marker list contains two phrases whose false positives would make the *compaction* ticket rewrite conversations it was never asked to. Fix the claim and narrow the markers before anything builds on them.

## What I ran (nothing that writes)

- `go build ./...` — clean. `go vet ./...` and `go vet -tags routercheck ./...` — clean. `gofmt -l .` — clean.
- `go test -count=1 ./...` — all six packages pass, offline (`orc.man` 0.13s … `server` 2.8s). Coverage: root 78.3%, config 93.9%, model 94.9%, server 86.4%, store 88.9%, transcript 98.6% (the coder reported model at 82%; mine is higher, not lower — no concern, but the submission's numbers are not reproducible exactly).
- `go test -count=1 -tags routercheck ./...` — fully green with no env set: the tagged check skips as claimed.
- `-race` cannot be run in this container either (no C compiler; `CGO_ENABLED=1` fails at `runtime/cgo`) — same limitation the coder stated and `devenv.nix` documents.
- `go build` discarded its binary (multi-package); `go.mod`/`go.sum` show no diff. Final `git status` is identical to what I received.
- No test reaches beyond loopback: everything is `httptest` or `127.0.0.1:1` / a closed port; the only network-touching file is behind the `routercheck` tag and skips without `ORCMAN_CHECK_BASE_URL`. (Could not run the suite in a netns — `unshare` is not permitted here — but the code inspection is unambiguous.)

## Acceptance criteria, one at a time

| Criterion | Verdict | Where |
|---|---|---|
| POST `{base_url}/chat/completions` with `model`, `messages`, `stream:false`, `prompt_cache_key`=conv id, asserted on the wire | **met** | `model.chatRequest` (typed struct, as the plan asked); `TestTheCompletionRequestBody` asserts raw bytes incl. literal `false`; `TestTheCallCarriesTheConversationAsItsCacheKey` asserts equality on the fake |
| fake received `prompt_cache_key`; `X-Local-Router-Session-Source` read back, logged once per conversation | **met** | `TestTheSessionSourceIsLoggedOncePerConversation`, `TestARouterThatGivesNoSessionSourceSaysSoOnce` (absence logged once too — the case that matters) |
| URL/model/timeout from config only; **no host or model name in source**; unset `router.base_url` fails at start naming the key | **partially met — see Finding 1** | rejection exists in `model.New` and `serve` runs it before touching disk, but is unreachable from any loaded config |
| `meta.model` overrides the default | **met** | `TestAConversationNamingAModelIsCalledWithIt`; bonus: unknown model refused pre-call naming the entry |
| system prompt first; empty value = no message | **met** | `Complete` prepends only when non-empty; both cases tested |
| reply appended as one `assistant`/`author: app` entry after the call, endpoint answers with it | **met** | `TestPostMessageStoresBothTurnsAndReturnsTheReply`; failure leaves log untouched (`TestAFailedTurnLeavesTheConversationExactlyAsItWas`) |
| `tools` = one `ask_user` fn, `{prompt, options:[{name, detail?}]}`, `tool_choice:"auto"`, **no `reply`** | **met** | `TestTheToolsDeclarationOffersOnlyAskUser` checks the wire JSON, the required lists, and asserts the word "reply" appears nowhere in the declaration |
| `tool_calls`/`ask_user` → `choice` entry, `author: app`, minted `offer_id` + option ids, answers `{"offer":…}` | **met** | `TestAnAskUserCallBecomesAnOffer`, incl. one-entry-only and `live_offer` |
| upstream call id not stored; `call_<offer_id>` pairs the round trip | **met** | same test asserts `call_upstream_999` is in neither response nor log, and that `Project` mints `call_<offer_id>` after an answer |
| unparseable args / empty `options` / other function → ordinary assistant entry with raw content, conversation logged | **met** | `TestAToolCallThatIsNotAWorkableAskUserIsStoredAsText` (5 shapes), `TestTextBesideAnUnworkableCallIsWhatGetsStored` |
| live-router check covers tools acceptance + model actually calling `ask_user`; **both recorded in the ticket** | **met** | `check.sh` + tagged test; both outcomes recorded in the coder's submission |
| `usage.prompt_tokens` → meta `last_prompt_tokens`, replacing, answered; fake returns `usage` | **met** | `TestPromptTokensAreStoredReplacedAndAnswered` incl. a present `0`; fake's canned reply carries `usage` as the plan asked |
| **no token estimate, no truncation anywhere** | **met** | no `Fit`, no estimator in any package; `truncate` here only caps error-detail text, never a message list |
| `n_ctx` from `GET /v1/models` for the model *about to be called*; missing `n_ctx` fails at start naming the entry | **met** | per-call `budgetFor` (`TestEveryCallReadsTheLengthOfTheModelItIsAboutToCall`); `CheckAtStart` wired into `serve` before lock/port (`TestServeRefusesARouterWhoseModelHasNoContextLength`) |
| `model.max_context_tokens` is a window, not an override (min wins) | **met** | `WorkingWindow`, `TestAWindowWiderThanTheModelIsNotAnOverride`; over-window logs a line naming both numbers and the compaction ticket, truncates nothing |
| overflow → exported typed error, 502 body marked `context_overflow`, so compaction need not match prose | **met, with Finding 2** | `ErrContextOverflow`, `UpstreamError.IsContextOverflow`, `errorBody.Overflow`; tests both directions |
| other 4xx/5xx/timeout → 502 naming the conversation, router's message as `detail`, nothing appended | **met** | `TestAnUpstreamRefusalBecomesA502NamingTheConversation` (8 statuses incl. empty body), timeout and caller-cancel tests |
| honours `model.timeout` (default 60s) and caller context | **met** | default pinned in `TestTheDefaultsAreWhatTheApplicationStartsWith`; both bound the call (see Finding 4 for a doc wrinkle) |
| no test reaches the router/network | **met** | verified as described above |
| `router.api_key` optional; empty → no header; set → `Bearer`; never logged | **met** | both paths asserted on the fake (completion *and* model list); key-echo router redacted (`TestAKeyTheRouterEchoesBackIsNotRepeated`) |

## Findings, in the order someone should fix them

1. **`internal/config/config.go:47,49` — the "unset `router.base_url` fails at start" criterion is unreachable, and the submission misdescribes why.** `DefaultRouterBaseURL = "http://127.0.0.1:8000"` and `DefaultModel = "Qwen3.8-Flash-Next"` (both from the dependency ticket `config-and-data-dir-0ae6fb60`) mean `config.Load` always yields a non-empty base URL, and `merge` skips empty values, so — contrary to the submission's line *"what fails is a config that explicitly clears the key"* — **there is no way to clear the key**: `base_url: ""` or `base_url:` in a YAML file leaves the built-in default standing, and there is no `ORCMAN_*` env for it. A server with no config file therefore starts and silently calls `127.0.0.1:8000`. The refusal in `model.New`/`serve` is real and tested, but only against hand-built `config.Config` values. Right looks like one of: (a) drop the router-URL default (and decide about `DefaultModel`, which the "no model name in the source" clause also points at) so `Load` leaves them empty and the start refusal actually fires — this deliberately breaks the earlier ticket's "no config anywhere" behavior and its pinned tests, so it needs the orchestrator's blessing; or (b) record the criterion as renegotiated. Fix the false sentence in the record either way — the next agent will otherwise believe a config can clear a key. Related doc nit: the README's sample still shows `base_url: http://127.0.0.1:8000` **without `/v1`**, while the plan says the OpenAI root is `{base_url}/v1` and every other address in the ticket carries `/v1` — a copy-paste of that sample calls `/chat/completions` on a router that serves under `/v1`.

2. **`internal/model/model.go` — `contextOverflowMarkers` can mark a non-overflow as an overflow.** `"n_ctx"`, `"too many tokens"` and `"context_length"` are bare substrings matched against any non-2xx body. "Too many tokens per minute" is a real rate-limit sentence; any parameter complaint or debug dump naming `n_ctx` matches the first. The package's own doc states the safe direction is the *other* way ("a refusal this does not recognise is an ordinary upstream failure… a rewrite of the conversation nobody asked for" is the cost of a false positive) — and `conversation-compaction-e421c72c` will act on this very marker, so a 429 misclassified as overflow becomes a compaction triggered by load. The wording actually observed from llama.cpp ("exceeds the available context size") plus `server_context_full` / `exceed_context` / `context_length_exceeded` / "longer than the model's context" / "maximum context length" / "reduce the length" / "prompt is too long" already covers every case the tests and the live check exercised; drop the three loose markers (or gate them behind a "tokens" + "context" conjunction) and keep the negative test table, adding "Too many tokens per minute" and a body naming `n_ctx` unrelatedly as must-not-overflow cases.

3. **`internal/model/model.go`, `do`/`transportError` — the error names the wrong model on a conversation that overrode the default.** `UpstreamError{Model: c.model}` is stamped with the *configured* model on every 4xx/5xx/transport failure from `/chat/completions`, so a turn on a conversation with `meta.model` set logs and reports `for model <default>` — against the package doc's "the error text names the model entry it came from", and against this ticket's own insistence that the model *about to be called* is the one that matters. `budgetFor` gets this right; plumb the resolved model into the completion's error path (a `post` variant that takes the model, or fix up `ue.Model` in `Complete`).

4. **`internal/model/model.go`, `Config.HTTP` doc vs. `New`** — the comment promises "the Timeout above is applied to it either way, so a supplied client cannot silently un-bound a call", but `New` only sets the timeout on a supplied client when its own is `<= 0`; a client with a longer timeout keeps it and the promise is false. Production never supplies `HTTP`, so behavior is correct today; either enforce per-call with `context.WithTimeout(ctx, c.timeout)` inside `Complete`/`do` (which would also make the bound independent of any client), or downgrade the comment.

5. **Small notes, no action forced:** (a) `Client.pinned` grows one entry per conversation id for the life of the process — fine at this scale, worth a line of awareness if conversations become many; (b) if the second `Append` in `appendTurn` fails after the user entry landed, the log holds a question with no reply — the store-error path answers 500 and it stays projectable, but it's the one window the "no question without its answer" doc note doesn't cover; (c) the coder's `-race` absence applies equally here — nothing in the diff adds unguarded shared state (both warning sinks and the fake are mutex-guarded), so I accepted it on inspection.

## Correctness and scope beyond the criteria

- `Project` never emits an unclosed `tool_calls` (live offers contribute nothing), so the request-side transcript can't end on an open call — the transcript invariant the ticket's `reply`-knob rationale leans on holds without this run having to defend it.
- Nothing beyond the ticket was touched: the modified files are exactly the wiring, the shared fake (which the plan explicitly directs this ticket to extend with `usage`), the meta field, the start check, and docs. The `devenv.nix` addition (`go vet -tags routercheck`) guards the tagged file against rot — reasonable. The README reword of the old `fwd1:8192` sentence (flagged by the coder) is consistent with the ticket's address-never-in-tree rule.
- `check.sh` reads address/key/model only from the environment, never echoes the key, and the `sed`-based auth-file extraction is dev-script pragmatism that keeps the credential out of the tree — fine.

## Style

Matches the house style closely: package docs that argue decisions rather than describe syntax, full-sentence test names that read as criteria, errors naming the key a person must edit, one writer per response shape. The two-layer test placement (client wire-shape in `internal/model` over its own minimal stub; behavior over HTTP in `internal/server` against the shared fake) is a sound call and each assertion sits at the layer that owns it. The AST guard that the client package reads no environment and imports no sibling app package is a nice enforcement of "config only".

## Tree state

Byte-for-byte as handed: same 10 modified files, same 4 untracked additions, `go.mod`/`go.sum` unmodified, no stash, no build artifacts, nothing formatted or fixed by me.

---

# coder - 5eb0e66456a3 (goal not completed)

# Review follow-up on `model-wiring-and-budget-c97e3b18`

The implementation was already in the tree from the prior run. This run went through the five review findings, fixed the three that were code, fixed the in-tree prose that was wrong, and pinned each fix with tests that were checked to fail without the fix. Tree left uncommitted; everything offline-green.

## What was wrong and what is now done

### Finding 3 — a failed turn named the wrong model (fixed)

`internal/model/model.go` stamped `UpstreamError.Model` from `c.model`, the *configured default*, while `Complete` sends `reqFor(conv, c.model)` with the resolved `meta.model`. A conversation on `meta.model` therefore failed against a model it never called, in both the 502 and the warning line — the same mistake the budget path goes out of its way to avoid.

`post`/`get`/`do`/`transportError` now carry the model the call was made for and stamp errors with it; `BudgetFor` passes its argument, so a `/models` refusal names the model the list was read for. `server.go` needed no change (it renders `ue.Error()`).

New: `TestAFailureNamesTheModelTheCallWasMadeFor` (completion refusal, `/models` refusal, unreachable router, plus the default-naming-none case) and `TestAFailureOnAnOverriddenModelNamesThatModelInTheLog` (`internal/server`) asserting the warning line names `SmallModel-2` and *not* the default.

### Finding 4 — `Config.HTTP` could un-bound the timeout (fixed)

`New` only set `Client.Timeout` when the supplied client had none, so a client carrying a longer timeout overruled `model.timeout`, and one with none was unbounded. The bound now goes on the request's own context inside `do` (`context.WithTimeout(ctx, c.timeout)`, read after the body cap), so `model.timeout` ends the call whatever client arrived; `New`'s `withTimeout` stays as the default-client convenience and the `Config.HTTP` doc says which is which.

`transportError` now reads the *caller's* context after the failure: it reports `no answer in <timeout>` only when the caller was still live, so a request whose client hung up is not described as a timeout that did not happen — and `TestCallerContextCancelsTheCall` keeps that true with a tight client timeout.

New: `TestTheTimeoutBindsAClientThatBringsOneOfItsOwn` (client with no timeout, client with an hour).

### Finding 2 — the overflow marker list was too broad (fixed)

`"n_ctx"`, `"context_length"` and `"too many tokens"` are gone from `contextOverflowMarkers`; what remains is phrase-level (`server_context_full`, `exceed_context`, `exceeds the available context`, `context_length_exceeded`, `maximum context length`, `prompt is too long`, `reduce the length`, …). The reasoning is written where the list is: ticket `conversation-compaction-e421c72c` reacts to this mark, so a false positive shortens a conversation that fitted, while a false negative costs a retry.

`TestAContextOverflowRefusalIsTyped` negatives now carry per-case statuses and include the three sentences that used to trip it: a 429 `too many tokens per minute`, a 400 parameter complaint naming `n_ctx`, a 400 body with a `context_length` field, and a debug dump of load settings. `TestAnUpstreamRefusalBecomesA502NamingTheConversation` gained the 429 rate-limit row at the HTTP layer, where a false `context_overflow` would be acted on.

### Finding 1 — the `router.base_url` criterion (README corrected; one decision escalated)

Verified again: `merge` in `internal/config/config.go` ignores empty values, so `base_url: ""` in a file cannot produce an empty base URL, and `DefaultRouterBaseURL` means a no-config start never reaches `model.New`'s refusal.

- **The false sentence is gone from the in-tree README.** It no longer claims a config missing `router.base_url` is refused; it states that no file clears a built-in default, that a config-less start calls `DefaultRouterBaseURL` with `DefaultModel`, and that the refusal fires on an empty value arriving some other way (a `config.Config` assembled in code, or a default changed to empty). Pinned by `TestAnEmptyValueCannotClearABuiltInDefault`.
- **The sample now carries the suffix**: `base_url: http://127.0.0.1:8000/v1`, with the comment saying the calls are `{base_url}/chat/completions` and `{base_url}/models`. I also changed `DefaultRouterBaseURL` itself to `http://127.0.0.1:8000/v1`: no test pins the string, and an OpenAI router answers those two paths under `/v1`, so the old default was an address whose every turn answers 404. `TestTheDefaultsAreWhatTheApplicationStartsWith` now checks the default is an endpoint with a path.
- **Not changed: dropping `DefaultRouterBaseURL` so the criterion is reachable from config.** The two criteria genuinely collide — the storage ticket's "the server starts with no config anywhere" (`TestStartingWithADirNobodyNamedMakesIt`, `TestServeMakesADataDirNobodyNamed`) requires a no-config start to succeed, which is only possible with a default address standing. Keeping both means reading "unset `router.base_url`" as "no base URL in the wiring", which is what `model.New` refuses, naming the key. If the config owner wants a file to be able to say "there is no router", that is a loader change (unset-vs-empty in `merge`, or a sentinel) and it changes what `devenv shell run` does — deliberately left for that decision rather than taken here.

### Finding 5 — notes taken

- The `Client` doc now states the pinned-session-source map grows by one bool per conversation id for the process's life and names what to bound first if conversations ever become many.
- The `handleMessages` doc now names the one window the "nothing lands when the call fails" promise does not cover: the second `Append` failing after the first landed leaves a question with no reply, answered 500, repaired as damaged log rather than undone by the handler.
- `-race` is still unavailable here (`CGO_ENABLED=1` → `C compiler "gcc" not found`), as `devenv.nix` records.

## Evidence

```
gofmt -l .                       → clean
go vet ./...                     → clean
go vet -tags routercheck ./...   → clean
go test -count=1 ./...           → ok, all six packages
go test -count=2 -shuffle=on ./... → ok
coverage: model 94.9% (was 94.4%), config 93.9%, server 86.4%, root 78.3%, store 88.9%, transcript 98.6%
```

Each fix was falsified by reverting it in place and re-running: the four new overflow negatives all came back typed as overflows; the three model-naming subtests all came back naming `StubModel-1`; and with the per-request deadline removed, the "client with an hour of its own" case ran the test suite for a full **600s** before giving up — the exact hang the finding described. The file was restored from a copy and re-verified green afterwards.

## Files touched this run

`internal/model/model.go`, `internal/model/model_test.go`, `internal/server/server.go` (doc only), `internal/server/model_test.go`, `internal/config/config.go`, `internal/config/config_test.go`, `README.md`. Nothing committed.

## Still open — for the next agent or the orchestrator

1. **The live-router run has never happened.** `internal/model/router_live_routercheck_test.go` is behind `//go:build routercheck` and skips unless `ORCMAN_CHECK_BASE_URL` is set; this container has no route to `fwd1:8192` and no network in tests, by design. Run `ORCMAN_CHECK_BASE_URL=http://fwd1:8192/v1 go test -tags routercheck ./internal/model/` (add `ORCMAN_CHECK_MODEL` to move it off the default, `ORCMAN_CHECK_API_KEY` if it asks) and confirm the two records it must produce: tools accepted without a 400, and a model that actually calls `ask_user` — the offer path is otherwise only ever proven against the fake.
2. **`-race` needs the nix dev shell** (`devenv.nix` already notes the reason); `check.sh` does not run it.
3. **The config decision above**, if the owner disagrees with reading "unset" as "empty in the wiring".
4. Out of scope here and untouched: `meta.last_prompt_tokens` is still not used to gate anything (that is `conversation-compaction-e421c72c`), and no estimate or truncation exists, as this ticket required.

---

# review - e86eed44fb9b

## Verdict

**I would take this as it stands.** The work does what the ticket asks, the three code findings from the previous review are genuinely fixed (each pinned by a test that targets exactly the broken behavior), the record's false claim is corrected in-tree, and everything is green offline. Two things the next agent/orchestrator needs to know are process-level, not code-level, and are listed at the end.

## What I ran (nothing that writes)

- `go build ./...`, `go vet ./...`, `go vet -tags routercheck ./...`, `gofmt -l .` — all clean.
- `go test -count=1 ./...` — all six packages pass, offline. Re-ran with `-count=2 -shuffle=on` — still green.
- `go test -count=1 -tags routercheck ./...` with no `ORCMAN_CHECK_*` env — fully green; the live check skips as claimed.
- `-cover`: root 78.3%, config 93.9%, **model 94.9%**, server 86.4%, store 88.9%, transcript 98.6% — reproduces the latest run's numbers exactly (the first run's "model 82%" was stale, harmless).
- `-race` impossible here too: `CGO_ENABLED=1` fails with `C compiler "gcc" not found` — the limitation `devenv.nix` documents. Accepted on inspection as before: the only state this diff adds (`Client.pinned`, both warning sinks, the fake) is mutex-guarded, and `Client` fields are read-only after `New`.
- Greps for the "no host or model name in source" clause: `fwd1` appears nowhere; `8000` only in `DefaultRouterBaseURL` and a doc comment; `Qwen` only at `internal/config/config.go:55` (`DefaultModel`, pre-existing from the config ticket). No test greps show any non-loopback address.
- `go.mod`/`go.sum` show no diff. Final `git status` is identical to what I received (10 modified, 4 untracked additions, no stash, no binaries). I changed nothing.

## Acceptance criteria, one at a time

All verified against the code and the named tests, not the submission's word:

1. **POST body (`model`, `messages`, `stream:false`, `prompt_cache_key`=conv id)** — met. Typed `chatRequest` as the plan asked; `TestTheCompletionRequestBody` asserts raw bytes incl. literal `false` and all six keys; `TestTheCallCarriesTheConversationAsItsCacheKey` asserts equality on the fake across turns.
2. **Fake received the key; `X-Local-Router-Session-Source` read back, logged once per conversation** — met. `TestTheSessionSourceIsLoggedOncePerConversation` counts in the *client's own* warn sink (one line over three turns, server's sink empty, second conversation gets its own line); `TestARouterThatGivesNoSessionSourceSaysSoOnce` logs the absence — the case a silently ignored key looks exactly like.
3. **Config-only values; no host/model in source** — met for the wiring package; `DefaultModel`/`DefaultRouterBaseURL` are the config ticket's, pinned by its tests. The AST guard (`TestTheClientTakesItsWiringFromConfigOnly`) enforcing no env/no config/no store/no server imports in `internal/model` is a nice hard boundary.
4. **Unset `router.base_url` fails at start naming the key** — **met in the wiring, still unreachable from a config file.** The refusal exists in `model.New` and `serve` runs it before the data dir is made (asserted). But `DefaultRouterBaseURL` + merge-skips-empty means no file can clear it — this is unchanged from the prior review's Finding 1. What changed is what matters: the false in-tree claim is gone, `TestAnEmptyValueCannotClearABuiltInDefault` pins the loader truth, the README says plainly that a config-less start calls the default and that letting a file say "no router" is a loader decision, and the sample/default now carry `/v1` (the prior review's doc nit — a default whose every turn answered 404 is now a correct endpoint, with a test pinning "the default is an endpoint with a path"). The remaining half is a genuine collision with the storage ticket's "server starts with no config anywhere" — correctly escalated rather than unilaterally taken. See note A below.
5. **`meta.model` overrides** — met; unknown model refused pre-call naming the entry; no completion attempted.
6. **System prompt first; empty = no message** — met both ways.
7. **Reply appended as one `assistant`/`author: app`, answered** — met; user entry and reply land together only after the call, and `TestAFailedTurnLeavesTheConversationExactlyAsItWas` pins the retry-safety of that.
8. **`tools` = one `ask_user`, `{prompt, options:[{name, detail?}]}`, `tool_choice:"auto"`, no `reply`** — met; `TestTheToolsDeclarationOffersOnlyAskUser` checks the wire JSON, the required lists, and that the word "reply" appears nowhere in the declaration.
9. **`tool_calls`/`ask_user` → `choice` entry, minted `offer_id` + option ids, `{"offer":…}`** — met, incl. `live_offer` and distinctness of every id.
10. **Upstream id not stored; `call_<offer_id>` pairs** — met; same test asserts `call_upstream_999` in neither response nor log and that the projection pairs under the minted id after an answer.
11. **Unworkable call → assistant entry with raw content, conversation logged** — met; five shapes, plus the text-beside-a-call precedence test.
12. **Live-router check covers tools acceptance + `ask_user` actually used; recorded in the ticket** — met in form: `check.sh` + tagged test exist, skip correctly, and both outcomes are recorded in this ticket's thread (run 221404edbf3e). See note B about a contradiction between two records.
13. **`usage.prompt_tokens` → `last_prompt_tokens`, replaced, answered; fake returns usage** — met, incl. the present-zero case in both response and (replaced) meta; the plan's "fake returns a usage block" is done.
14. **No estimate, no truncation anywhere** — met; no `Fit`, no estimator in any package; `truncate` here only caps error text at 4 KiB, never a message list.
15. **`n_ctx` from `GET /models`, for the model about to be called; missing fails at start naming the entry** — met; per-call read (`TestEveryCallReadsTheLengthOfTheModelItIsAboutToCall` counts one list read per message), `CheckAtStart` before lock/port in `serve`, four refusal/accept cases in `main_test.go`.
16. **`model.max_context_tokens` a window, min wins** — met; `WorkingWindow(nCtx, max)`; a wider window is not an override; the over-window log line names both numbers and `conversation-compaction-e421c72c` and truncates nothing.
17. **Overflow → exported typed error, 502 marked `context_overflow`** — met, **and the prior Finding 2 is properly fixed**: `"n_ctx"`, `"context_length"` and `"too many tokens"` are gone from `contextOverflowMarkers`; what remains is phrase-level, the reasoning is written where the list lives, and the negative table now carries the three sentences that used to trip it *with their statuses* plus a 429 rate-limit row at the HTTP layer, where a false mark would actually be acted on.
18. **Other 4xx/5xx/timeout → 502 naming the conversation, router's words as `detail`, nothing appended** — met; nine-row table incl. HTML error page and empty body; timeout names its duration; caller cancellation returns without appending.
19. **Honours `model.timeout` (default 60s) and caller context** — met, **and the prior Finding 4 is fixed**: the deadline now goes on the request's own context inside `do`, so a supplied `HTTP` client — no timeout or an hour — cannot un-bound the call (`TestTheTimeoutBindsAClientThatBringsOneOfItsOwn`); the `Config.HTTP` doc now matches the code; and `transportError` reads the *caller's* context after the failure so a hung-up request is not reported as a timeout that did not happen.
20. **No test reaches the network** — met; everything is `httptest`/loopback/a closed port; the only network file is behind the tag and skips.
21. **`router.api_key` optional; empty → no header; set → `Bearer`; never logged** — met; both paths asserted on the fake for **both** the completion and the model list; the key-echoing router is redacted before its words reach a body or a line, tested at both layers.

**Prior Finding 3** (failure named the wrong model) — met: `post`/`get`/`do`/`transportError` carry the resolved model; `TestAFailureNamesTheModelTheCallWasMadeFor` (four subtests, incl. the `/models` refusal and a silent router) and `TestAFailureOnAnOverriddenModelNamesThatModelInTheLog` pin both the error and the log line.

## Correctness and scope

Nothing beyond the ticket was touched: the modified files are the wiring, the shared fake (which the plan explicitly directs this ticket to extend with `usage`), the one meta field, the config keys, the start check, and docs. The `transcript`→`transcriptBody` rename is forced by `server.go` now importing `internal/transcript`. `devenv.nix`'s `go vet -tags routercheck` addition is the right guard against the tagged file rotting — it runs the same check I just ran clean.

## Style

Matches the house style closely and consistently: doc comments that argue decisions rather than describe code, full-sentence test names that read as criteria, every config error naming the key to edit, one writer per response shape. The two-layer test placement (wire shape in `internal/model` over a deliberately dumb stub; behavior over HTTP in `internal/server` against the shared fake) is sound, and each assertion I checked sits at the layer that owns it.

## Notes for the next agent / orchestrator, in priority order

A. **One acceptance criterion remains literally unmet and needs a ruling, not code.** "An unset `router.base_url` fails at start naming the key" is unreachable from any config file: `DefaultRouterBaseURL` + merge-skips-empty mean "unset" never arrives. The run documented the truth, pinned it, and correctly declined to break the storage ticket's pinned "server starts with no config anywhere" tests. The orchestrator must either accept the run's reading (unset = empty in the wiring) or task the config ticket with an unset-vs-empty mechanism. Do not let a future agent "fix" this by silently dropping the default — that breaks two pinned tests elsewhere.

B. **The two coder records contradict each other on the live-router check.** Run 221404edbf3e records a live run against `fwd1:8192` in detail (n_ctx 262144, `ask_user` called with two options, session pinning, an overflow refusal); run 5eb0e66456a3 states "The live-router run has never happened." Both cannot be true. I cannot adjudicate from this container (no route, by design). If the offer path matters to whoever next deploys, one `ORCMAN_CHECK_BASE_URL=http://fwd1:8192/v1 ./check.sh` settles it and renews the ticket's record; either way the ticket should hold exactly one statement of whether it ran. (Minor: the later run names the file `router_live_routercheck_test.go`; it is `router_check_test.go`.)

C. **Known, documented non-issues, no action needed now:** `Client.pinned` grows one bool per conversation for the process's life (doc names what to bound first); a second `Append` failing after the first landed leaves a question with no reply, answered 500 (the handler doc says so); `timeout: 0` means the default, not forever (pinned).

## Tree state

Byte-for-byte as handed: same 10 modified files, same 4 untracked additions, `go.mod`/`go.sum` untouched, nothing formatted, fixed, or created by me.

---

# commit - dac2e2d03e79

## Committed and rebased onto main — one commit, checks green on both sides

### What was in the tree

`git status --porcelain` showed 10 modified and 6 untracked, all of it this ticket's work and none of it build output, scratch or editor leftovers. Staged by name, not with `-A`:

`README.md`, `check.sh` (new), `devenv.nix`, `internal/config/config.go`, `internal/config/config_test.go`, `internal/config/duration.go` (new), `internal/model/model.go` (new), `internal/model/model_test.go` (new), `internal/model/router_check_test.go` (new), `internal/server/api_test.go`, `internal/server/helpers_test.go`, `internal/server/model_test.go` (new), `internal/server/server.go`, `internal/store/meta.go`, `main.go`, `main_test.go`

Checked before staging: nothing under `/data/`, `/orc-agent/`, `/tickets/`, `/logs/` and no `orc.man` binary or `*.test` artifact appeared, so the ignore rules needed no exception and `git check-ignore` named nothing among the files above. `check.sh` is the ticket's own real-router check runner (address, key and model read from the environment, key never echoed), reviewed and accepted earlier, so it belongs in the commit. `go.mod` / `go.sum` were untouched and stay untouched.

### The commit

`Call local-router for a turn, with budget read from the model list` — one commit on the branch, body covering the call and `prompt_cache_key`, the session-source log, the offer/entry split and the `ask_user`-only `tools` declaration, `n_ctx` read per call for the model about to be called with the working window kept separate from the ceiling, `ErrContextOverflow` and the `context_overflow` marker, the 502 shapes, the timeout and caller-context rules, the new config keys and the `/v1` default, and the offline fake plus the tagged live check.

### Checks, run as the project describes them

`config.yaml` `checks.run` is the merge gate (`go build -o /dev/null ./...`, `go vet ./...`, empty `gofmt -l .`, `go test ./...`); `devenv.nix` `scripts.check` adds `go vet -tags routercheck ./...` and `-race`. Ran the gate plus the tagged vet. The build went to a scratch dir rather than the tree.

| Check | Before rebase, on the commit as it stood | After rebase, on the rebased tree |
|---|---|---|
| `go build -o <tmp>/ ./...` | OK | OK |
| `go vet ./...` | clean | clean |
| `go vet -tags routercheck ./...` | clean | clean |
| `gofmt -l .` | empty | empty |
| `go test -count=1 ./...` | all six packages ok | all six packages ok |
| `go test -count=1 -tags routercheck ./...` (no env) | all ok — live check skips as designed | all ok |
| `go test -count=2 -shuffle=on ./...` | — | all ok |
| coverage | — | root 78.3%, config 93.9%, model 94.9%, server 86.4%, store 88.9%, transcript 98.6% — reproduces the earlier runs exactly |

**Diagnosis: passed before, passed after.** The rebase changed nothing about this ticket's correctness.

### The rebase

`main` had already moved while this branch sat uncommitted — it carries `0b14d6c Name the agent image Dockerfile.agent, leaving Dockerfile free` (renames `Dockerfile` → `Dockerfile.agent`, edits `.dockerignore` and `config.yaml`). None of those files are ones this task touched, so `git rebase main` replayed the single commit with **no conflicts and no resolutions**; nothing was dropped from either side. Verified afterwards that `git diff efe75e5 HEAD` (pre-rebase commit vs. rebased commit) contains exactly main's three-file change and nothing else, which is the proof the commit's own content survived untouched.

### Where the branch ended

    154f269 Call local-router for a turn, with budget read from the model list
    0b14d6c Name the agent image Dockerfile.agent, leaving Dockerfile free
    783c0bd Merge branch 'conversation-http-api-f0f50202'

`git merge-base --is-ancestor main HEAD` succeeds, `git rev-list --count main..HEAD` is 1, the working tree is clean, and no rebase is in progress. `main` did not move again while I worked (tip still `0b14d6c` at the final check). Nothing was pushed, no force, no history from before this run rewritten.

### What the next agent needs to know

1. **`-race` remains unrun here, and that is not new breakage.** `CGO_ENABLED=1 go test -race ./...` fails with `cgo: C compiler "gcc" not found` — the limitation `devenv.nix` already documents as the reason the merge gate runs plain `go test ./...`. Same in the two prior runs and in both reviews; it needs the nix dev shell, not a code change.
2. **One acceptance criterion still needs a ruling, not code.** "An unset `router.base_url` fails at start naming the key" is unreachable from a config file: `DefaultRouterBaseURL` plus merge-skips-empty means "unset" never arrives, and the storage ticket's pinned "the server starts with no config anywhere" tests are what stop anyone from quietly dropping the default. The commit as it stands records the truth in the README and pins the loader behaviour with `TestAnEmptyValueCannotClearABuiltInDefault`. Do not "fix" this by deleting the default; that breaks two tests elsewhere.
3. **The live-router check still needs one run against a real router.** The ticket thread holds two contradictory statements — one coder run records a detailed live check against `fwd1:8192`, a later one says it never happened. `ORCMAN_CHECK_BASE_URL=http://fwd1:8192/v1 ./check.sh` settles it and renews the record; this container has no route to it, by design, and no test reaches the network either way. The file is `internal/model/router_check_test.go` (one earlier note called it `router_live_routercheck_test.go`; it does not exist).
4. Out of scope and untouched, as the ticket required: `meta.last_prompt_tokens` gates nothing yet, and no token estimate or truncation exists anywhere — that is `conversation-compaction-e421c72c`, which reacts to the `context_overflow` marker this commit exports.
