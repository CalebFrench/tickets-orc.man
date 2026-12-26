---
id: delivery-ladder-doubling-a5f05eef
agent: commit
priority: 5
depends-on:
  - deliver-choice-answers-0099577f
decisions: 1
history:
  - {run: 76549dc01179, agent: coder, start: "2026-12-25T08:09:30.318257094Z", end: "2026-12-25T09:18:27.583650712Z",
    exit: 0}
  - {run: 6a14be8113e3, agent: review, start: "2026-12-25T09:18:28.941682072Z", end: "2026-12-25T09:26:52.173368829Z",
    exit: 0}
  - {run: 2becd792183c, agent: commit, start: "2026-12-25T11:05:10.128126323Z", end: "2026-12-25T11:09:56.113851433Z",
    exit: 0}
---
# Delivery ladder doubles to the window

<!-- A `depends-on:` line in the frontmatter above holds this ticket until the tasks its
     references reach complete/, and a reference there names a ticket in this project's
     mailbox and no other: there is no `<project>:<id>` form for a dependency, and a
     reference with one on the front matches nothing here, so the poll refuses the ticket
     rather than run it as though it waited on nobody. -->

## Description

Replace the delivery retry ladder. Today it is `1s, 2s, 4s, 8s, 16s, then every 60s until
`delivery.window` runs out`, which spends **20 attempts over 15 minutes** - fifteen of them the flat
60-second tail poking an endpoint that has refused connection for a quarter of an hour.

It becomes seven attempts, doubling from 15s and going nowhere else:

```
attempt   1     2    3     4     5      6       7
wait      -   15s  30s   60s  120s    240s    480s
from the  0    15   45   105    225     465     945   seconds
answer
```

The waits **are** the schedule: 15, 30, 60, 120, 240, 480, doubling all the way, nothing truncated
to fit a window and nothing repeated at a flat interval. The first attempt stays immediate, because
an answer the source is waiting on is the whole reason the package exists. When the seventh attempt
fails the delivery is `held`.

That makes the default ladder 945 seconds - 15m45s - and it means **`delivery.window` goes away and
`delivery.attempts` replaces it**: a window that truncates the ladder is what broke the doubling, and
the thing a person actually wants to set is how many tries an answer gets, not how long the schedule
may run. `delivery.attempts` counts the retries after the immediate first attempt, so the default of
**6** is the table above - seven attempts in all - and `0` means one immediate try and then `held`.

Because the ladder is doubling with no window above it, a large count needs a bound on the *spacing*
or the waits run away: `attempts: 20` would schedule a wait of about 81 days. So each wait is capped
at 10 minutes - a ceiling that **never fires at the default**, since the longest default wait is
480s, and only becomes visible if the knob is raised past the seventh attempt. Doubling is intact
where the shipped default lives.

Dropping the window key and adding the count key are both part of this ticket: `internal/config`'s
`DefaultDeliveryWindow` and the test pinning it to `delivery.DefaultWindow` go, an
`attempts` key with its own default, bounds and validation takes their place, and README is rewritten
to document the count instead of the window.

## Acceptance criteria

- a delivery to a source that refuses every attempt is tried **seven times, at 0, 15s, 45s, 105s,
  225s, 465s and 945s after the answer**, and a test asserts exactly that table of offsets -
  replacing the one that asserts the old shape and its twentieth attempt at 871s.
- the waits double with no exception: 15, 30, 60, 120, 240, 480. A test derives each wait from the
  one before and fails if any ratio is not two, so "true doubling" is pinned rather than implied by
  the numbers looking right.
- nothing is truncated to fit a window, and nothing repeats at a flat interval: the sixth wait is
  480s, not whatever was left, and the ladder contains no `60s` step.
- the eighth attempt does not exist. After the seventh fails, the record is `held`, the loop leaves
  it alone, and `POST /v1/offers/{id}/redeliver` still forces exactly one further attempt - a failed
  forced attempt stays `held` rather than restarting the ladder.
- a restart resumes the ladder instead of restarting it: a record at `attempts: 6` that survives a
  process restart goes next at the 480s step, not a fresh 15s. This property exists today and must
  survive, with a test whose name says so.
- `delivery.window` is gone, not repurposed: no config key, no `DefaultDeliveryWindow` in
  `internal/config`, no mirror test, no README mention, and a config file that still sets it is
  handled exactly the way every other unknown key in this project's config is handled - not worse,
  not with a special case.
- `delivery.attempts` is the knob: retries **after** the immediate first attempt, default 6, and
  `attempts: 2` demonstrably means `0, 15s, 45s` and then `held` - a test proves the count drives the
  schedule rather than merely existing in the struct.
- **`held` is reachable in a test, and the small count is what makes it possible.** With
  `attempts: 2` against an endpoint that refuses, one test walks the whole life of a delivery:
  immediate try fails, retry at 15s fails, retry at 45s fails, record reads `held`, the loop stops
  touching it, `POST /v1/offers/{id}/redeliver` forces one more attempt and - with the endpoint back
  up - lands it `delivered`. That is the path nobody can exercise against the default ladder without
  holding a source down for fifteen minutes.
- so that test does not sleep for 45 real seconds: the package can be driven on an injected clock or
  a scheduler the test steps, whichever seam `deliver-choice-answers-0099577f` already left. If no
  such seam exists, adding one **is part of this ticket** - a schedule that can only be observed by
  waiting on it is not a schedule anyone can pin. The waits themselves stay the same durations the
  production code computes; what the test controls is the passage of time, not the ladder.
- the same override proves the short end: `attempts: 0` gives one immediate attempt and `held`, and a
  test says so without any clock at all.
- `attempts: 0` is legal and means one immediate attempt then `held`: nothing is retried, and the
  answer is still recorded and still redeliverable by hand.
- a negative count is refused at startup naming the key and the value, and a value above the accepted
  bound is refused the same way rather than silently shortened. The bound and the reason - that a
  runaway doubling schedules waits measured in days - are in the comment, not inferred.
- no wait exceeds 10 minutes however large the count, and a test shows the cap does not touch the
  default ladder: at the default the waits are 15, 30, 60, 120, 240 and 480 seconds, none of them
  capped.
- the record keeps its shape and meaning: `status`, `attempts`, `updated_at` and `last_error` behave
  as `deliver-choice-answers-0099577f` left them, the answer stays in the transcript, and nothing
  about a delivery is written into a conversation's log.
- the loop and the per-attempt bound are not this ticket: the 500ms walk over the metas and the 10s
  `RequestTimeout` are untouched.
- README's delivery paragraph states the seven attempts, their waits and the cumulative offsets, and
  no longer documents `delivery.window`.
- the record keeps its shape and meaning: `status`, `attempts`, `updated_at` and `last_error` behave
  as `deliver-choice-answers-0099577f` left them, the answer stays in the transcript, and nothing
  about a delivery is written into a conversation's log.
- the loop and the per-attempt bound are not this ticket: the 500ms walk over the metas and the 10s
  `RequestTimeout` are untouched.
- README's delivery paragraph replaces the `1s, 2s, 4s, 8s, 16s and then every 60s until
  delivery.window` sentence with the doubling ladder, the clamp, and the resulting attempt count.

## Plan

One table of waits in `internal/delivery`, indexed by the attempt count already on the record - which
is what makes a restart resume for free - with the length of the table taken from `delivery.attempts`
and each wait capped at 10 minutes. Exhaustion is then "the index ran off the end of the allowed
waits", which is a count comparison rather than a clock comparison.

Delete the window constant, its `internal/config` default and its mirror test in the same commit that
adds the count, so nothing is left reading a value that no longer shapes anything. Validation of the
count belongs where the rest of the config's bounds are validated, so a bad value fails at startup
like every other bad value rather than at the first delivery.

The knob doubles as the manual path to the same proof: setting `delivery.attempts: 2` in a real
config, answering an offer with the source down, and watching `meta.deliveries` reach `held` in
three tries is a minute and a half of patience rather than sixteen, and README should say so in one
line next to the key so the next person knows the knob exists for that reason.

Out of scope, deliberately: jitter between attempts, per-source or per-offer overrides, and making
the ladder's shape - not just its length - configurable.

_Agents append their results here as they work._

---

# coder - 76549dc01179

## Delivery ladder: doubling to seven attempts, `delivery.attempts` replacing `delivery.window`

Branch `delivery-ladder-doubling-a5f05eef`. Bar green (`go build -o /dev/null ./...`, `go vet ./...`, `gofmt -l .` empty, `go test -count=1 ./...` all packages ok). Tree left uncommitted.

### What changed

**`internal/delivery/delivery.go`** — the ladder is now a schedule rather than a window:

| | old | new |
|---|---|---|
| waits | 1s, 2s, 4s, 8s, 16s, then 60s forever | 15s, 30s, 60s, 120s, 240s, 480s (doubling, no plateau) |
| attempts | as many as fit in `Window` (15m) | 7: the immediate try + `Attempts` (6) retries |
| cumulative | ends on whatever the window left | 0, 15, 45, 105, 225, 465, 945 s |
| exhaustion | `scheduledWait >= Window` (a clock) | `attempts > n.Attempts` (a count) |

- `FirstWait = 15s`, `MaxWait = 10m`, `DefaultAttempts = 6`, `MaxAttempts = 20`; `BaseWait`/`StepWait`/`Window`/`DefaultWindow`/`scheduledWait` gone.
- `delayAfter(failures)` doubles from 15s and clamps at 10m; the clamp fires first at the 7th wait (960s → 600s), so **no default-ladder wait is touched by the cap** (longest default wait: 480s).
- `Notifier.Window` → `Notifier.Attempts` (`New` sets `DefaultAttempts`; 0 is a real count, not "unset").
- `CheckAttempts(count)` refuses `<0` and `>MaxAttempts` naming `delivery.attempts` and the value, quoting `LadderLength(MaxAttempts)` (~2h36m) rather than a hand-written number. A negative is refused, not 0.
- `ranOut` is a count and not a clock, so a restart resumes at the rung the record's own attempt count says is next. `Redeliver` semantics untouched: one forced try, a failed one stays `held`, no ladder restart. Tick (500ms) and the 10s per-request timeout unchanged; nothing about the log-write rules changed.

**`internal/config/attempts.go` (new)** — `Attempts`, a presence-aware value type (`retries`, `written`). A bare `int` could not tell `attempts: 0` from an absent key, and this loader's rule is "a written zero is no value". It also avoids the `mergeFile` trap: with an `int`, a file whose entire content was `delivery: {attempts: 0}` would have compared equal to `Config{}` and been refused as an empty document. Refuses non-counts (text, fractions, overflow) and negatives at load, naming `delivery.attempts`; bounds of the ladder are deliberately *not* this package's business.

**`internal/config/config.go`** — `DefaultDeliveryWindow` → `DefaultDeliveryAttempts = 6`; `Delivery.Window Duration` → `Delivery.Attempts Attempts` (`yaml:"attempts"`); `Default()` uses `AttemptsOf(...)`; merge tests `Written()` so `attempts: 0` survives. `delivery.window` is gone, not repurposed — `KnownFields(true)` makes it an unknown key naming `window`.

**`main.go`** — `serve` calls `delivery.CheckAttempts(cfg.Delivery.Attempts.RetriesOrDefault())` alongside the model and `compaction.method` checks (before the data dir is opened and before the router is asked); wiring sets `notifier.Attempts`.

**`README.md`** — ladder documented with both the waits and the cumulative offsets through 945s, `delivery.attempts` (default 6, `0` = one try then held), the 10-minute cap and why it never binds on the default, the startup refusal of out-of-range counts, and the note that `attempts: 0` is the one key where a written zero is a value. Sample config now shows `delivery:\n  attempts: 6`.

### Tests

`internal/delivery/delivery_test.go` — replaced the two window tests and the window-shaped restart test:

- `TestTheDefaultLadderIsSevenAttemptsAtTheTabledOffsets` — walks the ladder with the injected clock, asserting each attempt's record stamp against the cumulative column (0…945s), pending until the 7th failure, then `held` at 7 attempts, and that **no eighth attempt exists** (neither at the wait a 7th retry would have had nor an hour later).
- `TestEveryWaitIsExactlyDoubleTheWaitBeforeIt` — derives the waits from the times attempts actually arrived (walking 1s at a time), asserts `wait[i] == 2·wait[i-1]`, no equal consecutive waits, last wait 480s, and that 60s appears exactly once — the plateau is gone, not merely shorter.
- `TestEveryWaitIsCappedAtTenMinutesAndTheDefaultLadderNeverMeetsTheCap` — each default wait equals its uncapped doubled value and is under `MaxWait`; 960s is the first wait the ceiling replaces; waits past `MaxAttempts` still bounded; `LadderLength(6) == 945s`.
- `TestAttemptsTwoIsThreeTriesAtFifteenAndFortyFiveSecondsThenHeld` — 0/15s/45s then `held`, checked one second short of each due time.
- `TestAttemptsZeroIsOneImmediateAttemptAndThenHeld` — one request, `held`, nothing retried on further ticks, the answer still in the log and still redeliverable: with the source back, the forced attempt lands as attempt 2 (**held → manual redeliver → delivered with no real sleep**).
- `TestCheckAttemptsRefusesWhatTheLadderWillNotRun`, `TestARestartResumesTheLadderAtTheWaitTheRecordIsOn` (6 attempts deep resumes at the 480s rung and holds there; 1 deep resumes at 15s — so the number comes from the record, not a fresh timer).
- Idempotency-key test now walks the real first two rungs; synthetic held counts use `DefaultAttempts+n`.

`internal/config/config_test.go` — defaults table pins `delivery.attempts` == `DefaultDeliveryAttempts` and that it reads as written; key test covers a set value, an empty value leaving six standing, `0` kept (both `Retries()` and `RetriesOrDefault()`), the two-document `attempts: 0` merge case, refusals naming the key (and the value for `-3`), and a large count loading untouched for startup to refuse. Unknown-key table gains `delivery.window: 15m` → error naming `window`.

`main_test.go` — `TestServeRefusesAnAttemptCountItWillNotRun`: refuses `-1`, `MaxAttempts+1` and `300` naming key and value and makes no data dir; `0`, `1`, `6` and `20` all start (0 proving a written zero was not lost to an unset int).

`internal/server/` — the log-cleanliness test uses `Attempts = 0` (held without a real wait; the rungs are covered in `internal/delivery`), redeliver tests hold at `DefaultAttempts+1`; helper comment says "clock and attempt count".

### Preserved

Immediate first attempt; `held` manual-retry semantics (one forced try, failure stays `held`, 409 on concurrent attempts, 404 with nothing to force); no delivery state in conversation logs (still asserted: 2 entries, no "deliver" text, before and after failing); no long real sleeps — full suite ~7s for `internal/server`, ~0.6s for `internal/delivery`.

### Files

```
M  README.md
M  internal/config/config.go
A  internal/config/attempts.go
M  internal/config/config_test.go
M  internal/delivery/delivery.go
M  internal/delivery/delivery_test.go
M  internal/server/delivery_test.go
M  internal/server/helpers_test.go
M  main.go
M  main_test.go
```

---

# review - 6a14be8113e3

## Review: delivery ladder doubling — **take it as it stands.**

The ladder, the knob, the hold, and the config migration are all correct, the tests cover what the ticket pinned, and the tree builds and passes clean. Three small notes at the end, none blocking.

### What I ran (nothing that writes files)

- `go build -o /dev/null ./...` — clean
- `go vet ./...` — clean
- `gofmt -l .` — empty
- `go test -count=1 ./...` — all packages ok (root 14.9s, server 9.7s, delivery 0.9s — no real ladder-length sleeps anywhere)
- targeted `-v` runs of every new/renamed test in `internal/delivery`, `internal/config`, and `TestServeRefusesAnAttemptCountItWillNotRun` — all pass, names as submitted
- `-race`: cannot run here (no C compiler; `-race` needs cgo). Nothing in the diff touches locking, and the injected clock carries its own mutex, so this is a gap in my verification, not a known problem.
- `check.sh`: needs a live router (`ORCMAN_CHECK_BASE_URL`); out of scope for this ticket either way.
- **Tree confirmed byte-for-byte unchanged** after all runs (`git diff` + `git status --porcelain` + md5 of the new file compared against a snapshot taken before the first command). No formatter, fixer, or dependency command was run.

### Acceptance criteria, one at a time

1. **Seven attempts at 0/15/45/105/225/465/945s, test asserts exactly that table** — met. `TestTheDefaultLadderIsSevenAttemptsAtTheTabledOffsets` walks the ladder on the injected clock, checks each attempt's `updated_at` against the cumulative column, and asserts attempt 7 lands at 945s *past* the old 900s window. The old window test (with its twentieth attempt at 871s) is deleted — confirmed in the diff.
2. **Doubling derived, ratio pinned** — met. `TestEveryWaitIsExactlyDoubleTheWaitBeforeIt` derives waits from the times attempts actually arrived (walking the clock 1s at a time), asserts `wait[i] == 2·wait[i-1]`, no equal consecutive waits, last wait 480s. It pins "true doubling" rather than eyeballing the table.
3. **Nothing truncated, no flat plateau** — met. The test names the sixth wait as 480s explicitly, and counts 60s occurrences as exactly one — correct reading of the ticket's ambiguous "the ladder contains no `60s` step" (the ticket's own table has 60s as the third rung; what must not exist is a *run* of them).
4. **No eighth attempt; held survives; redeliver forces exactly one** — met. Same test walks a further `delayAfter(7)` *and* an hour with the count frozen at 7; `TestRedeliverForcesOneAttemptAndReports` shows a failed forced attempt staying `held` with the count incremented and the loop then leaving it alone. `Redeliver`'s code path is untouched by the diff.
5. **Restart resumes, test name says so** — met. `TestARestartResumesTheLadderAtTheWaitTheRecordIsOn`: a seeded 6-attempt record waits the 480s rung (not due at +15s) in a fresh notifier over the same root and then holds at 7; a 1-attempt record waits 15s. The wait comes from `due()` → `delayAfter(rec.Attempts)`, i.e. from the record, not process memory.
6. **`delivery.window` gone, not repurposed** — met. `git grep` finds no `Window`/`DefaultWindow`/`DefaultDeliveryWindow` anywhere in delivery or config code, no README mention, and `config.yaml` never had one. A file still setting it dies under `KnownFields(true)` like any unknown key, with a new table entry in `TestUnknownKeyIsAnErrorNamingTheKey` asserting the error names `window`. No special case.
7. **`delivery.attempts` drives the schedule; `attempts: 2` = 0/15/45 then held** — met. `TestAttemptsTwoIsThreeTriesAtFifteenAndFortyFiveSecondsThenHeld` checks one second *short* of each due time and exactly on it, so the count demonstrably drives the rungs.
8. **held reachable without 45 real seconds; injected-clock seam** — met in substance; see nit 1 for the one literal deviation. The `Now` seam pre-existed from `deliver-choice-answers-0099577f` (confirmed at `HEAD:internal/delivery/delivery.go`); tests control only the clock, the durations stay production-computed.
9. **`attempts: 0` = one immediate try then held, no clock at all** — met. `TestAttemptsZeroIsOneImmediateAttemptAndThenHeld` runs with `nil` clock (real time), asserts one request, held, nothing retried on further ticks, answer still in the log, and the held one forced `delivered` as attempt 2 with the source back.
10. **Negative and over-bound refused at startup naming key and value; bound and reason in the comment** — met. `CheckAttempts` names `delivery.attempts` and the value both ways; `serve` calls it after the model and compaction checks, before the data dir opens and before the router is asked (`main.go:316-323`); `TestServeRefusesAnAttemptCountItWillNotRun` refuses -1, 21, 300 (making no data dir) and starts on 0, 1, 6, 20. `MaxWait`/`MaxAttempts` comments carry the runaway-doubling reason, and the refusal quotes `LadderLength(20)` rather than a hand-written number.
11. **No wait over 10 minutes; cap never touches the default** — met. `delayAfter` doubles from 15s and clamps at 600s (first replaced value 960s at the 7th wait; no overflow risk since it returns at first crossing); `TestEveryWaitIsCappedAtTenMinutesAndTheDefaultLadderNeverMeetsTheCap` pins each default wait equal to its uncapped doubled value, all under `MaxWait`, plus `LadderLength(6) == 945s`, and bounded waits even at 300/1000 failures. I hand-checked the loop: waits are 15/30/60/120/240/480, capped from 960 on.
12. **Record shape and log cleanliness preserved** — met; the refused-connection test still asserts a 2-entry log with no delivery text, and `internal/server`'s log-cleanliness test still runs (adapted to `Attempts = 0` so held arrives without a wait — the rungs are covered in `internal/delivery`).
13. **500ms walk and 10s `RequestTimeout` untouched** — met; both constants and `Run`/`Tick` cadence are unchanged in the diff.
14. **README** — met. The delivery paragraph names seven attempts, the six waits, and the cumulative 0…945s; the sample config shows `attempts: 6`; the startup-refusal paragraph covers negative and past-20; no `delivery.window` mention survives anywhere.

### Correctness

The exhaustion rule is genuinely a count (`ranOut: attempts > n.Attempts`), which is what makes restart-resume fall out for free; the ladder-shrink path in `Tick` (retire a pending record already past its count) replaces the old window-shrink path with the right semantics; `due()` reads the wait off the record's own count; forced attempts on a `held` record bypass `ranOut` and stay held on failure. Config presence handling is the subtle part and it's handled well: `attempts: 0` is written-but-zero, so `merge` tests `Written()` instead of nonzero, the second-document `f != Config{}` check still sees `{0,true}` as content (there's a test for exactly that file shape), and an empty value leaves six standing like every other key. `internal/config` still mirrors the default (`DefaultDeliveryAttempts`) with the drift-pinning test retained against `delivery.DefaultAttempts`, matching the compaction convention.

### Scope and style

Every touched file is in scope: the `internal/server` test changes are forced by the deleted `Window` field, `helpers_test.go` is a one-line comment fix for the same, and `attempts.go`'s presence-aware type is justified in its own comment (the bare-int version really would have made a `{attempts: 0}`-only file look empty to `mergeFile` — the reasoning checks out). Style matches the house: long explanatory comments, sentence-named tests, key-naming unmarshal errors mirroring `duration.go`.

### Nits, in fix-it order (none blocking)

1. **`internal/delivery/delivery_test.go` — the whole-lifecycle test is split.** The criterion asks for *one* test at `attempts: 2` walking immediate-fail → 15s-fail → 45s-fail → held → loop-leaves-alone → `redeliver` forces one → delivered with the source back. The implementation splits it: `TestAttemptsTwoIs...` stops at held+loop-stops, and held→forced→delivered is proven in `TestAttemptsZero...` (attempts 0) and the server's `TestRedeliverEndpoint`. Every property is covered somewhere; only the single-narrative-at-2 shape is missing. If tightened, append the redeliver-to-delivered tail to the attempts-2 test after its hour-of-nothing assertion.
2. **README — the plan's one line next to the key is absent.** The Plan asked README to note by the key that `attempts: 2` makes watching a delivery reach `held` a minute-and-a-half of manual patience instead of a quarter of an hour. The sample-config comment documents `0` but not that use for `2`. One comment line at README:415 would close it.
3. **For the next agent, a defense note:** the `MaxWait` comment's "about ninety-one days" (15s·2¹⁹) is *correct*; the ticket's "about 81 days" was the wrong number. Do not "fix" the comment to match the ticket. Similarly the missing blank line in README between the config-refusal paragraph and "What can be missing is worth stating plainly" pre-dates this branch — it is on main too, not this run's doing.

---

# commit - 2becd792183c

## Committed and rebased onto main — done, green on both sides.

### Commit

One commit on `delivery-ladder-doubling-a5f05eef` staging exactly the ten files this task's work touched (the tree matched the coder's reported file list; no build output, scratch files, or editor leftovers were present):

`Replace the delivery retry ladder with doubling waits and delivery.attempts`

- `internal/delivery/delivery.go`, `internal/delivery/delivery_test.go`
- `internal/config/config.go`, `internal/config/attempts.go` (new), `internal/config/config_test.go`
- `internal/server/delivery_test.go`, `internal/server/helpers_test.go`
- `main.go`, `main_test.go`, `README.md`

10 files changed, 877 insertions(+), 178 deletions(-). The message describes the ladder change, the `delivery.window` → `delivery.attempts` migration, the 10-minute cap, and the count-based exhaustion.

### Checks — before and after side by side

The project's instructions are the Go checks (`check.sh` needs a live router via `ORCMAN_CHECK_BASE_URL` and is out of scope for this ticket, as the review also noted).

| Check | Before rebase (commit on old base) | After rebase (commit on main's tip) |
|---|---|---|
| `go build -o /dev/null ./...` | ok | ok |
| `go vet ./...` | ok | ok |
| `gofmt -l .` | empty | empty |
| `go test -count=1 ./...` | **all packages ok** | **all packages ok** |

**Passed before, passed after.** main had moved ahead of the branch base (it brought in single-user login and the session-free static assets), but the rebase applied the single commit cleanly — **no conflicts** — and nothing regressed semantically either: the new `orc.man/internal/auth` package's tests pass alongside, and root/server/config/delivery all pass on the rebased tree.

### Where the branch ended

- `git log --oneline -3`: `47fc503 Replace the delivery retry ladder…` → `12472cc Serve the manifest, worker script and icon without a session` → `c91373e Merge branch 'single-user-login-e5a40d7f'`
- `git merge-base --is-ancestor main HEAD`: true — exactly this task's one commit sits on main's current tip (`12472cc`).
- Working tree clean; no rebase in progress; nothing pushed, no force, no history before this run rewritten.

Nothing was dropped or resolved by hand — the rebase needed no conflict decisions.
