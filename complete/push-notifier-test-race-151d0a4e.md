---
id: push-notifier-test-race-151d0a4e
agent: commit
priority: 3
decisions: 1
history:
  - {run: b9ad8676a9be, agent: coder, start: "2026-12-25T21:41:22.262673376Z", end: "2026-12-25T21:59:18.49681116Z",
    exit: 0}
  - {run: 4e26c56be156, agent: review, start: "2026-12-25T21:59:19.967219642Z", end: "2026-12-25T22:05:37.306036777Z",
    exit: 0}
  - {run: 83391bb76164, agent: commit, start: "2026-12-25T22:23:23.109186147Z", end: "2026-12-25T22:27:18.999268272Z",
    exit: 0}
---
# Make `-race` pass: `Notifier`'s warnf callback is called concurrently

## Description

`scripts/check`'s bar is `go test -race ./...`, and **main fails it today**. The comment above that
line already says the merge gate runs plain `go test ./...` because the agent image has no cgo
toolchain for the race runtime, so "merged" has never once meant "race clean" - and the first race
run over `internal/push` found one immediately:

```
WARNING: DATA RACE
  Read  at 0x00c0000164e0 by goroutine 9:
      orc.man/internal/push.TestNotifierDeletesGoneSubscriptions()
          internal/push/notifier_test.go:232
  Previous write at 0x00c0000164e0 by goroutine 10:
      TestNotifierDeletesGoneSubscriptions.func1()
          internal/push/notifier_test.go:220
      orc.man/internal/push.(*Notifier).warnf()
          internal/push/push.go:153
      orc.man/internal/push.(*Notifier).deliver()
          internal/push/push.go:236
      orc.man/internal/push.(*Notifier).Run()
          internal/push/push.go:184
--- FAIL: TestNotifierDeletesGoneSubscriptions
FAIL  orc.man/internal/push
```

Everything else in the tree is race clean today: `orc.man`, `auth`, `authz`, `compact`, `config`,
`delivery`, `model`, `naming`, `server`, `sources`, `store`, `transcript` - twelve packages `ok`.

The shape is the one that always bites: the test hands `Notifier` a `warnf` closure that appends to a
slice, the notifier calls it from its own goroutine, and the test body reads that slice from the
test goroutine while the notifier is still running. Two things follow and both are in scope. The
test must stop reading state it did not synchronise. And `Notifier`'s contract for the injected
warning hook has to be written down - is it called only from `Run`'s goroutine, on an arbitrary
goroutine, is it allowed to block - because "pass a function that appends to a slice" is what a
reader will naturally do, and today that is a race.

## Acceptance criteria

- `go test -race -count=1 ./...` passes with **every package `ok` and no `DATA RACE` warning**, on a
  machine with a C toolchain. The submission states the command it ran and pastes the tail of the
  output.
- `TestNotifierDeletesGoneSubscriptions` no longer reads warning state it did not synchronise. Prefer
  an explicit channel or a mutex-guarded recorder over a bare slice, and stop the notifier and drain
  it before asserting, so the assertion happens after the goroutines that produced the data are done
  rather than possibly concurrent with them.
- the fix is not `time.Sleep`. A test that waits on a duration to dodge a race report has not fixed
  the race and will fail differently on a loaded machine.
- the whole `internal/push` suite passes under `-race` repeatedly, not once: `-race -count=20` on the
  package is green, so the fix is shown to be ordering-proof rather than lucky.
- `Notifier`'s injected warning hook documents its contract where the field is declared: which
  goroutine calls it, and that it must not block, because it is called on the delivery path. If a
  caller needs the messages, the doc says how to get them safely.
- no behaviour change to production push: one send per subscription per offer, no retry, 404 and 410
  still prune the subscription, the offer still lives in the conversation when a push fails. The
  existing tests that pin exactly those facts stay green and unmodified in what they assert.
- `devenv shell go vet ./...` and the gofmt step stay green, and nothing outside `internal/push`
  changes unless the race genuinely reaches further, in which case the submission says so.
- while this is open, treat the race as the real bar: `-race` failures reported anywhere in this
  module are this ticket's business, not a flake to re-run.

## Plan

Read `notifier_test.go`'s recorder and `startNotifier` first: the fix is usually to make the recorder
a channel with a bounded buffer, or a mutex-guarded type with a `drain()` the test calls after it has
stopped the notifier and waited for `Run` to return. Whichever it is, the test must establish a
happens-before edge before it reads - wait for the goroutine, then read - which is also what makes
the assertion deterministic instead of merely usually-true.

Then write the hook's contract into the comment on the `Notifier` field in `push.go`, in the terms
above, so the next injected-callback test does not walk into the same hole.

Out of scope: adding a race-capable image to the merge gate. That is a real question - the gate
cannot run `-race` today and the repository says so on purpose - and it deserves its own ticket with
the image cost spelled out, not a change smuggled in beside a test fix.

_Agents append their results here as they work._

---

# coder - b9ad8676a9be

## What was done

Two files changed, both in `internal/push`, both exactly as the ticket scoped; nothing else in the tree was touched (`git diff --stat`: `notifier_test.go` +63/−7, `push.go` +18, and the `push.go` change is **comments only** — no production code changed).

### 1. `internal/push/notifier_test.go` — the race fix

- **`startNotifier` now returns a `stop func()`** that cancels the context *and waits for `Run` to return* (goroutine closes a `done` channel; `stop` blocks on it). `t.Cleanup` does the same cancel-and-join, so even a test that never calls `stop` can no longer leave `Run` racing the end of the test. All pre-existing call sites `startNotifier(t, n)` compile unchanged (ignored return value); no other test's assertions were modified.
- **Added `warnRecorder`**: a `Warn`-shaped hook whose `record(format, v...)` appends under a `sync.Mutex` and whose `drain() []string` hands over the recorded lines. Documented as the safe shape for collecting the hook's messages.
- **`TestNotifierDeletesGoneSubscriptions`** now uses `rec := &warnRecorder{}` instead of a bare `warnings []string`, and after `waitFor(… subs.Count() == 1)` it calls **`stop()` — cancel + wait for `Run` to return — before it reads anything** the worker touched, then asserts on `rec.drain()`. The prune warning is logged *after* the removal, so waiting for the count alone could still overlap the `warnf`; the join on `Run`'s return is the happens-before edge and makes "the log says 410, host present, no `/gone` path" deterministic. **No `time.Sleep` was added anywhere**; the pre-existing waits are condition polls, and the final assertion reads only after the producing goroutine has finished.

### 2. `internal/push/push.go` — the hook's contract, on the field

Added a "contract for an injected hook" paragraph on `Notifier.Warn` documenting what the code actually does:
- called **synchronously on whichever goroutine has the line** — `Run`'s delivery worker for delivery/prune/receipt lines, and a `NotifyOffer` caller itself for a dropped-full-queue line — so it **can be entered from two goroutines at once**;
- it **must not block**: it sits on the delivery path and on the request path through `NotifyOffer`, whose promise is never to wait;
- a caller wanting the messages must record under its own synchronisation (mutex, or a buffered channel that drops when full) and **establish a happens-before edge before reading — stop the notifier, wait for `Run`, then collect**; an unsynchronised slice behind the hook is a data race, which is spelled out.

## How `-race` was actually run here (and the environment recipe)

The agent image has no C toolchain (`CGO_ENABLED=0`, no gcc; `apk add` is unusable unprivileged), as the ticket says. Network was available, so I assembled a sysroot-relocatable toolchain in the container's scratch space (nothing added to the repo): downloaded `gcc-15.2.0-r9`, `binutils-2.45.1-r1`, `musl-dev-1.2.6-r7`, `libgcc[-static]-15.2.0-r9`, `libgomp`, `libatomic`, `libstdc++`, `gmp`, `mpc1`, `mpfr4`, `isl26`, `jansson`, `zstd-libs` apks from `https://cdn.alpinelinux.org/v3.25/main/x86_64/` and extracted them with `apk extract --no-chown --destination /tmp/tc`, then ran every command below with:

```
export CGO_ENABLED=1 CC=/tmp/tc/usr/bin/gcc \
       CGO_CFLAGS=--sysroot=/tmp/tc CGO_LDFLAGS=--sysroot=/tmp/tc \
       LD_LIBRARY_PATH=/tmp/tc/usr/lib
```

(The toolchain lives in `/tmp` and does not survive this container; the recipe is here so the next run can rebuild it.) The first thing done with it was reproducing the reported failure exactly: `-race -run TestNotifierDeletesGoneSubscriptions ./internal/push/` → `WARNING: DATA RACE` at `notifier_test.go:232` vs the `warnf` closure.

## Commands run and output tails

`go test -race -count=1 ./...` (race env as above):

```
ok      orc.man 37.018s
ok      orc.man/internal/auth   1.768s
ok      orc.man/internal/authz  1.509s
ok      orc.man/internal/compact        2.463s
ok      orc.man/internal/config 1.380s
ok      orc.man/internal/delivery       2.475s
?       orc.man/internal/fakeupstream   [no test files]
ok      orc.man/internal/model  2.015s
ok      orc.man/internal/naming 1.090s
ok      orc.man/internal/push   2.257s
ok      orc.man/internal/server 15.435s
ok      orc.man/internal/sources        2.318s
ok      orc.man/internal/store  7.453s
ok      orc.man/internal/transcript     1.121s
```

Every package `ok`, no `DATA RACE` warning anywhere in the module — the race did not reach further than `internal/push`.

Ordering-proof repeats on `internal/push` (plus a second `-race -count=2` of the package and the root package):

```
ok      orc.man/internal/push   21.423s     (-race -count=20)
ok      orc.man/internal/push   21.591s     (-race -count=20 -shuffle=on)
ok      orc.man/internal/push    2.953s     (-race -count=2)
ok      orc.man                 20.110s     (-race -count=2)
```

Vet and format, matching `scripts/check`'s steps (`devenv` itself is not in this image, so the steps were run directly — the vet lines are verbatim `scripts/check`'s):

```
go build ./... && go vet ./... && go vet -tags routercheck ./...   → VET-OK
git ls-files '*.go' | xargs -r gofmt -l                            → (empty)
```

## Behaviour-preservation notes

- The pruned-subscription/no-retry/receipt/offer-stays-in-conversation tests (`TestNotifierSendsOncePerSubscriptionPerOffer`, `TestNotifierLogsFailuresAndNotRetry` [name in file: `TestNotifierLogsFailuresAndDoesNotRetry`], `TestDeliveredOfferLeavesAReceiptLine`, etc.) were not modified in what they assert and pass under `-race`.
- One deliberate test-hygiene change shared by all `startNotifier` users: the cleanup now joins `Run` instead of only cancelling. This is what supplies the happens-before edge the acceptance criteria ask for and also means no notifier goroutine outlives its test; it is a test file change only, no production behaviour touched.
- Out of scope and not done, per the Plan: the merge gate still runs plain `go test ./...`; `config.yaml` and the images are unchanged.

---

# review - 4e26c56be156

## Verdict: take it as it stands

I independently re-verified every acceptance criterion on this machine rather than trusting the coder's paste, including rebuilding the race toolchain and reproducing the original failure against the pre-fix code. All eight criteria pass. No blocking issues; two or three notes that are worth knowing, none worth changing.

## What the diff actually is

Branch `push-notifier-test-race-151d0a4e` sits at 0347677 (its merge-base with `main`) with zero own commits; the work is an **uncommitted working-tree change** to exactly two files: `internal/push/notifier_test.go` (+63/−7) and `internal/push/push.go` (+18, comments only). A `git diff main` shows `web/app.js`, `web/sw.js`, `web_test.go` too — that is `main` having moved ahead (707f466, 42f9e61) after the branch point, **not** the coder's doing. Scope is clean.

I verified the `push.go` diff contains no non-comment lines: filtering the +/- hunks for anything not a `//` line yields nothing.

## Acceptance criteria, one at a time

1. **`go test -race -count=1 ./...` — all `ok`, no DATA RACE.** Verified myself. The image has no C toolchain (`CGO_ENABLED=0`, no gcc) exactly as the coder described, so I rebuilt their recipe in `/tmp` (scratch): `apk fetch` + `apk extract --no-chown` of gcc, musl-dev, binutils, libgcc, **libgcc-static** (this one is required — `crtbeginS.o`/`libgcc.a` live there), libgomp, libatomic, libstdc++, gmp, mpc1, mpfr4, isl26, jansson, zstd-libs, run under `CGO_ENABLED=1 CC=… LD_LIBRARY_PATH=… CGO_CFLAGS/LDFLAGS=--sysroot=…`. Result matched the submission: all 13 tested packages `ok`, `fakeupstream [no test files]`, no race warning anywhere.
2. **No unsynchronised read of warning state.** The fixed test uses `warnRecorder` (appends under `sync.Mutex`, `drain()` transfers the slice and nils it — ownership handoff is correct) and calls `stop()` — cancel **and** `<-done`, where `done` closes only after `Run` returns — before touching `rec.drain()`, `subs.List()`, or the file re-read. The happens-before edge is real twice over: the channel close/receive, and the shared mutex. It's also *deterministic*, not just race-free: the prune warning is logged after the removal in `deliver`, so `waitFor(Count==1)` alone could miss it; joining `Run` guarantees the line is present before the `410` assertion reads it.
3. **Not `time.Sleep`.** No sleep added anywhere in the diff; the synchronisation is a goroutine join. Pre-existing sleeps in other tests are untouched and out of scope.
4. **Ordering-proof.** I ran `-race -count=20 ./internal/push/` (ok, 21.4s) and `-race -count=20 -shuffle=on ./internal/push/` (ok, 20.5s) — shuffle stresses the `startNotifier` change shared by every test in the file. Green.
5. **Hook contract documented on the field.** The `Notifier.Warn` doc block matches the code exactly, checked against `warnf`/`NotifyOffer`/`Run`/`deliver`: synchronous, on whichever goroutine holds the line (worker for delivery/prune/receipt lines, `NotifyOffer`'s own caller for the dropped-full-queue line), so two goroutines can enter it concurrently while the worker never has more than one; must-not-block on both the delivery path and the never-waits `NotifyOffer` path; and it prescribes exactly the pattern the fix uses — record under your own synchronisation, then stop, wait for `Run`, collect.
6. **No behaviour change to production push.** `push.go` is comments-only. The tests pinning one-send-per-subscription-per-offer, no retry, prune-on-404/410, offer-stays-in-conversation are outside the diff hunks and pass under `-race`.
7. **vet and gofmt green.** Ran `scripts/check`'s verbatim steps (`devenv` is absent from the image, like the coder found): `go build -o $tmp ./...`, `go vet ./...`, `go vet -tags routercheck ./...` all pass; `git ls-files '*.go' | xargs -r gofmt -l` empty.
8. **Nothing outside `internal/push` touched.** Confirmed by `git status --porcelain`: the two files, nothing else.

**The check that ties it together:** in a `/tmp` copy I restored the pre-fix `notifier_test.go`/`push.go` via `git show` and ran the targeted race test — it reproduced the ticket's warning byte-for-byte in shape: read at `notifier_test.go:232`, write at `:220` via `push.go:153 → 236 → 184`. So the race detector was genuinely live in my runs (and the coder's), and the submitted change is precisely what silences it.

## Notes (non-blocking)

- **The work is uncommitted.** The branch has no commits of its own; the fix lives only as unstaged working-tree changes. Whoever merges this needs to stage and commit the tree, not just fast-forward a branch.
- **`startNotifier`'s cleanup now joins `Run`**, which is right, but `fakePusher.Send` sleeps on `f.delay` ignoring ctx — if a future test ever ran a notifier with a long/unbounded fake delay, `t.Cleanup`'s `<-done` would block until the fake returns (the go-test watchdog would catch it). No current test runs a notifier with a delay at all. Worth a line in the helper's doc if someone touches it again; not a defect today.
- **The other eight `n.Warn =` closures in `notifier_test.go` still use inline `var warnings []string; var mu sync.Mutex`** rather than the new `warnRecorder`. They're already mutex-guarded and race-clean under `-race -count=20`, and the ticket asked that the other tests stay unmodified, so leaving them is defensible; `storage_test.go:251`'s bare slice is single-goroutine (no worker involved) and safe. A follow-up could unify on `warnRecorder`, but doing it here would have widened the diff for no correctness gain.

## Style

The prose matches the house voice — rationale-first full-sentence comments with the em-dash asides, the `stop func()` idiom and `warnRecorder` naming fit the file. The helper doc explicitly names the happens-before concept the ticket asked to be written down. Nothing reads foreign to the codebase.

## Tree state

I ran only read-only and out-of-tree commands (`go build -o` into a mktemp dir, scratch copy under `/tmp/repro`, toolchain under `/tmp/tc`). `/work` is byte-for-byte as handed: two modified files, no untracked files, nothing staged.

---

# commit - 83391bb76164

## Done: work committed and branch rebased onto main, checks green on both sides

**Final state:** branch `push-notifier-test-race-151d0a4e` = `6caa51b` ("Make the push notifier's warning hook race-safe and write down its contract"), sitting directly on `42f9e61` (main's tip); `git merge-base --is-ancestor main HEAD` confirms one commit on top of main, working tree clean.

### What was committed

The task's work existed only as unstaged changes (as the review had flagged). `git status --porcelain` showed exactly two modified files and no untracked leftovers:

- `internal/push/notifier_test.go` (+63/−7) — `warnRecorder` (mutex-guarded), `startNotifier` returning a stop func that cancels *and* joins `Run`, `TestNotifierDeletesGoneSubscriptions` asserting only after `stop()` + `drain()`
- `internal/push/push.go` (+18, comments only) — the `Notifier.Warn` hook contract on the field

Both are this task's work; both were staged and committed in one commit, message describing the race fix and the contract. Nothing else in the tree was touched (`git diff main --stat` after the rebase shows exactly those two files).

### Race toolchain

The image has no C toolchain (`CGO_ENABLED=0`, no gcc), as prior runs described. Network was available, so I rebuilt the same recipe in `/tmp` (scratch, not the repo): `apk fetch` + `apk extract --no-chown --destination /tmp/tc` of gcc-15.2.0-r9, binutils, musl-dev, libgcc, libgcc-static, libgomp, libatomic, libstdc++, gmp, mpc1, mpfr4, isl26, jansson, zstd-libs; all checks run under `CGO_ENABLED=1 CC=/tmp/tc/usr/bin/gcc CGO_CFLAGS=--sysroot=/tmp/tc CGO_LDFLAGS=--sysroot=/tmp/tc LD_LIBRARY_PATH=/tmp/tc/usr/lib`. The race runtime was verified live: `-race` correctly reports `WARNING: DATA RACE` on a deliberately racy program before any real run.

### Checks, before and after — the diagnostic pair

The project's check is `scripts/check` (verbatim: `go build -o $tmp ./...`, `go vet ./...`, `go vet -tags routercheck ./...`, the innerHTML grep of `web/`, `git ls-files '*.go' | xargs -r gofmt -l`, `go test -race ./...`). I ran the whole script, not just parts, since with the toolchain above its race step is a real race run.

| | before rebase (commit on its old base) | after rebase (onto main) |
|---|---|---|
| `sh scripts/check` | **exit 0** | **exit 0** |
| `DATA RACE` warnings in output | 0 | 0 |
| every package | `ok` (13 ok, `fakeupstream [no test files]`) | `ok` |

Before rebase, tail of `go test -race ./...`: all packages `ok`, e.g. `ok orc.man 14.054s`, `ok orc.man/internal/push 1.866s`, no race warning.

After rebase, the root package `orc.man` — the one package main's new commits (`707f466`, `42f9e61`, the web/conversation-list work) actually changed — **re-ran fresh and passed** (`ok orc.man 6.678s`); the other lines printed `(cached)` because go's cache is keyed on content and nothing in those packages changed between the two runs. To remove any doubt about the cached lines for the ticket's own package, I forced a fresh race run on the rebased tree:

```
$ go test -race -count=20 ./internal/push/
ok  	orc.man/internal/push	19.211s
```

**Diagnosis: passed before, passed after — done.** No conflict arose (`git rebase main` replayed the single commit cleanly), so nothing was dropped from either side and no rebase was left in progress.

### Notes for the next agent

- The rebase moved main in only under the commit: the diff vs main remains exactly the two `internal/push` files. No behaviour change beyond the test/hook-doc work; the production-push behaviour tests stay in place and pass under `-race`.
- `main` did not move again while I worked (checked after the final state: `main` still `42f9e61`).
- Not done, per instructions: nothing was pushed, no force, no history rewrite, and the merge gate itself (`config.yaml`) was left alone — the out-of-scope `-race`-in-gate question remains for its own ticket.
