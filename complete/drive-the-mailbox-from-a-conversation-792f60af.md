---
id: drive-the-mailbox-from-a-conversation-792f60af
agent: review
priority: 5
history:
  - {run: 101916650cb7, agent: coder, start: "2026-12-30T07:26:55.615536638Z", end: "2026-12-30T08:19:36.505406366Z",
    exit: 0}
  - {run: 1a6c033dc85f, agent: review, start: "2026-12-30T08:19:38.007837065Z", end: "2026-12-30T08:29:53.633928236Z",
    exit: 0}
---
# drive the mailbox from a conversation

## Description

This README's first paragraph promises one direction: *the first source is orc.ai - a ticket that
moves to `blocked/` needs a human decision, so an event arrives with the options, the person picks
one, and the choice is sent back to orc.ai*. That leg is built: source tokens and ownership, the
`/v1/sources/*` endpoints, offers with buttons answered once and posted back over a retrying ladder,
Web Push to the phone. The other direction has nothing. The only things this program calls over a
network are a model, a callback, and a push service.

So the phone can be told about a ticket and cannot make one. Add an MCP client pointed at orc.ai's
operator endpoint (`serve-an-operator-mcp-endpoint`, in that project's mailbox - a dependency a
`depends-on:` line cannot carry across two mailboxes, so it is said here instead) and give the model
those tools, so *make a ticket for the header row and send it to the coder* is a sentence that works
from a phone.

## Acceptance criteria

- Config: the operator endpoint's base URL and the path to a file holding its token, mode 0600, both
  documented in the example config. A token in the config file itself is refused, because this repo's
  `config.yaml` is committed and one that lands there is a secret in git - the reasoning fwd1's
  `/srv/orc.man/config.yaml` exists to keep out of the tree.
- **With no orc.ai configured, or one that cannot be reached, the chat starts and behaves exactly as
  today**, with the ticket tools simply absent and one line at startup saying which. The router was
  made a non-startup-dependency for the same reason in orc.ai's
  `generate-the-model-catalog-from-a-subcommand`; a chat that cannot open because its runner is down
  is worse than a chat without a runner.
- One tool per command the operator endpoint offers, named the way the CLI names it, so the phone's
  vocabulary and the keyboard's are the same words.
- **A project the caller does not run, and an agent the project does not have, are both refused here,
  before anything leaves the process, and the refusal says what the real choices were.** This is the
  failure the ticket exists to avoid: a model inventing `implementer` for a project whose agents are
  `coder`, `review` and `commit`, or `orc.ai` for a project it has never heard of. The project list
  and the agent names come from the endpoint's own reads, fetched at startup and refreshable, never
  hard-coded here.
- Tool results reach the conversation as text a person reads, not as JSON pasted into the transcript:
  what moved, from where to where, and what will happen next. A `complete` in particular leads with
  whether it merged or whether the project's checks stopped it, which is the one line worth reading
  on a phone.
- They route by shape the way `set_timer` and `ask_user` already do, so a turn that both does a thing
  and asks a question still projects into a clean transcript - the same rule the schedule tools were
  routed by.
- A failed write is reported with orc.ai's reason and **never retried on the person's behalf**.
  `complete` and `task_remove` are not idempotent, and a client that retries a merge because the
  response was slow is a client that merges twice when the first one had only its reply lost.
- Nothing in this ticket posts events as a source, starts a conversation from orc.ai, or implements
  any part of the offers ladder. That half exists already and is orc.ai's to send; doing a piece of it
  here so a result is visible in the chat is how two halves end up disagreeing about one protocol.
- Tests: each tool against a stub of the operator endpoint, including its error replies; the
  unknown-project and unknown-agent refusals proving nothing went over the wire; the missing-config
  and unreachable-orc.ai startups, both serving the chat with a log line; and one that a model turn
  which calls a ticket tool and `ask_user` in the same turn projects as the transcript says it should.

## Plan

_Agents append their results here as they work._

---

# coder - 101916650cb7

## Drive the mailbox from a conversation — done

The mailbox now speaks to orc.ai's operator endpoint over MCP: ticket tools are discovered from the endpoint itself, routed through the turn exactly like timer calls, answered in prose, guarded locally, and never retried. Nothing is committed; the tree is left dirty for the next agent.

### What was built

**`internal/orcai`** (new) — the MCP client:
- `CheckConfig` / `loadToken`: `orcai.token_file` must exist, be mode **0600**, and hold a non-empty token; each refusal names the file and the mode seen. A malformed `orcai.base_url` names the key.
- `Connect`: `initialize` → `notifications/initialized` → paged `tools/list` → catalog reads via the endpoint's own `projects` and `agents` commands. An endpoint that lists neither catalog command is refused as an orc.ai — the guardrails run on what those two read.
- `Call`: refuses unknown command names, unknown projects, and unknown agents-for-a-known-project **locally**, with the real choices listed and "Nothing was sent to orc.ai" said; sends exactly one `tools/call` otherwise. Tool errors, JSON-RPC errors, HTTP failures (with HTML flattened to the page's words) and timeouts all arrive as prose that ends with "The call was made once and is not retried — tell the person what failed instead of sending it again." No retry path exists anywhere in the transport.
- `render.go`: structured facts or text become human sentences; `complete` leads with its verdict (`Merged.` / `Not merged: the project's checks stopped it — …`); raw JSON and non-text blocks never reach the conversation.
- `RefreshIfStale` re-reads the catalog on a freshness window (default 10 min), keeps the last-good names on failure with one warning, and refreshes run at most once per turn start.

**Config** (`internal/config`): `orcai.base_url` / `orcai.token_file` keys; an `orcai.token` key is refused before decode — "orcai.token is a token in the clear… put the token in a file only its owner can read (mode 0600)…" — whatever its value or quoting.

**Model** (`internal/model`): `SetExtraTurnTools(getter)`; turns declare the stable five first, then the endpoint's commands in order (byte-identical between turns, byte-identical to an unwired build when cleared); the compaction `Chat` entry point never sees extras.

**Server** (`internal/server`): `resolveTimerCalls` generalized to `resolveToolCalls` behind a `TicketRunner` interface — `ask_user` still outranks everything, timer and ticket calls may run in one batch, one shared four-round budget with kind-aware warnings, results handed to the model as tool messages and stored as assistant/app log entries (`command: prose`) between the person's message and the answer. Wired through the waited, streamed, and event-triggered paths, with a catalog refresh at each turn start.

**Startup** (`main.go`): exactly one line — not configured / could not be put to use (chat starts anyway) / N ticket tools offered with the endpoint's projects. A token-file mistake is refused before the listener opens.

**Docs**: README gains a "Tickets (orc.ai)" section plus the `orcai` keys in the config sample and the token-handling paragraph; `deploy/container-config.yaml` documents the keys as deliberately empty in the image; the documented stripped-binary size was corrected to what the Dockerfile's build line now produces.

### Tests added (all passing, uncached `go test ./...` green; `gofmt`/`go vet` clean)
- `internal/orcai/orcai_test.go` — stub MCP endpoint: handshake order + bearer header, tool list order and schema passthrough, catalog refusal, `CheckConfig` matrix, prose for every command incl. both `complete` verdicts, unknown-project and unknown-agent refusals **proving zero tools/call requests**, error/RPC/HTTP-500/timeout paths each counted at exactly one attempt, catalog refresh success and stale-catalog-on-failure, SSE responses, empty/non-text results.
- `internal/server/tickets_test.go` — ticket turn answers after the result and stores prose (no JSON) in the right order; `ask_user`+ticket mixed reply makes the offer, runs nothing, warns, and the answered conversation projects as exactly one well-formed `ask_user` round with no `task_create` trace; timer+ticket batch runs both; unwired server stores the name as unknown text; shared round cap names both kinds; streamed path runs the call and buffers the prose; refresh once per turn.
- `startup_orcai_test.go` — unset base_url, unreachable endpoint (chat serves, token never leaks into the log), reachable endpoint (handshake performed, tool count and projects logged), and the 0644 token file refused at `serve`.
- `internal/model/extra_tools_test.go` — extras follow the five, byte-stable across turns, cleared equals unwired, `Chat` unaffected.
- `internal/config/orcai_test.go` — keys arrive, unconfigured default, `orcai.token` refused in every shape, unknown orcai keys named.

### Deliberately not done
Source event posting, source conversations, and offers-ladder behaviour were left untouched, per the ticket.

---

# review - 1a6c033dc85f

## Review: drive-the-mailbox-from-a-conversation-792f60af

**Verdict: I would take this as it stands.** All eight acceptance criteria are met and verified by running; what I found is four small nits and two observations, none in the way. One review constraint to state up front: the worktree's gitdir is dangling (`/repo.git` is a stray file, the real store path does not exist in this container), so there is no diff against a base branch. I reviewed by the mtime-marked file set — everything newer than `go.mod` — plus full reads, and I could verify internal consistency but not, for one file, exactly which lines this run changed (noted under scope).

### Acceptance criteria, one at a time

1. **Config keys, 0600, in-clear refusal, documented.** `orcai.base_url`/`orcai.token_file` in `internal/config/config.go` (`OrcAI`, `merge`); `clearTokenKeyError` refuses an `orcai.token` key before decode, in every shape — `internal/config/orcai_test.go` proves plain, quoted, empty, null, and beside the good keys. `CheckConfig`/`loadToken` refuse a missing, group/world-readable (naming the mode seen), or empty token file. Both keys are in the README's config sample and in `deploy/container-config.yaml` documented as deliberately empty. The repo's own committed `config.yaml` is untouched — no secret in the tree. ✔
2. **No orc.ai / unreachable orc.ai: chat starts, tools absent, one line.** `main.go` serve(): unset → one "not configured" line; `Connect` failure → one "could not be put to use: <reason>" line; chat serves either way. `startup_orcai_test.go` drives all three through real `serve` calls and asserts `/health` answers, exactly one line, and that the token never appears in the log. A token-file mistake is refused before the listener opens (the fourth test). ✔
3. **One tool per command, named the endpoint's way.** `fetchAll` passes `tools/list` entries through — name, description, raw `inputSchema` — sorted for prompt-cache stability; nothing is invented, and an endpoint without the two catalog commands is refused as an orc.ai. The handshake order, schema passthrough, and refusal are tested (`TestConnectHandshakeAndCatalog`, `TestConnectRefusesEndpointWithoutCatalogCommands`). ✔
4. **Unknown project / unknown agent refused locally, real choices named; catalog from the endpoint, refreshable, never hard-coded.** `Client.Call` checks name, then `project`, then `agent`-for-known-`project` against the local catalog before building any request; refusals list the real choices and say "Nothing was sent to orc.ai". The tests prove zero `tools/call` requests via the stub's counter. `RefreshIfStale` re-reads on a 10-minute window, keeps last-good names on failure with one warning line. No project or agent name appears in production code (grep: only doc-comment examples). ✔
5. **Prose, not JSON; `complete` leads with merged-or-stopped.** `render.go` turns `structuredContent` into sentences and names non-text blocks instead of dumping them; the verdict switch leads `complete` both ways, and both verdicts are tested to the exact sentence. The stored log line is the same prose (`ticketCallResult`), and a test asserts no `{` survives into it. ✔
6. **Routed by shape like `set_timer`/`ask_user`.** `resolveTimerCalls` generalized to `resolveToolCalls` in `timers.go`: offer outranks both kinds, a mixed batch is all-runnable-or-unrun, one shared four-round budget with kind-aware warnings, wired through waited (`server.go`), streamed (`stream.go`), and event-triggered (`events.go`) paths, catalog refresh once per turn start on all three. `tickets_test.go` covers all of it — including the criterion's specific case: a `task_create`+`ask_user` reply makes the offer, runs nothing, warns by name, and the answered conversation projects as exactly one `ask_user` round with no `task_create` trace. ✔
7. **Failed write reported with orc.ai's reason, never retried.** Exactly one `post` attempt; no retry path exists. Error-result, JSON-RPC-error, HTTP-500 (HTML flattened to the page's words), and timeout paths each assert `callsMade == 1`, and the prose carries the reason plus the instruction not to send it again. ✔
8. **No source events, no source conversations, no offers-ladder work.** `internal/sources`, `internal/delivery`, `transcript`, and `web/` are untouched by the mtimed file set. ✔

### Does it build, do the tests say what they claim

- `go build ./...`, `go vet ./...`, `gofmt -l .` — all clean.
- Full uncached `go test -count=1 ./...` — all 16 packages pass.
- I ran the new tests verbosely and they exist and run under the names claimed: 16 in `internal/orcai`, 7 in `internal/server/tickets_test.go`, 4 in `startup_orcai_test.go`, 2 in `extra_tools_test.go`, 4 in `config/orcai_test.go`. The refusal tests genuinely assert *zero wire traffic*, not just prose shape. (`-race` is unavailable in this container — cgo off — so the concurrency claim rests on reading: the catalog maps are replaced whole under the mutex and readers only hold old snapshots, which is sound.)
- The binary-size correction is honest and I verified it independently: I rebuilt the shipped binary in /tmp with the Dockerfile's exact build line and got **8,978,592 bytes, byte-for-byte the README's figure**; `TestReadMeStatesTheSizeOfWhatTheImageShips` actually executes here (linux/amd64, toolchain matches `go.mod`) rather than skipping. `check.sh` needs a live router and cannot run in this container; it is unrelated to this ticket's surface.

### Scope

Touched beyond the named feature: `main_test.go`, `auth_login_test.go`, `push_smoke_test.go` — mechanical `newMux` signature adaptation (the trailing `nil` tickets arg), appropriate. `dockerfile_test.go` and the README size figure — the un-diffable pair; the current state is correct (measured above), and since a green suite *requires* the README to match what this tree's binary measures, some size edit was legitimate fallout; I simply cannot show which lines moved. `deploy/container-config.yaml` documents the new keys — asked for. Nothing else drifted.

### Nits, in fix-first order

1. **`internal/server/timers.go:392`** — comment says "Unreachable through allTimerCalls"; that function was renamed to `allServerCalls` by this very change and the name now exists nowhere. Point the comment at the name that exists.
2. **`internal/orcai/orcai.go`, `failure()` and `reasonOf()`** — `reason[:maxReasonBytes]` slices by bytes and can split a UTF-8 rune at the cap, ending a refusal line with garbage. Truncate to a rune boundary (`strings.ToValidUTF8` or back off to the last `utf8.DecodeLastRune` start).
3. **`internal/orcai/orcai.go`, `Call`** — `stringArg` validates the *trimmed* value but the `tools/call` sends the `arguments` map unmodified: `{"project":" orc.man "}` passes the guardrail and reaches orc.ai with the padding. Normalize the value in the map (or check against the raw) so what was checked is what is sent.
4. **`internal/orcai/orcai_test.go`** — the stub's `slow` field is read in `serve` but no test ever sets it; either use it (a cleaner timeout test) or drop it.

### Observations (decisions, not defects)

- **Startup waits on the endpoint before the listener opens.** `Connect` runs before `net.Listen` with the 15 s per-request default: a blackholed address delays first serve ~15 s, and a live-but-slow endpoint delays it by the full handshake + list + one `agents` read per project (each ≤15 s). The criterion's letter holds — chat starts — but a "start now, connect lazily/with a shorter startup budget" is worth weighing against the current shape. Same family: a turn whose catalog is stale pays the refresh synchronously once per window.
- **An orc.ai with zero projects cannot be driven at all.** `readNames` treats an empty `projects` read as a failed read, so `Connect` refuses and no ticket tools — including `task_create` — are offered to a caller whose mailbox is empty. The comment says this is deliberate (a silently empty catalog would refuse every real name), and it is defensible, but it means the first ticket of a new project can never come from a phone. Worth an explicit yes from the next pair of eyes.

### Style

This reads like the rest of the codebase, which is the hardest thing to get right and it got it: package and function comments carry the *why* in the house's long-prose register, the refusal and warning sentences are shaped like the timer tools' sentences, naming/wiring (`TicketRunner` beside `Timers`, the typed-nil-checked interface, the `CheckConfig`-before-listener pattern) mirrors `delivery.CheckAttempts` and `compact.NewStrategy` precedent. The `resolveToolCalls` doc still carries the pre-rename "resolveTimerCalls answers…" opener replaced in place with the generalized text — reads fine.

Nothing in the tree was changed by this review; build artifacts went to /tmp only.

---

## Completed by the operator at f67b823

Taken by review 1a6c033dc85f, and then committed on its branch and merged by the operator, because
git is unreachable in the container that did the work - the same reason the last three merges came
this way. Gate on the merged tree, on the host: `scripts/check` rc 0, every package ok, including the
new `internal/orcai`.

The four nits the review named are open and go to a follow-up, not into this commit: the stale
`allTimerCalls` name in a comment (timers.go:392), `failure()`/`reasonOf()` slicing a refusal's
reason by bytes where a rune may split, `Call` checking the trimmed argument and sending the padded
one, and the stub's unused `slow` field.

Two of the review's observations need a decision from a person rather than a fix:

- **`Connect` runs before the listener opens**, on the 15s per-request default, so a blackholed
  endpoint delays first serve by up to 15s and a slow one by the handshake plus one catalog read per
  project. The criterion holds - the chat starts - but "start now, connect lazily" may be the better
  shape.
- **An orc.ai with no projects offers nothing at all**, `task_create` included, because an empty
  project read counts as a failed read. Defensible, and it means the first ticket of a new project
  can never come from a phone.
