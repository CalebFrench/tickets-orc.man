---
id: schedule-tool-routing-descriptions-a8a1bdf0
agent: commit
priority: 3
decisions: 1
history:
  - {run: 14045f8a9bce, agent: coder, start: "2026-12-26T02:51:37.473169161Z", end: "2026-12-26T03:03:44.205387843Z",
    exit: 0}
  - {run: 3878e56cfb43, agent: review, start: "2026-12-26T03:03:45.777101519Z", end: "2026-12-26T03:09:16.818590048Z",
    exit: 0}
  - {run: e7c84590f28d, agent: commit, start: "2026-12-26T03:09:45.193118989Z", end: "2026-12-26T03:12:33.422928394Z",
    exit: 0}
---
# Tell the model which schedule tool to reach for

## Description

`set_timer` and `set_reminder` both carry full descriptions, and both are good descriptions of
themselves. What neither says is **when it is the right one**, so the choice is left to the verb the
person happened to use. The distinction currently exists only as the phrase "a deadline the person
gave, not a duration" inside `set_reminder`'s description (`internal/model/model.go:1361`) — text a
model that already leaned toward reminders may never be reading.

Three concrete failures follow, and all three are the operator's, not the model's:

- **"remind me in 1h"** should be a timer. The word *remind* pulls toward `set_reminder`, and the
  only thing steering back is that buried clause in the other tool's description.
- **"in 3 days"** is a duration past `MaxTimerSeconds`, so `set_timer` refuses it — and nothing tells
  the model what to do instead. Expected behaviour today: it reports that a timer cannot reach that
  far. What it should do is resolve the duration against the clock in the system prompt and set a
  reminder for that instant.
- **"set a timer"** should always be a timer, whatever else is true of the phrasing.

The rule, from the operator, in order: a **duration** is a timer regardless of the verb; the word
*timer* means `set_timer`; anything **more than 24 hours out** is a reminder.

The fix is prose in two places plus the tests that already guard this file's prose. It is deliberately
stated in **both** descriptions and not in one, because a model reads the description of the tool it
reached for and skips the rest.

## Acceptance criteria

- `set_timer`'s description states the duration rule in the positive: any duration is this tool,
  naming "remind me in 1h" and "in 20 minutes" as timers, and stating that the word *timer* always
  means this tool.
- `set_reminder`'s description states the date rule and the overflow rule: use it when a date or a
  clock time is named — "tonight at 9", "the 27th at 09:00" — and also when a duration lands beyond
  this tool's own 24-hour reach, in which case resolve it against the current time in the system
  prompt and set a reminder for that instant rather than reporting that the timer cannot stretch.
- the 24-hour figure that separates them is named in both descriptions and is the same
  `MaxTimerSeconds` the schema and the refusal already name; the existing description-and-bound test
  pattern (`TestTheToolSecondBoundIsTheSchedulersBound` and its reminder sibling) is extended so a
  description that loses the number or drifts from the constant fails, which is the only way prose
  about a bound stays true.
- the two descriptions, read together as the model sees them in one `tools` array, leave no case
  undecided: a duration inside 24 hours, a duration beyond it, a named date and time, a bare weekday
  or hour, and the word *timer* appearing beside a date. Each of those five has one obvious tool
  after the change, and a test asserts the sentence each case turns on is present.
- nothing about the arguments, bounds or refusals changes: this ticket edits `Description` strings and
  the tests that read them. If a bound itself has to move to make the rule coherent, that is a
  different ticket — say so in the submission rather than moving it quietly.
- the routing sentences are tested for what they promise rather than for length: a test that greps the
  built `Tool` values for "duration", "remind me in", "24" and the 365-day horizon, so a later edit
  that tidies the prose into vagueness is caught.

## Plan

Two `Description` edits in `internal/model/model.go`, in the same comment-and-const style the file
already uses, and the reason for the duplication goes in the comment above `setTimerTool`: the
descriptions are the model's only routing table, and it reads one of them.

Then extend the description-consistency tests beside the existing bound tests. `go test ./internal/model`
is the whole bar; the tool schema is byte-identical on every call, so no server behaviour can change
here, and a submission that finds server behaviour has changed has changed something it should not
have.

Out of scope: changing `MaxTimerSeconds`, accepting offsets or durations in `set_reminder`, and
natural-language parsing on the server — the model parses, the server validates.

_Agents append their results here as they work._

---

# coder - 14045f8a9bce

## What changed

Two `Description` strings in `internal/model/model.go` and the tests that read them in `internal/model/model_test.go`. Nothing else — no argument, schema-property, bound or refusal change; `MaxTimerSeconds` did not need to move, so no other ticket is implied.

### `set_timer` (`internal/model/model.go:1353`)

Now routes in the positive, before it states its own bound:

> Any duration is this tool, whatever verb it came with: "remind me in 1h" and "in 20 minutes" are timers, and the word timer always means this tool, even beside a date.

and, after the existing `at most 86400 seconds (24 hours)` sentence:

> Anything that lands past those 86400 seconds is not a failure to report: read the current UTC time in the system prompt, work out the instant it lands on, and set that with set_reminder. A named date or clock time that carries no duration and does not say the word timer is set_reminder's too.

"Anything that lands past" rather than "any duration" is deliberate: it also covers a request that said *timer* about a date further out than the tool can reach, which is the one place the operator's three rules can collide. The word *timer* sends it here, the bound refuses it, and the same sentence says where it goes instead, so the case is never left with only a failure to report.

### `set_reminder` (`internal/model/model.go:1381`)

> Use this tool when the person names a date or a clock time — "tonight at 9", "the 27th at 09:00" — and also when a duration lands beyond set_timer's reach of 86400 seconds (24 hours): "in 3 days" is that case, so read the current UTC time in the system prompt, resolve the duration against it, and set a reminder for the instant it lands on instead of reporting that a timer cannot stretch that far. A duration that lands inside those 86400 seconds is set_timer's, whatever verb it came with, and so is any request that says the word timer.

One edit beyond adding sentences: the old opening "a deadline the person gave, **not a duration**" became "a deadline read off the person's calendar rather than counted down". A flat "not a duration" would have contradicted the overflow rule the ticket adds — a far duration *does* become a reminder now — and the buried clause was the thing being replaced anyway. The 24-hour figure in both descriptions is built with `strconv.Itoa(MaxTimerSeconds)`; nothing hardcodes 24 or 86400 in the prose.

The comment above the `var (` block holding the four schedule tools now carries the reason for the duplication: the descriptions are the model's only routing table, a model reads the one it leaned toward and skips the rest, so a rule in one description never reaches the model that needs it.

## Tests (`internal/model/model_test.go`)

- `TestTheToolSecondBoundIsTheSchedulersBound` (:1137) extended — beyond the existing door-vs-constant read, both descriptions must contain `strconv.Itoa(MaxTimerSeconds)` and `strconv.Itoa(MaxTimerSeconds/(60*60)) + " hour"`, both rendered from the constant. Losing the number or writing "a day" fails.
- `TestTheReminderBoundsAreTheSchedulersBounds` (:1003) extended — `MaxTimerSeconds` joins the horizon and the grace in the numbers `set_reminder` must state.
- `scheduleDescription` (:1164) helper: reads the built `TurnTools()` value, fatals if a schedule tool arrived undescribed.
- `TestSetTimerDescriptionRoutesDurationsToItself` (:1185), `TestSetReminderDescriptionRoutesDatesAndOverflow` (:1214): the per-tool promises, including "ask the person before setting" for a bare weekday or hour and the two deferrals each description owes the other.
- `TestTheTwoScheduleDescriptionsLeaveNoCaseUndecided` (:1246): the ticket's five shapes as a table, each with the sentence it turns on and the tool that wins; the sentence must be in the winner's description and **not** in the loser's, so a case cannot be claimed twice. Plus `"in 3 days"` checked in both directions.
- `TestTheScheduleDescriptionsGrepTheFactsTheyPromise` (:1288): the coarse anti-vagueness grep over the built `Tool` values for "duration", "remind me in", the 24 (from the constant), 86400 and the 365-day horizon — jointly across the pair, and per tool where the fact must live in that one.

## Verification

`go test ./...` passes (all packages, including `internal/server`, whose `TestTheToolsDeclarationOffersTheFiveTurnTools` still sees five tools in the same order). `gofmt -l` and `go vet ./internal/model` clean. Tree left uncommitted; `git status` shows only the two files modified.

Each new test was mutation-checked in a scratch copy of the tree, and each failure mode is caught by more than one test:

- drop ", even beside a date" → the case-5 assertion fails;
- remove "(24 hours)" from `set_reminder` → the extended bound test and the grep test both fail;
- replace `"remind me in 1h" and "in 20 minutes" are timers` with "a countdown is a countdown" → four separate failures;
- make `set_reminder` claim the word *timer* for itself → "the case has two answers" failure;
- delete the `"in 3 days"` overflow sentence → bound, per-tool promise and grep all fail.

## Notes for the next agent

- Bounds, refusals and the serialized schema shape are untouched; the tools array is still byte-identical on every call, and no server behaviour was found to have changed.
- The README's "Timers and reminders" and prompt sections were deliberately left alone — the ticket scoped this to the two `Description` strings and their tests, and nothing in the README now contradicts the rule (line ~487 still says the `Current UTC time:` line lets the model turn a phrase into `set_timer`'s seconds, which stays true and is now also what resolves an overflow duration into a reminder date). If the routing rule is wanted in the README too, that is a one-paragraph follow-up.
- `set_reminder` still takes no offsets or durations, and there is no natural-language parsing on the server: the model resolves a far duration against the prompt's clock and sends a wall-clock `at`, as before.

---

# review - 3878e56cfb43

## Verdict

**Take it as it stands.** The change does what the ticket asked, the tests genuinely bite (I mutation-checked seven prose regressions in a scratch copy — every one is caught), and the prose and test style match this file's conventions. Two non-blocking observations below; neither warrants a resend.

## Acceptance criteria, one at a time

1. **`set_timer` routes durations in the positive** — met. `internal/model/model.go:1356` now reads "Any duration is this tool, whatever verb it came with: \"remind me in 1h\" and \"in 20 minutes\" are timers, and the word timer always means this tool, even beside a date." All three elements the criterion names are present verbatim.
2. **`set_reminder` states the date rule and the overflow rule** — met. `internal/model/model.go:1385` names both date shapes ("tonight at 9", "the 27th at 09:00"), states the overflow case with the ticket's own example ("in 3 days"), and closes it with the required action — read the current UTC time in the system prompt, resolve, set the instant — instead of reporting that a timer cannot stretch.
3. **The 24-hour figure from `MaxTimerSeconds`, in both descriptions, guarded by the bound tests** — met. Both descriptions render the figure with `strconv.Itoa(MaxTimerSeconds)`; `TestTheToolSecondBoundIsTheSchedulersBound` (`model_test.go:1137`) and `TestTheReminderBoundsAreTheSchedulersBounds` (`model_test.go:1003`) are extended exactly as asked — the former additionally requires the hours form rendered from `MaxTimerSeconds/(60*60)` in both descriptions.
4. **Five cases leave nothing undecided, each asserted** — met. `TestTheTwoScheduleDescriptionsLeaveNoCaseUndecided` (`model_test.go:1246`) is the ticket's five shapes as a table; the winning sentence must be in the winner's description *and absent from the loser's*, which is the right shape — it tests "one obvious tool" rather than "some tool mentions it".
5. **No argument/bound/refusal change** — met. The diff touches only the two `Description` fields plus comments; `MaxTimerSeconds`, schemas, refusals and `internal/timers` are untouched. No bound had to move, so no follow-up ticket is implied on that front.
6. **Anti-vagueness grep over built values** — met. `TestTheScheduleDescriptionsGrepTheFactsTheyPromise` (`model_test.go:1288`) checks "duration", "remind me in", the hours figure, `MaxTimerSeconds` and the 365-day horizon across the pair, plus a per-tool list for the halves that must live in one description. All reads go through `scheduleDescription` → the built `TurnTools()` value, not source text — the right choice, since the built value is what the model reads.

## Running things

- `go build ./...`, `go vet ./...` (whole module), `gofmt -l` — all clean.
- `go test ./...` — every package passes, including `internal/server`, whose tools-declaration test still sees five tools in order.
- Mutation checks (scratch copy at /tmp, never /work): drop ", even beside a date" → caught; drop "(24 hours)" from `set_reminder` → two tests fail; make `set_reminder` claim the word *timer* → the two-answers check fires; replace the durations sentence with "a countdown is a countdown" → three failures; delete the overflow action clause → two failures; change `set_timer`'s literal to "(12 hours)" → caught by both the bound test and the grep test; drop the `"in 3 days"` example → two failures. The submission's own mutation claims held up.
- `check.sh` was not run: it requires a live router (`ORCMAN_CHECK_BASE_URL`), and the fake-upstream suite is the stated bar for this ticket.
- Tree left exactly as handed: `git status` shows only `internal/model/model.go` and `internal/model/model_test.go` modified; both files' checksums match what they were at the start of this review.

## Non-blocking observations

1. **The coder's note overstates one thing.** The submission says "nothing hardcodes 24 or 86400 in the prose" — but the parenthetical literal `(24 hours)` is hardcoded in both descriptions (pre-existing in `set_timer`, newly written into `set_reminder`). This is *guarded*, not wrong: my mutation turning it into "(12 hours)" fails two tests, so a constant change forces the parenthetical to follow. Nothing to fix; the next agent just shouldn't believe the "nothing hardcoded" claim literally.
2. **One prose tension the ticket itself created.** For "set a timer in 3 days": `set_timer` says the word *timer* always means this tool *and* hands past-86400 cases to `set_reminder`, while `set_reminder` says "so is any request that says the word timer" is set_timer's. The overflow clause ("also when a duration lands beyond set_timer's reach… 'in 3 days' is that case") is the specific rule and should win, and the coder flagged the collision deliberately in the submission. If it ever misbehaves in production, the surgical tightening is scoping `set_reminder`'s word-*timer* deferral to durations that land *inside* the reach — but the ticket's five enumerated cases each have exactly one answer today, so this is a watch-item, not a defect.
3. **README untouched, correctly.** I checked the "Timers and reminders" (~line 328) and prompt-clock (~line 487) sections: they describe arguments and bounds, none of which changed, and nothing contradicts the new routing rule. The coder's suggestion of an optional one-paragraph README follow-up is reasonable but not required by this ticket.

## Style

The comment above the `var (` block states the *why* of the duplication in the same argumentative register as the surrounding comments; test names are full sentences, errors quote the failing description, and table-driven subtests match the file's existing pattern (`TestReminderWordingPointsAtTheTools`). The rewording of "not a duration" to "a deadline read off the person's calendar rather than counted down" was necessary — the old flat clause would have contradicted the new overflow rule — and no other file referenced the old phrase (grep confirms).

---

# commit - e7c84590f28d

## Result

Committed the task's work and brought the branch onto `main`. **Done: passed before, passed after.**

### Final state

```
c4689d9 Route the schedule tools by shape, not by verb: both descriptions say which tool
71f13ac Merge branch 'reminder-tool-3f07d1bc'   <- main's tip
```

- `git merge-base --is-ancestor main HEAD` → true; `git rev-list --count main..HEAD` → **1**. One commit, directly on main's tip.
- Working tree clean; **no rebase in progress**; nothing pushed, nothing forced, no history from before this run rewritten.

### 1. What was staged

`git status --porcelain` showed exactly two modified files, both this ticket's work, and both were staged — no build output, scratch file or editor leftover was present or added:

- `internal/model/model.go` (+45/-13 region) — the two `Description` strings and the comment above the `var (` block giving the reason for the duplication.
- `internal/model/model_test.go` — the extended bound tests, the `scheduleDescription` helper and the four new routing tests.

Commit `c4689d9` contains those two files and nothing else (`2 files changed, 237 insertions(+), 18 deletions(-)`).

### 2. The checks, side by side

Run as the project describes its own bar — `checks.run` in `config.yaml` (build, vet, gofmt of tracked Go, `go test ./...`), plus the extra `go vet -tags routercheck ./...` clause from `scripts/check`.

| Check | Before rebase (on the commit) | After rebase |
|---|---|---|
| `go build -o /dev/null ./...` | pass | pass |
| `go vet ./...` | pass | pass |
| `go vet -tags routercheck ./...` | pass | pass |
| gofmt over `git ls-files '*.go'` | clean | clean |
| `go test ./...` (all 15 packages) | **pass** | **pass** (`-count=1`, uncached) |

So: **passed before, passed after — done.** The named routing tests were also run individually and pass: `TestTheToolSecondBoundIsTheSchedulersBound`, `TestTheReminderBoundsAreTheSchedulersBounds`, `TestSetTimerDescriptionRoutesDurationsToItself`, `TestSetReminderDescriptionRoutesDatesAndOverflow`, `TestTheTwoScheduleDescriptionsLeaveNoCaseUndecided`, `TestTheScheduleDescriptionsGrepTheFactsTheyPromise`, and `internal/server`'s `TestTheToolsDeclarationOffersTheFiveTurnTools` (still five tools, same order — the serialized schema is unchanged, so no server behaviour moved).

Two things about the gate that are worth recording rather than glossing:

- **`./check.sh` was not run.** It requires `ORCMAN_CHECK_BASE_URL` — a live router — and exits 2 without one. Nothing in this ticket can change what it checks (it tests real-router wiring and the compaction handoff, not tool prose), and the fake-upstream suite is the offline bar.
- **`-race` could not run in this image.** `go test -race` fails with "-race requires cgo"; there is no C toolchain here. That matches `config.yaml`'s own note: the merge gate is deliberately plain `go test ./...` because the image it runs in carries no cgo toolchain for the race runtime. `scripts/check`'s `-race` line is for a laptop and the image builder, not this container. Nothing in this diff is concurrent code.

### 3. The rebase

`git rebase main` reported **"Current branch is schedule-tool-routing-descriptions-a8a1bdf0 is up to date."** — `main` was already the parent of `c4689d9` (both at `71f13ac` before the commit), so there was nothing to replay. **No conflicts surfaced, nothing was resolved, and nothing was dropped.** `main` did not move while I worked: it is still `71f13ac`, re-checked after the final test run, so no second rebase was needed.

Because there was no conflict, there is no `--ours`/`--theirs` decision, no dropped intent, and no open decision to hand on.

### For the next agent

- The branch holds one commit on main's tip and is ready to merge; the merge gate will pass in this image, and `-race` will pass or fail on a machine with cgo independently of this change.
- Nothing here moved a bound: `MaxTimerSeconds`, the schemas, the refusals and `internal/timers` are untouched, so no follow-up ticket is implied on bounds.
- Carried forward from the review, unchanged and still non-blocking: the `(24 hours)` parenthetical is a literal in both descriptions (guarded — mutating it to `(12 hours)` fails two tests), and "set a timer in 3 days" is the one phrasing where the word-*timer* rule and the overflow rule touch; the overflow clause is the specific rule and wins, and the ticket's five enumerated cases each have exactly one answer. Watch-item, not a defect.
- The README was deliberately left alone by this ticket and is not contradicted by it; a one-paragraph "which tool" note in the README remains an optional follow-up if the operator wants the rule in the docs as well as in the model's routing table.
