---
id: reminder-tool-3f07d1bc
agent: commit
priority: 3
depends-on:
  - timer-tool-and-scheduler-e60d711c
decisions: 2
history:
  - {run: 073ffd785ed5, agent: coder, start: "2026-12-26T01:05:02.782170684Z", end: "2026-12-26T02:06:53.961638728Z",
    exit: 0}
  - {run: 3ec43bfdeb4a, agent: review, start: "2026-12-26T02:06:55.386921239Z", end: "2026-12-26T02:15:31.696507821Z",
    exit: 0}
  - {run: 84d4124bfe8e, agent: coder, start: "2026-12-26T02:15:35.467628276Z", end: "2026-12-26T02:28:44.439136505Z",
    exit: 0}
  - {run: 830703a11dd7, agent: review, start: "2026-12-26T02:28:45.82530583Z", end: "2026-12-26T02:37:02.016813723Z",
    exit: 0}
  - {run: 5cb7ea3ca2d6, agent: commit, start: "2026-12-26T02:38:12.486746573Z", end: "2026-12-26T02:41:07.746137808Z",
    exit: 0}
---
# A reminder scheduled for a date and time

## Description

The same machinery as `timer-tool-and-scheduler-e60d711c`, with a deadline the person names instead
of a duration: "remind me on the 27th at 09:00 to file the expense report". A `set_reminder` tool the
model calls, a durable deadline on the server, a transcript entry and a push notification when it
arrives.

The whole difficulty is that a **date is a local thing and a deadline is not**. "9am" means nothing
until you know which 9am, and the model is the one doing that arithmetic, so the contract has to be
tight enough that it cannot get it wrong quietly:

- **the browser's timezone is the default zone**, because the person's phone knows it exactly: the
  page reads `Intl.DateTimeFormat().resolvedOptions().timeZone`, sends it with the message, and the
  server records it. The model does not guess a zone and the server does not fall back to its own -
  fwd1's zone is whatever the machine happens to be in, which is not the person's.
- the model may **override** the zone explicitly when the conversation makes that right - "my flight
  lands in Tokyo, remind me 9am there" - and an override is recorded and reported as an override.
- the model sends a local wall-clock time; the server supplies the browser zone when the call omits
  one, resolves the pair to an absolute UTC instant **at creation**, stores the instant, and never
  reinterprets it. The zone and its source are stored alongside for display and audit, not for
  computation.
- **the resolved zone is reported back to the person**, not kept in a struct: the tool result the
  model receives states the instant and the zone with its source - browser or override - and the
  front end shows the same. "Set for 09:00" is not good enough; "Set for 09:00 Europe/Berlin (your
  device's zone)" is, because it is the one sentence that lets a person catch a wrong assumption
  while it still costs nothing.
- an instant in the past is refused, loudly, in the tool error, so the model re-asks instead of
  scheduling for yesterday and reporting success.

Because the timer ticket lands first, none of the durable scheduler, the fan-out, the fake-clock test
harness or the clock-in-the-prompt work is repeated here. If that ticket's shape turns out to need a
change for absolute deadlines, change it there and say so rather than growing a second scheduler.

## Acceptance criteria

- the page sends its IANA timezone with each message via
  `Intl.DateTimeFormat().resolvedOptions().timeZone`, and the server records it - persisted, so a
  reminder set after a restart still knows the zone the person last used.
- with **no zone in the tool call**, the recorded browser zone is used, and the tool result names it
  and says it came from the device. A test proves the server's own `TZ` is irrelevant to the result.
- with a zone **in the tool call**, that zone wins, and the tool result says the zone was set by the
  model rather than the device - the override is visible, never silent.
- with **neither** - an API-only or source conversation that never carried a browser zone - the
  fallback is UTC, named as UTC in the result, and the model is told in the same result to confirm the
  time with the person. It is never left to invent one.
- the recorded zone updates when the device's changes - travel across a zone boundary between two
  messages is not a bug - and a reminder already set is unaffected, because its instant was resolved
  at creation.
- `set_reminder` is declared beside `set_timer`, `cancel_timer` and `list_timers`, taking a local
  time, an optional zone, and a short label, and its tool result returns the resolved absolute UTC
  deadline, the zone it was interpreted in, and that zone's source - so a wrong interpretation is
  visible in the transcript instead of silent.
- the fired reminder's notification and its transcript entry both carry the zone the person set it
  in, so "9am" about Tokyo does not read as 9am at home.
- a resolved instant in the past is refused with an error naming the instant; nothing is written to
  the store. The bound below which it is accepted as "the next occurrence" - if any such grace exists -
  is a stated number in the code, not an accident of comparison.
- the maximum horizon is stated in the tool description and enforced by the server, and a request
  beyond it is refused rather than truncated.
- `ambiguous` and `nonexistent` local times - the repeated hour at a fall-back and the missing hour at
  a spring-forward - each resolve by a documented rule that a test pins, with the reason in the
  comment where the resolution happens. One example each, with a real zone and a real date.
- an instant is an instant: changing the stored zone, the process's `TZ`, or the machine's clock after
  creation never moves a reminder that was already set, because the deadline was resolved at creation.
  A test asserts this by creating under one zone and running the scheduler under another.
- firing is the reminder path, and the notification body says it is a reminder, so the front end can
  distinguish a reminder from a timer and from an offer; the transcript entry names the label.
- reminders survive a restart exactly as timers do - ahead stays ahead, elapsed fires once and says it
  fired late - and the shared store holds both kinds without either kind's test being able to pass if
  the other's persistence is broken.
- `cancel_timer`/`list_timers` cover reminders too, without a second pair of tools: one list, one
  cancel, each entry carrying which kind it is.
- the tool descriptions are the spec the model reads, so they state the browser-zone default, when an
  override is the right call, the horizon and the ask-when-uncertain rule; a test asserts each
  description string contains the bound it promises, so a bound can change in the code and be caught
  in the description.
- no test sleeps: a fake clock steps past a deadline; restart-resume and past-time refusal are proven
  the same way the timer ticket proves them.

## Plan

Extend `internal/timers`: one `Kind` on the record (`timer`, `reminder`), one `Deadline time.Time`
that both kinds resolve to at creation, and the resolution helper that turns `(local, zone)` into an
instant with the documented rule for the DST edges.

The zone arrives on the message path: `web/app.js` adds it to the POST body, the handler stores it
where a conversation's own preferences live, and `set_reminder` reads it as the default when the call
omits a zone. Keep the precedence in one function - call zone, else device zone, else UTC - returning
the zone **and** which of the three it was, because the reporting requirement is the reason the source
has to survive to the tool result rather than being flattened away.

The tool in `internal/model` shares its result and error shapes with `set_timer` so the reply path
does not grow a third branch; the difference is only in argument validation and in the wording of the
fired entry and the notification.

Anchor dates for the tests come from real zones: `America/New_York` across the November fall-back and
`Europe/Berlin` across the March spring-forward, with the exact local times the tests use written in
the ticket's result so a reader can check them by hand.

Out of scope: natural-language parsing in the server (the model parses, the server validates),
recurring reminders and snoozing, calendar import, and any device-side alarm semantics.

_Agents append their results here as they work._

---

# coder - 073ffd785ed5

# `set_reminder`: dated reminders on the timer scheduler

## What was built

**`internal/timers/reminder.go` (new)** — the reminder half of the scheduler:

- `ParseReminderWallClock` — accepts `2026-11-27T09:00` (seconds optional); **refuses** `Z`, UTC offsets, date-only, time-only and space-separated shapes, so the model cannot smuggle an instant past the server's zone rule.
- `ResolveZone(callZone, deviceZone)` — the precedence in one place: **call zone → stored device zone → UTC**, returning the location, its name and a `ZoneSource` (`override`/`device`/`utc`). An unloadable *override* is refused by name (no silent fallback to the device); an unloadable *stored* device zone falls back to UTC named as UTC (a tzdata fact changing, not a model error); `"Local"` is refused in both positions — the server's own machine zone is never a candidate.
- `ResolveLocal(loc, wall)` — resolves the wall time to one absolute instant **once, at creation**, scanning the zone's real offsets over ±26h, and reports the DST edge: **ambiguous** (fall-back) → the **earlier** occurrence (a bell a person already heard can't ring again; early beats an hour late); **nonexistent** (spring-forward) → the first instant after the jump, a time their clock did show.
- `SetReminder(...)` — stores `kind`, `zone`, `zone_source` beside the instant through the shared `arm()` path; enforces the stated bounds: past refused naming the instant (`ReminderPastGrace` = 5 min), beyond `MaxReminderHorizon` = 365 days refused naming the horizon, "not truncated" in the refusal.
- Fired wording: `reminder-up: "<label>" (set for 2026-11-27 09:00 Europe/Berlin)` with `, fired 2h10m late` when ≥1 minute late. One function (`EntryTextFor`) renders log line and push prompt, so they cannot drift; a rotted stored zone falls back to UTC display.

**Shared store/scheduler** — `timers.go`: `Timer` gains `kind`/`zone`/`zone_source`; timers and reminders live in one `timers.json`, one list, one cancel, one fan-out, mark-before-send and restart rules unchanged; pre-reminder files (no `kind`) load as timers; an unknown kind starts the schedule empty with a warning, like other damage.

**Model tool** — `set_reminder` declared between `set_timer` and `cancel_timer` (order deliberately extended and tested); description states the 365-day horizon and 5-minute grace from the same constants the server enforces (`TestTheReminderBoundsAreTheSchedulersBounds` compares both packages); `cancel_timer`/`list_timers` descriptions cover reminders.

**Server** — `POST /v1/conversations/{id}/messages` accepts `timezone`; a loadable zone is persisted to `meta.device_zone` **before the turn runs**, so a reminder set by that very message resolves against the clock the person was holding. The `set_reminder` executor resolves and returns id + UTC deadline + local face + zone + source; edge and UTC-fallback clauses tell the model to name the repeated/skipped hour or to confirm the moment. `cancel_timer` answers "reminder … cancelled"; `list_timers` rows carry `kind`, plus `zone`/`zone_source` on reminders only.

**Front end** — `web/app.js` sends `timezone: deviceTimezone()` (Intl-resolved, guarded) with every message; `web/sw.js` comments updated for the two bell kinds.

**Push** — scheduler `Notify` hook now carries the row's `kind` (the scheduler's row is the authority; wording is not parsed); `TimerPayload.kind` is that kind — new `KindReminder = "reminder"`; one queue, one payload shape, `timer_id` tag unchanged.

## Hand-checkable DST examples (real IANA zones, real 2026 transitions; all pinned by tests)

- `America/New_York`, **2026-11-01 01:30** local — happens twice (fall-back at 02:00 EDT → 01:00 EST). Resolves to the earlier occurrence: **05:30 UTC** (EDT, −04:00), *not* 06:30 UTC.
- `Europe/Berlin`, **2026-03-29 02:30** local — never happened (clock jumped 02:00 CET → 03:00 CEST). Resolves to **01:30 UTC**, which Berlin's clock read as 03:30 CEST.
- Second anchors: `Europe/London` 2026-10-25 01:30 (01:00 UTC jump) → **00:30 UTC**; `America/New_York` 2026-03-08 02:30 → **07:30 UTC** (03:30 EDT).

## Extra infrastructure I judged necessary (and why)

- **The scratch image shipped no zone database** — `FROM scratch` has neither `/usr/share/zoneinfo` nor a `GOROOT` zip, so in production every `Europe/Berlin` would have refused and every reminder would have silently rung in UTC for everyone. The Dockerfile now copies the Go distribution's own `zoneinfo.zip` (408,467 bytes, the same database the build's tests resolve against) and sets `ZONEINFO` to it; `dockerfile_test.go` grows one allow-list entry plus `TestImagePointsTheBinaryAtTheZoneDatabase` and a presence assertion in the "binary and nothing else" test; the README's image paragraph matches.
- **`timers.ZoneIsLoadable`** exported so the server's store gate and `ResolveZone` cannot drift on names like `"Local"`.
- No test sleeps toward a deadline; fake clocks advance past instants, and waits exist only for the push goroutine, matching the existing harnesses.

## Tests

New/updated: `internal/timers` (~20 reminder tests: precedence, refusal wording, bounds exactness, both DST rules on two zones each, fire on-time/late/restart, list/cancel both kinds, old-file compat, unknown-kind damage, notify kind); `internal/push` (reminder notification kind + zone-bearing prompt through the real fan-out); `internal/server` — new `reminder_test.go` (device zone recorded and used — Berlin Nov → 08:00Z; Tokyo override → 00:00Z reported as override; no-zone UTC + confirm sentence; unloadable override refused with nothing armed; past refusal names the instant; horizon refusal names 365 and non-truncation; list JSON kinds/zone columns; cancel says "reminder"; fired reminder appends its line and pushes once as `reminder`; unloadable browser claim logged, not recorded, real claim later accepted); `internal/model` (5-tool order, bound-coincidence, parser, wording tests); root `web_test.go` (page sends its Intl zone); `dockerfile_test.go` as above.

Verification: `gofmt` clean, `go build ./...`, `go vet ./...`, `go vet -tags routercheck ./...`, `go test ./...` — all 14 packages pass. `-race` (in `scripts/check`) cannot run in this container — no cgo toolchain here, exactly the documented merge-gate condition; the image's builder runs it.

Working tree left uncommitted as instructed.

---

# review - 3ec43bfdeb4a

# Review of `reminder-tool-3f07d1bc` (coder run 073ffd785ed5)

## Verdict

**Would not take it exactly as it stands — the thing in the way is three explicitly-bolded test clauses that were never written.** The implementation itself is complete, correct, and builds and passes everything; I verified the behaviors those clauses name by hand and they hold. But the ticket bolds "A test proves the server's own `TZ` is irrelevant to the result" and "A test asserts this by creating under one zone and running the scheduler under another", and no such tests exist anywhere in the tree. They are small, specific additions; fix those and this is mergeable. Everything else below is nit-level.

## What I ran (nothing that writes; tree verified byte-for-byte unchanged before and after)

- `gofmt -l .` — clean.
- `go build ./...` — clean (downloads went to the module cache, not the tree).
- `go vet ./...` and `go vet -tags routercheck ./...` — clean.
- `go test ./...` — all 14 packages pass, including the root package with the rebuilt-binary Dockerfile size test.
- `TZ=Asia/Tokyo go test ./internal/timers ./internal/server` and `TZ=America/New_York go test . ./internal/model` — all pass. The TZ-independence claim is empirically true; it is just not pinned by any test (see gap 1).
- `go test -race` — confirmed unavailable here ("requires cgo"); the coder's disclosure matches reality.
- `git status`/`git diff --stat` identical at start and end: 18 modified + 2 untracked files, 1286 insertions / 137 deletions.

## Acceptance criteria, one at a time

| # | Criterion | Status |
|---|---|---|
| 1 | Page sends IANA zone via `Intl...resolvedOptions().timeZone`; server records it, persisted | **Met.** `web/app.js:1072-1078,1107` (guarded, sent on the one and only message POST path); `internal/server/server.go:805-831` records via `Store.UpdateMeta` (disk) *before the turn runs*, gated by `timers.ZoneIsLoadable`, unloadable claims logged and refused, previous record stands. Pinned by `web_test.go` and `TestBrowserZoneIsRecordedAndRemindersReadIt` / `TestUnloadableBrowserZoneIsNotRecorded`. |
| 2 | No zone in call → device zone used, named, source=device; **a test proves the server's own TZ is irrelevant** | **Behavior met, the bolded test missing.** Precedence lives in `timers.ResolveZone` (`internal/timers/reminder.go`), "Local" refused in both positions, so `time.Local` is structurally unreachable. But no test anywhere sets `TZ` or reassigns `time.Local` — I searched the whole tree; the suite runs on a UTC box and would not notice a regression that quietly consulted the machine zone. **Gap.** |
| 3 | Zone in call wins, reported as override | **Met.** `TestReminderZoneOverrideBeatsTheDeviceAndSaysSo` (Tokyo 09:00 → `2026-11-27T00:00:00Z`, source `override`, and asserts the result does *not* credit the device). Unloadable override refused by name with nothing armed (`TestReminderRefusesAnUnloadableOverrideByName`). |
| 4 | Neither → UTC named, model told to confirm | **Met.** `TestReminderWithoutAnyZoneReadsUTCAndAsksForConfirmation`. |
| 5 | Recorded zone updates when the device's changes; a reminder already set is unaffected | **Half-met.** Update is tested only as unloadable→loadable (`TestUnloadableBrowserZoneIsNotRecorded`). No test of a real travel (zone A then zone B across two messages) proving the next reminder reads B *and* an earlier reminder's deadline did not move. **Gap.** |
| 6 | `set_reminder` declared beside the others; result returns UTC instant + zone + source | **Met.** `internal/model/model.go` `setReminderTool`, order pinned by `TestTurnToolsIsOfferFirstThenTimers`; result format pinned in the server tests above. |
| 7 | Fired notification and transcript entry carry the zone; body says reminder | **Met.** `EntryTextFor`/`ReminderEntryText` is the single renderer for both lines; `TestFiredReminderAppendsItsLineAndPushesAsAReminder` asserts the transcript line and the push `prompt` are the same string and `kind=="reminder"`; push-level test in `internal/push/timer_test.go`. |
| 8 | Past instant refused naming the instant, nothing written; grace is a stated number | **Met.** `ReminderPastGrace = 5 * time.Minute`, compared explicitly in `SetReminder`; `TestSetReminderPastBoundIsTheStatedGraceAndRefusesNamingTheInstant` pins the boundary to the millisecond and asserts nothing on disk. |
| 9 | Horizon stated in description, enforced by server, refused not truncated | **Met.** `MaxReminderHorizon` / `MaxReminderHorizonDays`, exact-boundary test, refusal names "365" and "not truncated"; `TestTheReminderBoundsAreTheSchedulersBounds` keeps description and both constants equal — this satisfies the "descriptions are the spec, caught in a test" clause for the numeric bounds. |
| 10 | Ambiguous/nonexistent resolve by documented rule pinned by a test, reason in the comment, real examples | **Met, and hand-verified.** `ResolveLocal`'s comment carries both rules with reasons; the 2026 dates are correct (NY fall-back 11-01 02:00 EDT→01:00 EST at 06:00Z: 01:30→05:30Z earlier ✓; Berlin gap 03-29: 02:30→01:30Z=03:30 CEST ✓) and each rule is pinned on two zones with tzdata-drift guards. |
| 11 | An instant is an instant: stored zone / process TZ / clock changes never move it; **test creates under one zone and runs the scheduler under another** | **Behavior met, the named test missing.** Restarts are tested (`TestReminderRingsInItsZoneOnTimeAndLateAndSurvivesRestarts`) but under the *same* process TZ; the only mutation of a stored zone is to an *unloadable* one (`TestEntryTextForPicksByKindAndSurvivesARottenZone`, a display test). Nothing creates a reminder and re-runs the scheduler under a different zone. **Gap.** |
| 12 | Firing is the reminder path; body says reminder; entry names the label | **Met** (rows 6-7 above). |
| 13 | Reminders survive restart as timers do; one shared store, cross-kind tests | **Met.** Ahead-stays-ahead, elapsed-fires-once-late, mark-before-send unchanged (`arm()` refactor keeps both kinds on one path); `TestPreReminderFileStillRingsAsTimers`, `TestUnknownKindStartsOverLikeDamage`, mixed-kind list/cancel at both layers. |
| 14 | One list, one cancel covering both kinds; entries carry kind | **Met** at store, tool-result (JSON `kind`, zone columns reminder-only), and refusal-wording levels. |
| 15 | Descriptions state device default, override rule, horizon, ask-when-uncertain; test asserts description contains the bounds | **Met** for the bounds (test above); descriptions carry all four sentences. Nit: only the *numeric* bounds are pinned against drift, and `cancel_timer`'s new reminder wording has no test — acceptable, the ticket asked specifically for the bounds. |
| 16 | No test sleeps toward a deadline; fake clock steps past | **Met.** New sleeps are push-goroutine settle waits matching the pre-existing harness (`internal/server/timers_test.go:498,510,542` do the same). |

## Correctness notes beyond the gaps

- No cycles introduced (`timers`→`store` only; `model`→`timers` is new and one-directional); vet agrees.
- `main.go:679` wires `Notify = NotifyTimer` and the signature change flows through cleanly.
- The zone is recorded before the turn and before `streamTurn` receives `meta`, so the very message that travels updates the zone its own reminder reads — matches the stated intent.
- Offer answers (`/answers`) don't run tool rounds, so the "every message carries the zone" path covers every turn that can call `set_reminder`.
- `ResolveLocal`'s ±26h hourly-offset scan is correct for real zones including half-hour ones (checked Lord Howe-style 30-minute gap/overlap by hand); the "no zone does three offsets in one window" caveat is stated in the comment.
- Out-of-ticket touches: the Dockerfile/`ZONEINFO`/`dockerfile_test.go`/README zone-database work is genuinely required for the feature to work in the `FROM scratch` image (verified `zoneinfo.zip` path and the 408,467-byte figure), was disclosed, and is pinned by tests — I approve of it, it does not count as scope creep to flag.

## Nits (in fix order, non-blocking)

1. `internal/server/timers.go` ~line 216: when a *recorded but rotted* device zone falls back to UTC, the result says "No device zone was recorded and none was named" — untrue; one was recorded. Suggested wording: "the zone on record could not be read."
2. Same file, `zoneSourceSaid`: the UTC case renders "(zone from nowhere)", which reads as a bug even though the next sentence explains. Fold the UTC case into the function ("from no zone at all — UTC was assumed").

## What the next agent must do

1. **Add the missing TZ-irrelevance test** (criterion 2): the suite must itself prove a non-UTC machine zone changes nothing. `t.Setenv("TZ", ...)` alone is insufficient — Go freezes `time.Local` at init; re-exec the test binary in a subprocess with `TZ` set to a deliberately conflicting zone (or assign `time.Local`) and assert the no-zone reminder still resolves to the device zone / UTC, naming the same source.
2. **Add the create-under-one-zone-run-under-another test** (criterion 11): create a reminder resolved in e.g. `Europe/Berlin`, then run the scheduler (restart path is fine) under a conflicting process zone and assert it fires at the stored instant; also a variant mutating the stored zone to another *loadable* zone and asserting the instant is unmoved.
3. **Add the travel test** (criterion 5): two messages with different loadable device zones — assert meta updates, the next no-zone reminder reads the new zone, and a reminder set before the travel keeps its deadline.
4. Optionally fix the two wording nits above.

None of the rest needs to change; the whole suite (including under foreign `TZ`) is green as delivered.

---

# coder - 84d4124bfe8e

# Closing the review's four gaps

This run implemented exactly the review's "what the next agent must do" list: the three missing bolded tests and the two optional wording nits. No production behavior changed except the two tool-result sentences; the tree is left uncommitted.

## 1. TZ-irrelevance test (criterion 2, bolded clause)

**`internal/server/reminder_test.go` — `TestReminderResolutionIgnoresTheServersOwnMachineZone`.** `t.Setenv` cannot move `time.Local`, so the test re-executes the test binary (`os.Executable`, `-test.run=^<self>$`) with `TZ=America/New_York` — a deliberate contradiction (UTC−5 in winter) — plus a marker env (`ORC_SERVER_REMINDER_CHILD=run`). The child (`runReminderUnderContradictingMachineZone`) first asserts `time.Local == "America/New_York"` — an ignored TZ fails loudly instead of passing vacuously — then runs both fallback branches through the real turn machinery:

- **device zone:** browser claims `Europe/Berlin`, no call zone → stored `2026-11-27T08:00:00Z` (09:00 CET), source `device`, result credits the device, result contains no "New York"; the New-York reading (14:00Z) and bare-UTC reading (09:00Z) are both excluded by exact equality;
- **no zone anywhere:** → stored `2026-11-27T09:00:00Z`, source `utc`, named UTC with the confirm sentence.

Child failure is exit-status-propagated to the parent.

## 2. Create-under-one-zone, fire-under-another (criterion 11, bolded clause)

**`internal/timers/timers_test.go` — `TestReminderSetUnderOneProcessZoneRingsAtThatInstantUnderAnother`.** Same re-exec pattern with `TZ=Asia/Tokyo` (+09:00, no DST) over the parent's data dir (store explicitly supports a sequential second process — "a writer that has already finished"). Parent resolves 2026-03-29 02:30 Berlin (the pinned nonexistent time) → `2026-03-29T01:30:00Z`, arms, then hands the child dir/conversation/id/deadline via env. The child proves its TZ took effect, ticks a fake clock to deadline−1s (nothing rings — no process zone can make the bell early), then to the instant (rings exactly once, `kind=reminder`, text `reminder-up: "call the embassy" (set for 2026-03-29 03:30 Europe/Berlin)` — the *stored* display zone, never the process's). The parent then verifies out of band — row pruned from `timers.json`, the fired line in the log — so the child cannot pass by doing nothing.

**`TestStoredZoneChangedAfterCreationNeverMovesTheInstant`** — the variant the review asked for: the stored zone is hand-edited to another **loadable** zone (`Asia/Tokyo`), a fresh scheduler reloads, the deadline is unchanged to the nanosecond, it still rings at the original instant, and the fired line shows the same instant's Tokyo face (`10:30 Asia/Tokyo`) — display follows the zone, the deadline follows creation.

## 3. Travel test (criterion 5)

**`internal/server/reminder_test.go` — `TestDeviceZoneTravelsAndAlreadySetRemindersStayPut`.** Three turns on one conversation: Berlin message arms a no-zone reminder → `08:00Z` Europe/Berlin/device; one plain message carrying `America/New_York` updates `meta.device_zone`; a second no-zone reminder then resolves `14:00Z` (09:00 EST) and its tool result names `America/New_York` as the device's zone; the boarding reminder's row is asserted unchanged in deadline, zone and source. (Hand-check: 2026-11-27 is after both zones' DST ends — CET +1 → 08:00Z, EST −5 → 14:00Z.)

## 4. The two wording nits (with a pinning test)

`internal/server/timers.go`: the UTC-fallback sentence now distinguishes its two roads — a recorded-but-unreadable device zone says `The device zone on record (%q) could not be read by this server…` instead of falsely claiming nothing was recorded; and `zoneSourceSaid` renders the UTC case `no zone at all — UTC was assumed` rather than "(zone from nowhere)". **`TestReminderNamesAStaleRecordedZoneAsStale`** pins both: it writes `Nowhere/NoCity` into meta directly (the only way a zone gets on record and later stops loading — the server gates claims), then asserts the result names the stale zone, says "could not be read", *not* "No device zone was recorded", and contains "read as UTC", "confirm" and "UTC was assumed".

## Non-vacuity proof (mutation-tested)

- Mutating `ResolveZone`'s fallback to `time.Local`: the existing suite on this UTC box keeps passing that case (exactly the reviewer's point), while the new child test fails — stored deadline `14:00Z` instead of `09:00Z`. Reverted.
- Mutating `ReminderEntryText` to render in `time.Local`: both new timers tests fail (child shows `10:30 Local`), the parent's out-of-band check included. Reverted; `grep MUTATION-TEST` = 0, `reminder.go` byte-identical to its pre-mutation backup.

## Verification

`gofmt -l .` clean; `go build ./...`, `go vet ./...`, `go vet -tags routercheck ./...` clean; `go test -count=1 ./...` — all 14 packages pass. Forced foreign-TZ runs (`-count=1`, since the test cache ignores env): `TZ=Asia/Tokyo` and `TZ=America/New_York` over `internal/timers`, `internal/server`, `internal/model` and root — all pass; new tests also pass under `-count=2` and with an outer `TZ=Australia/Lord_Howe`. `-race` remains unavailable here (no cgo), the documented merge-gate condition.

## Notes for the next agent

- The subprocess tests are self-skipping in the safe direction: if `os.Executable` fails, the test fails loudly — there is no silent skip. Child timeout is 2 minutes (a ceiling, not a sleep); no test waits toward a deadline.
- The child-mode branch is at the top of each named test (`if os.Getenv(...) != ""`), so `-run ^<name>$` inside the binary is what makes parent and child share one function; renaming a test is safe (`t.Name()` is used for the child's filter).
- The travel test scripts the fake upstream by request index (1 and 4 are the two tool-call openers); this matches the harness's existing exact-request-count style — if turn machinery ever gains an extra upstream call, it fails loudly there rather than silently.
- Working tree: same 18 modified + 2 untracked files as at hand-off (now 1510 insertions / 137 deletions), uncommitted as instructed.

---

# review - 830703a11dd7

# Review of `reminder-tool-3f07d1bc` (coder run 84d4124bfe8e, second review)

## Verdict

**Would take it as it stands.** The four items the previous review named — the two bolded missing tests, the travel test, and the two wording nits — are all present, they test what the criteria name, and I verified independently (including by mutation on a scratch copy) that the two subprocess tests are not vacuous. Build, vet, fmt and the whole suite are green, under foreign timezones and repeated runs. I found nothing blocking; three nano-nits at the end, none worth another round.

## What I ran (nothing that writes; tree verified byte-for-byte unchanged before and after)

- `gofmt -l .` — clean. `go build ./...`, `go vet ./...`, `go vet -tags routercheck ./...` — clean (downloads went to the module cache only).
- `go test -count=1 ./...` — all 14 packages pass.
- Foreign-TZ suites: `TZ=Asia/Tokyo` over `internal/timers ./internal/server`, `TZ=America/New_York` over `.` + `internal/model`, and `TZ=Australia/Lord_Howe go test -count=2` over `Reminder|Timer` in timers/server/model — all pass.
- Ran the two child-mode branches *directly* (`ORC_SERVER_REMINDER_CHILD=run TZ=America/New_York`, and the timers equivalent path) to prove the child assertions execute and the `time.Local == America/New_York/Tokyo` setup-proof is real, not decoration.
- **Mutation-proved non-vacuity on a copy in /tmp (never /work):** with `loadZone` mutated to hand back `time.Local` for every loadable name — exactly the machine-zone bug class the bolded criteria forbid — `TestReminderResolutionIgnoresTheServersOwnMachineZone` fails with `stored deadline = 2026-11-27T14:00:00Z, want 08:00:00Z`, and `TestReminderSetUnderOneProcessZoneRingsAtThatInstantUnderAnother` fails at its fixture guard. Copy deleted.
- `go test -race` confirmed unavailable here ("requires cgo") — matches the coder's disclosure and the documented merge-gate condition; the image's builder runs it.
- md5 of all 115 files identical at start and end; `git status` shows the same 18 modified + 2 untracked files, 1510 insertions / 137 deletions.

## The four carried-over gaps

1. **TZ-irrelevance (bolded criterion 2)** — `internal/server/reminder_test.go:TestReminderResolutionIgnoresTheServersOwnMachineZone`. Re-execs the test binary with `TZ=America/New_York` overriding the runner's env (last-key-wins, verified empirically under an outer `TZ=Australia/Lord_Howe`), child asserts `time.Local` took effect before any assertion means anything, then proves both fallback branches through the real turn machinery: Berlin device → `08:00Z`/device (excluding the New-York 14:00Z and bare-UTC 09:00Z readings by exact equality), and no-zone → `09:00Z`/utc with the confirm sentence, "New York" excluded from the result. Mutation-tested as failing on the real bug. **Closed.**
2. **Create-under-one-zone, fire-under-another (bolded criterion 11)** — `internal/timers/timers_test.go:TestReminderSetUnderOneProcessZoneRingsAtThatInstantUnderAnother`: parent creates the pinned Berlin nonexistent-time fixture (01:30Z), Tokyo-TZ child proves TZ, ticks to deadline−1s (nothing rings) then the instant (rings once, `kind=reminder`, the *stored* Berlin face); parent verifies out of band that the row was pruned and the log line written, so a do-nothing child cannot pass. Plus `TestStoredZoneChangedAfterCreationNeverMovesTheInstant`: stored zone hand-edited to another *loadable* zone, deadline unmoved to the nanosecond, fires at the original instant, display face follows the edited zone (`10:30 Asia/Tokyo`). **Closed, both halves.**
3. **Travel (criterion 5)** — `TestDeviceZoneTravelsAndAlreadySetRemindersStayPut`: Berlin reminder at 08:00Z, a plain New-York message moves `meta.device_zone`, the next no-zone reminder resolves 14:00Z named as the device's, the boarding row asserted unchanged in deadline, zone and source. Hand-check: 2026-11-27 is CET +1 / EST −5. **Closed.**
4. **Wording nits** — both fixed in `internal/server/timers.go` (stale-recorded-zone now says the zone on record "could not be read"; UTC source renders "no zone at all — UTC was assumed") and pinned by `TestReminderNamesAStaleRecordedZoneAsStale`, which seeds the stale zone via `UpdateMeta` — the only honest way a recorded zone becomes unreadable. **Closed.**

## Acceptance criteria

All 16 criteria from the ticket hold; the rows the previous review scored Met I spot-checked rather than re-litigated (the suite is unchanged in those behaviors and still green): criteria 1, 3, 4, 6–10, 12–16 met as before; criteria 2, 5 and 11 now fully met by the tests above. Of note:

- **Criterion 1 wiring is single-path and correct**: `timezone` is decoded in `postMessage` (`internal/server/server.go:745`), the one shared handler behind both the streamed and waited reply (the page's `stream: true` POST flows through it), recorded via `UpdateMeta` before the turn and mirrored into the `meta` pointer handed to `streamTurn`, gated by `timers.ZoneIsLoadable` with unloadable claims logged and refused. `web/app.js` sends it from exactly one `fetch` to `/messages` (line 1104); the generic `api()` helper serves non-turn endpoints whose turns cannot call `set_reminder`.
- **Criterion 10/11 dates hand-verified**: NY fall-back 2026-11-01 06:00Z (01:30 → 05:30Z earlier ✓), Berlin gap 2026-03-29 01:00Z (02:30 → 01:30Z = 03:30 CEST ✓), London 2026-10-25 (→ 00:30Z ✓), NY spring 2026-03-08 (→ 07:30Z ✓); each resolution test carries a tzdata-drift guard that fails loudly if a transition moves.
- **Criterion 16**: the subprocess children use a 2-minute context ceiling, not sleeps; the only new sleeps are the pre-existing push-settle idiom.
- **Out-of-ticket touches**: the Dockerfile `zoneinfo.zip`/`ZONEINFO` work remains genuinely required for `FROM scratch` (I confirmed the GOROOT zip here is the claimed 408,467 bytes exactly), is pinned by `dockerfile_test.go`, and the README size-window change (0.35→0.9 MiB slack) is still a tight bound rather than a rubber stamp. Not scope creep to flag.
- **No second scheduler**: reminders ride the shared `arm()` path; the timer ticket's files changed only in the disclosed, necessary ways.

## Nano-nits (all non-blocking, no fix owed)

1. `internal/server/timers.go` — the composed sentence reads "…(zone from no zone at all — UTC was assumed)"; "zone from no zone" is a stutter. The comment says the redundancy is deliberate (decision, not bug report); tolerable.
2. `zoneSourceSaid`'s `default: "nowhere"` is unreachable (`SetReminder` validates the source) — dead branch kept as belt-and-braces.
3. `cancel_timer`'s new "timer or reminder" description wording has no string-pinning test (the *bounds* — the ticket's actual description-test clause — are pinned by `TestTheReminderBoundsAreTheSchedulersBounds`). A future edit could silently drop "reminder" from that description; worth a line in some future pass only.

Nothing needs to change; this is mergeable as delivered.

---

# commit - 5cb7ea3ca2d6

# Committed and rebased onto main

## What was done

1. **Staged the task's work, deliberately.** `git status --porcelain` showed 18 modified + 2 untracked files, matching the coder's hand-off exactly (1510 insertions / 137 deletions across modified files; 20 files / 2569 insertions total with the two new files). Every file is this task's work — including the `Dockerfile`/`README.md`/`dockerfile_test.go` zoneinfo changes, which the coder disclosed as required for the `FROM scratch` image and both reviews approved as necessary, not scope creep. Checked for and found no build output, scratch files, mutation-test leftovers or editor cruft (`MUTATION-TEST` grep empty; no `.orig`/`.bak`/`.rej`; `--untracked-files=all` showed only `internal/timers/reminder.go` and `internal/server/reminder_test.go`). Staged the 20 files explicitly, not `git add -A`.

2. **One commit on the branch:** `7da3f92` — *"Remind on a date, in the person's zone: set_reminder on the timer scheduler"* — body covers the device-timezone precedence and reporting, resolve-at-creation, past/horizon refusals, DST edge rules, reminder-kind firing, and the image's zoneinfo.zip. Working tree clean after.

3. **Checks on the commit, before anything moved.** The project's gate is `./scripts/check` (build, `go vet`, `go vet -tags routercheck`, innerHTML gate, gofmt on tracked Go, `go test -race ./...`); `config.yaml`'s merge gate is build + vet + gofmt + plain `go test ./...`. Result: **all steps pass** — build clean, both vets clean, innerHTML gate clean, gofmt clean, and `go test ./...` green with **14/14 packages ok** (forced fresh with `-count=1`, exit 0). The only non-pass is the local-only `-race` clause: `-race requires cgo` fails environmentally in this container — exactly the condition `scripts/check`'s own comment documents for the gate image and that the coder and both reviews disclosed. **Before the rebase: passed** (with `-race` environmentally unavailable).

4. **Rebase onto main:** `git rebase main` → *"Current branch reminder-tool-3f07d1bc is up to date."* No-op — main's tip `8ae550c` (the timer-ticket merge) was already the direct parent of the commit, so nothing was replayed and **no conflicts existed to resolve**.

5. **Checks on the rebased tree:** same gate, forced fresh with `-count=1` — **passed**, 14/14 packages ok.

## Side-by-side diagnosis

| | before rebase | after rebase |
|---|---|---|
| build / vet / vet -tags routercheck / gofmt / innerHTML | pass | pass |
| `go test ./...` (`-count=1`) | **pass, 14/14** | **pass, 14/14** |
| `go test -race ./...` (local bar only, not the merge gate) | unavailable — no cgo | unavailable — no cgo |

**Passed before, passed after: done.** The branch was not behind — it already sat on main's tip before this run touched it.

## Final state

- `git log --oneline -3`: `7da3f92` (this task's single commit) directly on `8ae550c` = main's tip.
- `git merge-base --is-ancestor main HEAD` → ancestor check succeeds; main did not move during the run.
- Working tree clean; no rebase in progress (no `.git/rebase-merge` or `.git/rebase-apply`).
- Nothing pushed, no force, no history before this run rewritten, no `--ours`/`--theirs` used, no file outside the task's 20 touched.

## For the next agent

The branch is mergeable as-is: one commit, on main, whole suite green under the merge gate. The only known gap is that `-race` cannot run in this container (no cgo toolchain); the server image's builder runs it, per `scripts/check`'s documented split.
