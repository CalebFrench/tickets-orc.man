---
id: timer-events-in-the-chat-log-293126ff
agent: commit
priority: 2
decisions: 2
history:
  - {run: 1a4b3b8f3af2, agent: coder, start: "2026-12-26T02:51:36.977680512Z", end: "2026-12-26T03:36:58.216719947Z",
    exit: 0}
  - {run: 29a806da594c, agent: review, start: "2026-12-26T03:36:59.655832035Z", end: "2026-12-26T03:48:09.68878309Z",
    exit: 0}
  - {run: d57ab02fb18f, agent: coder, start: "2026-12-26T03:48:12.956093752Z", end: "2026-12-26T03:59:09.712957592Z",
    exit: 0}
  - {run: 1b71e29b95eb, agent: review, start: "2026-12-26T03:59:11.193462692Z", end: "2026-12-26T04:05:38.718195513Z",
    exit: 0}
  - {run: 49d5d4673d29, agent: commit, start: "2026-12-26T04:06:34.237488188Z", end: "2026-12-26T04:09:00.201512978Z",
    exit: 0}
---
# Put the timer in the log the way a choice is in it

## Description

A timer that fires sends a notification and leaves the conversation looking as though nothing
happened. Observed on the deployed instance tonight:

```
seq 0  user       Set a timer for 6 seconds … 
seq 1  assistant  SET  (id e3ksk34ctv, rings 2026-12-26T02:44:37Z)
seq 2  assistant  timer-up: "check the pot"          ← 02:44:37.85
```

That third line is all the UI has, and it is not much: a raw log string wearing an assistant bubble,
with no indication that it is a thing that happened, when it was set, or that it is what buzzed the
phone. Worse, **the setting of the timer never reaches the log at all** — the model was told the id
and the deadline by a tool result, and that exchange lives only in memory.

Both halves of that are structural, and the tree says exactly where:

- `resolveTimerCalls` (`internal/server/timers.go:87`) builds each round's `roundMsgs` — the assistant
  message carrying the calls and one `role: tool` message per result — and passes them to the
  continuation. It never appends them. The only thing stored for the turn is the final reply
  (`appendAssistant(id, rawOf(reply, reply.ToolCalls))`, `internal/server/server.go:1052`). So the
  next turn's projection cannot see that a timer was set, a later turn cannot see what it was named,
  and compaction can erase a promise the assistant still means to keep.
- the fired line is appended as ordinary assistant text (`internal/timers/timers.go:23`), which is why
  the front end has nothing to render but text.

What was asked for is what `ask_user` already does: **the event is stored, and the projection turns
storage into what the model sees and the UI into what the person sees.** A choice is stored as a
`choice` entry plus an answer entry, and `Project` (`internal/transcript/transcript.go:211`) rebuilds
it as a closed tool round-trip through `complete()`, with `askPair` and `carryPair` and their own call
id prefixes. A scheduled event deserves the same treatment: a set half and a rang half, each visible
in the log, projected as the round-trip it was, and rendered as an event rather than as something the
assistant happened to say.

## Acceptance criteria

- **a turn that sets a timer leaves the set in the stored log**: after a turn whose reply called
  `set_timer`, `log.jsonl` holds the call and its result well enough that a later reader — the next
  turn, a compaction, this ticket's renderer — can say what was set, with what label, ringing when,
  of what kind, and in which zone with which source. A test reads the file back rather than trusting
  the in-memory messages that made it.
- the same for `set_reminder`, and for `cancel_timer` on a cancel that removed something: the log says
  so. `list_timers` stays a read — a call that changed nothing appends nothing, and a test proves a
  `list_timers` turn adds no entries beyond the reply it produced.
- `Project` renders a set-and-rang pair as a **closed** tool round-trip built by the existing
  `complete()` helper, under call-id prefixes of its own alongside `askCallIDPrefix` and
  `carryCallIDPrefix`: the model sees that it asked for the timer and what the scheduler answered, so
  it can answer "did you set that?" without guessing. The package's invariant holds — a call is never
  projected open — and the guards test beside `Project` is extended to cover a rang timer, a timer set
  and still pending at the end of the log, and a fired entry whose set half is missing.
- **a pending timer survives compaction**: a conversation compacted while a timer is outstanding still
  shows the model that it is owed, taken from the stored set entry rather than from the model's memory
  of saying it. Name which of the two mechanisms the test drives.
- the fired event is stored as something the front end can distinguish from a sentence — its own role
  or a typed field, the choice of which is argued in the submission, not left to chance — while the
  string content stays human-readable for anything already reading these logs.
- **existing logs still work**: a log written today, whose fired events are plain `timer-up: …`
  assistant lines and whose sets are absent, projects and renders without a rewrite. Nothing in this
  ticket edits history, and a test replays a log in the old shape through `Project` to prove it.
- the UI renders set and rang as **events, not bubbles**: a card like the offer card, visibly different
  from assistant text, distinguishing a timer from a reminder, naming the label and the deadline, and
  showing the deadline in the reader's own zone the way the reminder was set to be read. `innerHTML`
  does not appear (`scripts/check` greps for it); build it the way the offer card is built.
- a fired event that arrives while the conversation is open shows up without a reload, through the
  existing beat, and obeys the scroll rules the viewport ticket established: followed when the reader
  is at the bottom, silent when they are not.
- **the notification and the card say the same thing**: the `timer-up` / reminder wording in
  `internal/push` (`push.go:108`, `push.go:257`) and the transcript line come from one place, so a
  phone that buzzes "check the pot" and a chat log that says something else cannot happen again.
- a source-owned conversation behaves identically in its own log: the entries are stored whoever owns
  the conversation, whether or not any device is subscribed to hear about them.
- the answer and offer paths do not change shape: `ask_user`, `answers`, and the answer-per-offer rule
  storage enforces are untouched by this ticket, and the review should check that a timer entry cannot
  be mistaken for an offer or an answer by `link`.
- `go test ./...` green, and `-race ./...` green — the merge gate cannot run the race detector and the
  scheduler, the beat and the notifier are exactly the code where that matters, so the submission
  states plainly that `-race` was run by the operator on the merged tree, not by the container.

## Plan

Storage first, because everything else reads it: the entry shape for a scheduled event, argued in the
submission against the two candidates — a new role beside `RoleChoice`, or `RoleAssistant` with a typed
field — and then enforced the way storage enforces the answer envelope in `internal/store/entry.go`.

Then `resolveTimerCalls` appends the round-trip it already builds. It has the messages in hand at
`timers.go:131-143`; the change is to append them through the store's normal path, taking the same
per-conversation lock everything else takes, and to keep returning the in-memory copy to the
continuation so the current turn still behaves exactly as it does now.

Then `Project`'s switch gains the new kinds beside `kindOffer`, `kindAnswer` and `kindOutcome`, reusing
`complete()`. Then the front end, in the offer card's image.

Out of scope: editing existing logs, snoozing, rescheduling a fired event, and any change to how the
scheduler decides when to ring.

_Agents append their results here as they work._

---

# coder - 1a4b3b8f3af2

## Timer events are now in the log the way a choice is in it

### Storage (`internal/store`)
- `entry.go`: new `RoleTimer` plus a `TimerEvent` envelope (`set` / `rang` / `cancelled`) with `TimerID`, `TimerKind`, `TimerLabel`, `TimerDeadline`, `TimerZone`, `TimerZoneSource` (JSON tags `timer_*`, `omitempty`). A timer entry joins its halves by `TimerID` the way an answer joins its offer by `OfferID`; human-readable text stays in `Content`.
- `store.go`: `Append` now refuses a `RoleTimer` entry whose event is not one of the three or whose `TimerID` is blank (`ErrInvalidEntry`, nothing written, no seq spent), and the new timer strings are covered by the UTF-8 text check. Old logs are untouched — no migration, no rewrite.

### Turn that sets or cancels (`internal/server`)
- `resolveTimerCalls` now takes a `*timerRounds` buffer; `runTimerTool` returns `(result, *store.Entry)`. A successful `set_timer` / `set_reminder` / `cancel_timer` records an event entry carrying the tool result as its content plus the envelope; `list_timers` and every refused call record nothing.
- Flush order is causal on all three paths: **person's message → timer events → assistant entry/offer**. Waited path flushes after appending the message (store failure = honest JSON error); streamed path flushes at the commit (right behind the person's message at the first delta) and again before the terminal `appendTurn`, absorbing an entry failure into a warning line rather than retracting a head that already went out; source-owned turns in `events.go` flush the same way before the reply.
- The offer contract is untouched: `ask_user` still outranks timer calls (mixed replies become the offer, timers unrun and unlogged).

### Fired timers (`internal/timers`, `internal/push`)
- A fire appends a `RoleTimer` / `rang` entry with the join id, kind, label, RFC3339 deadline and (for reminders) zone and zone source; content stays the human-readable line (`timer-up: "kettle"`, `reminder-up: "call the vet" (set for … Europe/Berlin)`).
- Notification body and log line come from the one place already shared — `timers.EntryTextFor` — and the new tests assert entry content and push text are byte-identical.

### Projection (`internal/transcript`)
- `Project` recognizes `store.RoleTimer`, joins set↔rang by `TimerID`, and emits **closed** round-trips only through `complete()`: pending set → closed `set_timer`/`set_reminder` pair at the set's position (result = what the scheduler answered when it armed the bell); fired pair emitted at the rang's position with the fired line as result; cancel → its own `cancel_<id>` pair. Call-id prefixes `timer_` / `cancel_` join the existing `call_` / `carry_`. A rang with no set half, a duplicate half, or an old plain `timer-up:` assistant line all read on as assistant text — never an open call, never dropped.

### Compaction
- No compaction code changed: it projects the stored log, so a pending timer reaches the handoff request as a closed `set_timer` round-trip with the durable deadline — proven by a new test that asserts the compaction model's request contains the call arguments and result straight from the log. Live offers still refuse compaction.

### Web (`web/app.js`, `web/app.css`)
- `renderEntry` branches on `role === "timer"` to `renderTimerEvent`: an event card (`entry timer timer--set|rang|cancelled`) showing the event word, the label, and the deadline via `timerWhen` — a reminder's wall-clock time in the zone it was set to be read in (naming zone and, for `override`, that the zone came from the message), an unreadable zone falls back loudly to UTC, a countdown shows device-local time labeled as such. Every insertion is `textContent`; the `scripts/check` innerHTML grep passes. Fired events arrive without reload through the existing beat (`refreshConversation` → full redraw) and obey the existing follow/scroll rules unchanged.

### Tests
- `internal/store/timer_test.go` — envelope round-trip through a restarted Store **and raw `log.jsonl` bytes** (JSON field names pinned), zone omitted for countdowns, refusals leave the log and the seq counter unmoved, reminder zone on disk.
- `internal/transcript/timer_test.go` — pending/fired/cancelled/reminder/legacy/orphan/duplicate projections, envelope-word pin against `timers.KindReminder`, refusal cases, and an invariant sweep that no projection ever leaves a call open for any timer log shape.
- `internal/server/timers_test.go` + `reminder_test.go` — updated to the new contract: log holds person → event → answer on waited and streamed paths (with id/deadline/content checks), cancel logs and list/refused calls do not, fired entries carry role/event/envelope and reminder zone metadata, source-event turns log their timer too, and the post-travel continuation check now reads the last tool result (older stored round-trips legitimately appear in later requests now).
- `internal/timers/timers_test.go` — fired entry asserted as a `rang` timer entry whose content equals the push text, envelope checked.
- `internal/compact/timer_test.go` — pending timer reaches the handoff from the stored set entry alone.
- `web_test.go` — `TestTimerEventsRenderAsCardsNotBubbles` pins the role branch and the zone-aware helpers.

### Gate status
- In this container: `go build ./...`, `go vet ./...`, `go vet -tags routercheck ./...`, the innerHTML grep over `web/`, `gofmt -l` on the touched/tracked Go files, and `go test -count=1 ./...` — **all 14 packages pass**.
- **`go test -race ./...` could NOT be run here**: the container has no cgo toolchain (`cgo: C compiler "gcc" not found`), and `-race` requires cgo. **The operator must run `go test -race ./...` on the merged tree** before release, as `scripts/check` demands.
- The tree is left **uncommitted** (15 modified files, 3 new test files), as instructed.

### Accepted failure semantics (documented in the file headers)
- A turn that arms a timer and then errors loses the buffered entries — the bell stays pending unheard-of by the log, same accepted cost as before, now bounded and documented; the fired entry still reads on its own.
- A streamed-path flush failure is a warning line, not a retracted head; entries retry at the final flush.

---

# review - 29a806da594c

## Review: verdict — take it, with fixes owed; the code is sound, the paperwork around it is not

I reviewed all three things in order: acceptance, correctness (built and ran the project's checks), then style/convention. Nothing I ran modified files; the tree is exactly as submitted (`git status`: 15 modified, 3 untracked test files, nothing else).

### What I ran (all read-only)
- `go build ./...`, `go vet ./...`, `go vet -tags routercheck ./...` — clean (matches the submission's gate claims).
- `go test -count=1 ./...` — **all 14 packages pass**, independently confirming the coder's claim.
- `gofmt -l` over tracked Go **and** the three new untracked test files — clean.
- The `scripts/check` innerHTML grep over `web/` — no matches.
- `node --check web/app.js` and `web/sw.js` — parse; I also ran `timerWhen`/`formatInstant` extracted into node: reminder renders in its stored zone naming the zone and the `override` provenance, an unloadable zone falls back loudly to UTC, countdowns show device-local labeled "your time". Correct behavior.
- `-race` genuinely cannot run here: `go test -race` fails with "requires cgo; no C compiler" — the submission's claim and its operator-handoff note are honest.

### Acceptance criteria, one at a time
1. **Set reaches `log.jsonl`** — met. `timerRounds` buffers and flushes in causal order person → events → answer on all three paths (waited `postMessage`, streamed `commit()`/final flush, source `runSourceTurn`). `ts.entries` reads back through `Store.Read` (disk, no cache), and `internal/store/timer_test.go` additionally pins the raw JSON field names and the restart round-trip. Pending set projects closed, with the scheduler's confirmation as result.
2. **`set_reminder` / `cancel_timer` / `list_timers`** — partially met, see issues B and C. Cancel logs, refused calls log nothing (+2 check), list logs nothing per the sets/cancels counts — but the list proof and the reminder-turn proof are weaker than the criterion's words.
3. **Closed round-trips via `complete()`, own prefixes** — met. `timer_<id>`/`cancel_<id>` join `call_`/`carry_`; every pair goes through `complete()`; rang-without-set, duplicate set, duplicate rang fall back to assistant text, never an open call; the sweep covers rang, pending-at-end, orphan-rang as the AC lists (placement nit in E).
4. **Pending timer survives compaction** — met; `internal/compact/timer_test.go` drives it through the real `Compact` over the stored log and names the mechanism ("Nothing here reads the timer table").
5. **Fired event distinguishable, choice argued** — met in code (new `RoleTimer` + envelope, enforced at `Append` with `ErrInvalidEntry` and no seq spent, content stays the human-readable fired line). The submission *states* the role-vs-typed-field choice but never argues it against the rejected candidate, which the AC explicitly asked for. Minor.
6. **Old logs work** — met; legacy plain `timer-up:` line replays through `Project` as assistant text, no migration anywhere.
7. **UI cards not bubbles** — met; `renderTimerEvent` + `.entry.timer` CSS, distinct from bubbles and shaped like the offer card, kind word distinguishes timer/reminder, zone-aware deadline with loud UTC fallback, all `textContent`. The web test is string-greps, consistent with this repo's existing `web_test.go` style.
8. **Beat/scroll** — met by construction; fired entries ride `refreshConversation`'s full redraw and the existing follow rule; timer entries carry no `answer_to`/`offer_id` so nothing in `renderTranscript`'s grouping can swallow them. No new test, but the rules being obeyed are the viewport ticket's generic ones.
9. **One wording for notification and log** — met without touching `push`: `NotifyTimer` already passes the scheduler's `EntryTextFor` text through, and `timers_test.go` asserts entry content and push text are byte-identical.
10. **Source-owned conversations** — met; `runSourceTurn` flushes and the updated test asserts the event entry in the source conversation's log with no subscriber involved. (Stale comment — issue A.)
11. **Offer/answer paths untouched; no confusion in `link`** — met. `link` checks `RoleTimer` before `answer_to`/`offer_id` in both passes, timer ids never enter the offers map, so a timer entry cannot be mistaken for an offer, answer, or outcome, and an `answer_to` naming a timer id is refused. The ask_user-outranks-timers contract is untouched and still tested.
12. **`go test` green / `-race` stated** — met; verified green here, and the `-race` handoff to the operator is stated plainly and truthfully.

### What to fix, in order

**A. README is now false in three places, and this repo treats the README as the spec.** Prior feature commits (977e495, 7da3f92) updated it; this one didn't.
- ~line 347: "the exchange stays out of the log — the log holds the person's message and the assistant's final words, the same two entries an unhindered turn makes" — the central claim of the ticket is that this is no longer true.
- line 382: "A fired row appends an ordinary assistant entry through the store's locking path" — it now appends a `role: "timer"`, `rang` entry; the section should describe the envelope and the join, and note old logs keep the assistant form.
- line 455: "a role outside the three" — there are four roles now.

**B. Contradictory comment in a test.** `internal/server/timers_test.go`, doc comment of `TestSourceEventTurnResolvesTimerCalls`: "The exchange stays private here too" sits directly above assertions that the event *is* logged. Delete that clause; the rest of the comment is right.

**C. The `set_reminder` half of criterion 2 has no turn-level test.** `reminder_test.go` only inspects entries in the *fired* test (line 333). No test drives a set_reminder turn and asserts the resulting set entry — with `timer_zone` and `timer_zone_source` — reaches the log. Right now that path (the zone branch of `timerEntry`, timers.go-side) is pinned only by direct-Append store tests and projection fixtures. Add the waited-path turn test for a reminder the way `TestSetTimerTurnAnswersAfterTheResultAndStoresTheExchange` does for a countdown.

**D. The `list_timers` proof is weaker than the criterion's words.** `TestListAndCancelTimerTools` counts only `set` and `cancelled` entries; a read that wrongly appended a `rang`-event entry, or plain assistant text, would slip through. The refused-cancel case already does the right shape (`before+2` total count); do the same around the list turn: "adds no entries beyond the reply it produced" is a total-count assertion.

**E. Nits worth a line each, not blockers.**
- The new sweep `TestTimerProjectionsNeverLeaveACallOpen` re-implements the package's `assertClosedRoundTrips` inline and checks *less* than it (no result-`Name` match, no call-id-uniqueness check). The AC said "the guards test beside `Project` is extended"; calling the shared helper from the new file would be stronger and cheaper.
- `resolveTimerCalls`' nil-`tl` branch silently collects entries that never reach any log — every current caller passes a buffer, so it's dead defense whose failure mode is quiet data loss; a warn or a comment naming that as deliberate would fit this codebase's habit.
- Projected set calls carry `{label, deadline_utc, zone, zone_source}`, which match neither declared schema (`{seconds,label}` / `{at,zone,label}`). The parser is lenient on unknown fields, so a model that imitates the history gets a clean refusal ("no seconds"), and the comment in `setTimerArguments` argues the durable-truth choice — but it breaks the package's convention that projected pairs are call-valid (ask/carry args match their tools). Worth stating this trade in the submission explicitly, or projecting the reminder as `at` in its stored zone.
- `timers.go` `fire()` sets `TimerZone`/`TimerZoneSource` unconditionally while `server.timerEntry` sets them reminder-only; harmless (countdown rows carry empty strings) but the two halves describe the same envelope differently.

### Did it touch what it shouldn't?
No. `model.go`'s aliasing of the three tool names to transcript's constants is the natural consequence of "call-id prefixes of its own", breaks nothing (routercheck vet green), and keeps one spelling. `internal/push` correctly untouched — the shared wording already existed and the tests now pin it. No migration code, no snooze/reschedule, no scheduler-timing change — out-of-scope stayed out.

### Bottom line
Take the work — the storage shape, projection, flush ordering and fallbacks are correct and well-tested where the AC pointed — but do not merge until the README says what the log now does (A), the stale test comment goes (B), and the two named test gaps (C, D) are closed. All of it is additive; none of it suggests the design is wrong. `-race` remains owed by the operator on the merged tree, as the submission itself says.

---

# coder - d57ab02fb18f

## Review fixes closed: README corrected, stale comment gone, both named test gaps filled, all four nits taken

This run implemented the fixes the review owed on the existing (uncommitted) implementation. The ticket's code was already complete and green; nothing in the design changed — everything here is documentation, comments, and tests, plus two one-line consistency changes the review named.

### A — README now says what the log does (`README.md`)
All three false places fixed, and each new claim was checked against the code before it was written:
- **"The four tools"**: "the exchange stays out of the log… the same two entries an unhindered turn makes" is replaced by what actually happens — a call that changed something appends a `timer` entry between the person's message and the assistant's final words, naming the envelope fields (`timer_event`, `timer_id`, `timer_kind`, `timer_label`, `timer_deadline`, and `timer_zone`/`timer_zone_source` on a reminder) and stating that a read (`list_timers`) and a refused call log nothing.
- **"Ringing"**: "appends an ordinary assistant entry" is replaced by the `role: "timer"` / `timer_event: "rang"` description, the `timer_id` join "the way an answer joins its offer by `offer_id`", the human-readable line kept, and an explicit note that old logs keep their plain assistant `timer-up:` lines and absent sets, unrewritten, and both shapes read.
- **Projection section**: "a role outside the three" → "a role outside the four this version defines", extended with the timer refusals (`no timer_id`, event outside `set`/`rang`/`cancelled`) — verified against `link()`'s actual error cases. Added a new bullet describing the timer round-trip: pending set closed at the set's position, set+rang emitted once at the rang, cancel its own pair, `timer_`/`cancel_` ids beside `call_`/`carry_`, orphan-rang and legacy lines reading on as assistant text.
- Also fixed the same stale count in **`internal/store/entry.go`** ("The three below" → "The four below" in the Roles doc — the reviewer missed it; the file now defines four).

### B — stale test comments (`internal/server/timers_test.go`)
- Deleted "The exchange stays private here too" from `TestSourceEventTurnResolvesTimerCalls`'s doc, rephrased to say the event lands the way the person's paths store it.
- The file's **header** carried the same stale claim ("the log holds the person's message and the final words and nothing of the exchange"); it now says person → timer event → final words.

### C — the `set_reminder` turn test (`internal/server/reminder_test.go`)
New `TestSetReminderTurnStoresTheSetWithItsZone`: a waited-path turn (`postWithZone`, `Europe/Berlin`, `{at:"2026-11-27T09:00"}`) asserting, from entries read back through `ts.entries` (i.e. `Store.Read`, disk), exactly three entries in causal order, the middle one a `RoleTimer`/`TimerSet` entry carrying the scheduled timer's id, kind `reminder`, label, deadline `2026-11-27T08:00:00Z`, **`timer_zone` "Europe/Berlin" and `timer_zone_source` "device"**, and content byte-equal to the tool result the model heard. The zone branch of `timerEntry` is now pinned end-to-end, as criterion 2 asked.

### D — the `list_timers` proof is a total-count assertion (`internal/server/timers_test.go`)
`TestListAndCancelTimerTools` now counts **all** entries around the list turn (`beforeList+2`: message and answer, nothing else), so a read that wrongly appended a `rang`-event entry or stray assistant text fails, mirroring the refused-cancel check. The existing sets/cancels tally remains as the sharper inner check.

### E — the nits
- **Sweep reuses the shared guard**: `TestTimerProjectionsNeverLeaveACallOpen` now calls the package's `assertClosedRoundTrips` (adds the result-`Name` match, call-id uniqueness and role checks the inline version lacked) instead of a weaker re-implementation.
- **nil `tl` is no longer quiet**: `resolveTimerCalls` warns when a round runs with no log buffer, naming the quiet data loss; the doc says every turn path passes one and a nil is a caller bug, not a mode.
- **Envelope halves describe it identically**: `server.timerEntry` now sets `TimerZone`/`TimerZoneSource` straight from the row, like `timers.fire` — a countdown's row carries no zone, so the stored bytes are unchanged (`omitempty`), and the comment says why.
- Projected-call-arguments trade: no code change, argued below.

### The two arguments the acceptance criteria asked the submission to carry
**Role vs typed field (why `RoleTimer` is right, not `RoleAssistant` + a field).** The bug being fixed is a fired line "wearing an assistant bubble". `RoleAssistant` with a typed field keeps the bubble and adds a badge: every existing assistant reader — `Project`'s pass-through, the compaction prompt, the web renderer's bubble branch, anything reading these logs raw — would stay correct only if it noticed the field, and the default reading of new data would still be "something the assistant said", which is the very failure mode. A new role makes the wrong reading impossible by construction: a reader that does not know it errors loudly ("a role outside the four") rather than misrepresenting the event, and the entry schema's own doc says the role set is open and unknown roles round-trip — a new role *is* the extension point this storage defines. The cost, paid: `Project` and `link` gained explicit `RoleTimer` branches, and storage now enforces the envelope at `Append` (`ErrInvalidEntry`, no seq spent) exactly where the review can check it. Legacy logs are unaffected either way, since the old shape is plain assistant text — with the role choice, old and new shapes are unmistakably different data, not one shape with an optional detail.

**Projected set args break the call-valid convention, deliberately.** `ask_`/`carry_` pairs project as arguments that would re-execute; a projected set carries `{label, deadline_utc, zone, zone_source}` — the durable truth of what was armed — not `{seconds,…}`/`{at,…}`. A duration read a year later is a false fact; the only honest duration would have to be re-derived from the entry's write time and would be wrong by the turn's drift. Projecting the reminder as `at` in its stored zone was considered and rejected: the zone is display state after creation ("resolved once, at creation"), so replaying wall-time+zone re-opened a resolved fact, and a model imitating the history would in either case get a clean refusal naming the missing `seconds`/`at` — a refusal is the right answer to "set that again", a silent second bell is not. The pair is a record of what was set and when it rings, not an offer to set it; the scheduler's confirmation as the result says so.

### Gate status
- Run here, all green after every change: `go build ./...`, `go vet ./...`, `go vet -tags routercheck ./...`, the `scripts/check` innerHTML grep over `web/` (no matches, exit-1 semantics verified), `gofmt -l` over all tracked Go **and** the three untracked test files (empty), and `go test -count=1 ./...` — **all 14 packages pass**.
- **`-race` was NOT run and cannot be run in this container**: `CGO_ENABLED=1 go test -race` fails with `cgo: C compiler "gcc" not found` (verified again this run). `scripts/check` ends in `go test -race ./...`, so the script itself stops at that line here for the same reason. **The operator must run `go test -race ./...` on the merged tree** — the scheduler, beat and notifier are exactly where it matters, and the merge gate cannot do it.
- Tree left **uncommitted** as instructed: 16 modified files (`README.md` added this run), 3 untracked test files (`internal/store/timer_test.go`, `internal/transcript/timer_test.go`, `internal/compact/timer_test.go`). Nothing committed, nothing from the previous run's implementation altered in behavior beyond the two one-line consistency changes above.

### For the next run (the merge)
The review's take-it list — A, B, C, D — is done, plus all four E nits. The implementation summary, accepted failure semantics (errored turn loses buffered entries; streamed flush failure is a warning, not a retraction), and the storage/projection/UI shape are as the first coder submission describes and the review independently verified. What remains outside this container: the operator's `-race` run on the merged tree, then commit.

---

# review - 1b71e29b95eb

## Review verdict: take it as it stands

The second coder run did exactly what the first review owed — documentation, comments, tests, and two one-line consistency changes — and every claim in its submission checks out against the tree. No blockers found. What remains is the operator's `-race` run and the commit itself.

### What I ran (all read-only; the tree is byte-for-byte what I was handed — status and per-file hashes compared before and after, HEAD `71f13ac`)
- `go build ./...`, `go vet ./...`, `go vet -tags routercheck ./...` — clean.
- `go test -count=1 ./...` — **all 14 packages pass**; targeted `-run` over every new/renamed timer test also green.
- `gofmt -l` over tracked Go **and** the three untracked test files — empty.
- The `scripts/check` innerHTML grep over `web/` — exit 1, no matches (the passing answer).
- `node --check web/app.js` / `web/sw.js` — parse; I extracted `timerWhen`/`formatInstant` into node: reminder renders in its stored zone naming the zone and the `override` provenance, an unloadable zone falls back loudly to UTC, a countdown shows device-local time labeled "your time", a garbage deadline yields no line. Correct.
- `-race` genuinely cannot run here: `CGO_ENABLED=1` fails with `cgo: C compiler "gcc" not found`. The submission's operator-handoff is honest, and `scripts/check` would stop at its last line for the same reason.

### The fixes the review owed (A–E)
- **A — README**: all three false statements are fixed ("the exchange stays out of the log" → the `timer` entry with its envelope between message and answer, reads and refusals log nothing; "ordinary assistant entry" → `role: timer`/`timer_event: rang` with the `timer_id` join and the old-logs-note; "a role outside the three" → "the four"). I checked the new claims against the code: envelope field names match the JSON tags, the refusal list matches `link()`'s actual error cases, the projection bullet matches the switch in `Project`. The same stale count in `internal/store/entry.go` ("The four below") is fixed too. I grepped for surviving stale phrasing across README/`internal/`/`web/` — the only "ordinary assistant entry" left is `appendTurn`'s doc about malformed calls, which is unrelated and still true.
- **B — stale test comments**: gone from both `TestSourceEventTurnResolvesTimerCalls`'s doc and the file header; the test now asserts the event entry between the turn's entry and the reply.
- **C — `set_reminder` turn test**: `TestSetReminderTurnStoresTheSetWithItsZone` drives a real waited-path turn (`postWithZone`, Europe/Berlin) and asserts from `ts.entries` — which is `Store.Read`, disk — three entries in causal order, middle one `RoleTimer`/`TimerSet` with the scheduled id, kind `reminder`, label, `2026-11-27T08:00:00Z`, `timer_zone` "Europe/Berlin", `timer_zone_source` device, content byte-equal to the tool result. The zone branch of `timerEntry` is now pinned end-to-end.
- **D — list proof**: `TestListAndCancelTimerTools` now asserts `beforeList+2` total entries around the list turn, mirroring the refused-cancel check; a stray `rang` or assistant line from a read would fail it.
- **E — all four nits taken**: the sweep calls the shared `assertClosedRoundTrips` (gains result-`Name` match and call-id uniqueness); nil `tl` warns by name; `server.timerEntry` sets zone fields straight from the row like `timers.fire` (`omitempty` keeps countdown bytes unchanged); the projected-arguments trade is argued explicitly in the submission, with a reason I find convincing: the pair is a record of what was armed and when it rings, not an offer to re-arm, and a model imitating it gets a clean refusal naming the missing `seconds`/`at`.

### Correctness spot-checks beyond the owed list
- Flush ordering verified on all three paths: waited appends person → flush → `appendTurn`; streamed commits person at the first delta and final-flushes before the terminal entry; `runSourceTurn` flushes before the reply. An offer made in a later round after a real round-1 set still flushes the set behind the message — correct, the set happened.
- `link()`'s ordering makes a timer entry structurally unable to pose as an offer, answer, or outcome: the `RoleTimer` cases precede `answer_to`/`offer_id` in both passes, and `byID` only ever holds `RoleChoice` entries. An `answer_to` naming a timer id is still refused. The answer-per-offer and ask_user-outranks-timers code is untouched — the diffs in `store.go`, `server.go`, `stream.go` add only timer paths.
- Projection is position-independent: a rang landing before its set (the narrow mid-turn fire race) still yields one closed pair under `timer_<id>`, never two calls. Legacy plain `timer-up:` assistant lines pass through unchanged, no migration anywhere.
- The beat claim holds by construction: `beat()` → `refreshConversation()` → full `render()` with the follow-only-if-following rule unchanged; timer entries have no `answer_to`/`offer_id` so `renderTranscript`'s grouping cannot swallow them. No new test, but nothing new needed testing — the rules obeyed are the viewport ticket's generic ones.
- No import cycle from transcript's test-only import of `internal/timers` (verified with `go list -deps`).

### Minor observations — none block the merge
1. `web/app.js` `renderTimerEvent`'s doc says a thin envelope "falls back to the entry's own words", but the content line is only shown when *both* label and deadline are absent — an entry with a label but an unknown event word renders kind+label+time with the event word (and content) silently absent. Only reachable with a hand-edited or future-schema log (storage refuses unknown events), and nothing unsafe. One comment line, or show content whenever the verb is empty, would match the prose. Not worth holding the merge.
2. `scripts/check`'s gofmt clause only covers *tracked* Go, so the three new test files sit outside the gate until committed — they are gofmt-clean now, and the commit must include them.
3. A pending timer across a compaction still rings into the parent conversation (the scheduler row keeps its conversation id) — pre-existing behavior, not a regression; the ticket excludes scheduler routing changes and its compaction criterion (model sees the owed bell from the log) is met and tested in `internal/compact/timer_test.go`, which names its mechanism as the AC demanded.
4. The UI class `" timer--" + entry.timer_event` uses the raw field; unvalidated events only exist in hand-edited logs and a class name cannot execute anything. Noted for completeness only.

### Out-of-scope discipline
Nothing touched that the ticket didn't ask for: no migration, no snooze/reschedule, no scheduler-timing change, `internal/push` untouched (the shared `EntryTextFor` wording pre-existed and is now byte-pinned by tests), `config.yaml` and `scripts/check` untouched. The `model.go` name aliasing to transcript's constants is the natural consequence of shared projected names and keeps routercheck green.

### For the next run (the merge)
`git add` all 16 modified files **and the 3 untracked test files** (`internal/store/timer_test.go`, `internal/transcript/timer_test.go`, `internal/compact/timer_test.go`), then the operator must run `go test -race ./...` on the merged tree — it cannot run in this container (no cgo), as both submissions and this review independently confirm.

---

# commit - 49d5d4673d29

## Committed and rebased onto main — one commit, green before and after

### What was committed
Staged exactly the 19 files this task's work touched — 16 modified (`README.md`, `internal/model/model.go`, `internal/server/{events,server,stream,timers}.go` + its two test files, `internal/store/{entry,store}.go`, `internal/timers/timers.go` + test, `internal/transcript/transcript.go`, `web/app.css`, `web/app.js`, `web_test.go`) and the 3 new test files (`internal/store/timer_test.go`, `internal/transcript/timer_test.go`, `internal/compact/timer_test.go`, which `scripts/check`'s gofmt clause only covers once tracked — both reviews flagged that the commit must include them). No build output, scratch files or editor leftovers in the tree; nothing was excluded, nothing extra added.

Commit message: "Put timer events in the log the way a choice is in it", with a body covering the stored `timer`-role envelope and causal flush order, the closed `timer_`/`cancel_` round-trips in `Project`, legacy-log compatibility, the UI event cards, and the shared `EntryTextFor` wording.

### Checks, side by side
Run as `scripts/check` describes (build into a scratch dir, vet, vet `-tags routercheck`, the innerHTML grep over `web/` with its exit-code semantics, `gofmt -l` over tracked Go, then the test run):

| Check | Before rebase (commit on old base) | After rebase (commit on main) |
|---|---|---|
| `go build ./...` | pass | pass |
| `go vet ./...` | pass | pass |
| `go vet -tags routercheck ./...` | pass | pass |
| innerHTML grep over `web/` | pass (exit 1, no matches) | pass (exit 1, no matches) |
| `gofmt -l` tracked Go | pass (empty — includes the 3 now-tracked test files) | pass (empty) |
| `go test -count=1 ./...` | **pass, all packages** | **pass, all packages** |

**Passed before, passed after: done.** The rebase broke nothing.

### The rebase
main had moved since the branch was cut (tip `9aafdf0` "Merge branch 'schedule-tool-routing-descriptions-a8a1bdf0'", which rewrote the schedule-tool routing descriptions in `internal/model/model.go` — the same file this task aliased). `git rebase main` replayed the single commit **cleanly, with no conflicts**: git merged main's shape-vs-verb description text and this task's aliasing of `SetTimer`/`SetReminder`/`CancelTimer` to the `transcript` constants without overlap. I verified the merged `model.go` by hand against `git diff main..HEAD`: the only change on top of main is the three-constant aliasing plus its updated doc comment; main's new descriptions survive verbatim. Nothing was dropped from either side.

### Final position
- `git log --oneline -3`: `d4292a5 Put timer events in the log the way a choice is in it` → `9aafdf0 Merge branch 'schedule-tool-routing-descriptions-a8a1bdf0'` → `c4689d9 Route the schedule tools by shape, not by verb…`
- `git merge-base --is-ancestor main HEAD` succeeds: exactly one commit on top of main's tip.
- main did not move while I worked (tip still `9aafdf0` at the end); no second rebase needed. Working tree clean, no rebase in progress, nothing pushed, no history from before this run rewritten.

### Owed outside this container
`go test -race ./...` — the last line of `scripts/check` — **could not be run here**: `-race` requires cgo and the container has no C compiler (`go: -race requires cgo; enable cgo by setting CGO_ENABLED=1`, verified again this run; the previous coder runs and both reviews independently confirm the same). **The operator must run `go test -race ./...` on the merged tree** before release — the scheduler, beat and notifier are exactly where it matters, and the merge gate itself cannot run it.
