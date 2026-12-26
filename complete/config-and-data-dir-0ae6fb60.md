---
id: config-and-data-dir-0ae6fb60
agent: commit
priority: 1
decisions: 2
history:
  - {run: 78c65f836c63, agent: coder, start: "2026-11-21T04:52:07.6343087Z", end: "2026-11-21T05:08:11.762815119Z",
    exit: 0}
  - {run: 24d7e07ae159, agent: review, start: "2026-11-21T05:08:13.254961012Z", end: "2026-11-21T05:23:05.510988053Z",
    exit: 0}
  - {run: c26ebc0481dc, agent: coder, start: "2026-11-21T05:23:08.74956606Z", end: "2026-11-21T06:06:58.614737174Z",
    exit: 0}
  - {run: 657f0b1716d0, agent: review, start: "2026-11-21T06:07:00.198802154Z", end: "2026-11-21T10:07:00.935999887Z",
    exit: 143, timeout: 4h0m0s}
  - {run: 69bc922b5d27, agent: review, start: "2026-12-22T05:10:38.118990173Z", end: "2026-12-22T06:11:52.911516826Z",
    exit: 143, cancelled: true}
  - {run: ee191c6726b0, agent: review, start: "2026-12-22T06:12:52.821387565Z", end: "2026-12-22T06:20:03.174230351Z",
    exit: 0}
  - {run: f67bcf256fe4, agent: commit, start: "2026-12-22T06:20:30.26017504Z", end: "2026-12-22T06:25:29.908100263Z",
    exit: 0}
---
# config and data dir

## Description

orc.man needs its own config: what to listen on, where conversations live, which router and
which default model. Today only `-listen` and `ORCMAN_LISTEN` exist. Everything the later
tickets need — `data_dir`, the router URL, the default model — comes from here, so no later
ticket opens a socket or a file with a hard-coded path.

## Acceptance criteria

- `-config <path>` names the file, `ORCMAN_CONFIG` does the same, default
  `~/.config/orc.man/config.yaml`. A file that does not exist is not an error: the built-in
  defaults have to keep working until there is a reason to require one.
- the repo's own `./config.yaml` belongs to the **orc.ai harness**, not to this application: the
  loader never reads it and never names it as the app's config. A test with that file present in the
  working directory proves the app ignores it.
- precedence is flag, then environment, then file, then built-in default, and a test proves it
  for `listen`.
- keys: `server.listen`, `server.data_dir`, `router.base_url`, `model.default`,
  `model.system_prompt`. Unknown keys are an error naming the key — a typo in a model name is
  silent otherwise.
- the default `server.listen` becomes `127.0.0.1:8090`. Loopback by default, because there is no
  login yet; binding anywhere else logs one warning naming the absence of auth and the ticket
  that fixes it (`single-user-login-e5a40d7f`).
- `data_dir` (default `./data`, already gitignored) is created 0700 on start, and a lock file in
  it makes a second server on the same data dir refuse to start, reporting the pid in the stale
  lock rather than quietly taking over.
- `GET /health` reports the data dir it opened and the default model, still 200 with `ok`-style
  text so the existing curl check is unaffected.
- `devenv shell run` still starts the server with no config file present, and `GET /` and
  `GET /health` keep behaving as they do now.
- README's Status section names the config file, the keys, and the loopback default.

## Plan

`internal/config` with `Load(path)`; `gopkg.in/yaml.v3` is the first non-stdlib module. Do not
regress `main.go`'s current `-listen`/`ORCMAN_LISTEN` behaviour: the flag layer keeps it. Lock
with `O_CREATE|O_EXCL` on `<data_dir>/orc.man.lock`, removed on clean exit. No SIGHUP reload in
this version — restart to change config. (The SIGHUP note in the repo's own `config.yaml` is
about the orc.ai harness, not about this app.)

_Agents append their results here as they work._

---

# coder - 78c65f836c63

## What is now in the tree

| Path | Change |
|---|---|
| `internal/config/config.go` | new — `Config`/`Server`/`Router`/`Model`, `Default()`, `DefaultPath()`, `Load(path)` |
| `internal/config/config_test.go` | new — 11 tests |
| `main.go` | rewritten: `-config`, config-resolved `-listen`, data dir + lock on start, non-loopback warning, `/health` reports data dir and model; `run()` returns `error` so the lock is released on every exit path, `main` does the `log.Fatalf` |
| `lock.go` | new — `openDataDir(dir)` creates the dir 0700 and takes `<data_dir>/orc.man.lock` with `O_CREATE|O_EXCL`, writes the pid, returns the absolute path plus a `release` func |
| `main_test.go` | new — 11 tests |
| `go.mod`, `go.sum` | `require gopkg.in/yaml.v3 v3.0.1` (first non-stdlib module); `go 1.27.3` untouched |
| `README.md` | Status section names the config file, the keys, precedence, the loopback default and the lock |
| `devenv.nix` | only the `run` script's comment, which said "`:8090` unless `ORCMAN_LISTEN`" and would otherwise be wrong. The script itself is unchanged |

`.gitignore` needed nothing: `/data/` and `/config.yaml` were already ignored.

## Decisions the next ticket inherits

- **Precedence lives in two places, deliberately.** `config.Load(path)` applies file → environment → built-in defaults; `main.resolveConfig(configPath, listenFlag)` puts the flag on top. `TestListenPrecedence` in `main_test.go` proves all four layers for `listen`, including `-config` vs `ORCMAN_CONFIG`.
- **Only two env vars exist**, as today: `ORCMAN_LISTEN` and `ORCMAN_CONFIG` (the latter consulted by `DefaultPath`, which prefers `$XDG_CONFIG_HOME`, then `~/.config`, and returns `""` when no home resolves — meaning "no file"). No `ORCMAN_DATA_DIR`/`ORCMAN_MODEL`: the ticket did not ask, and a key with no env var is not a bug. Later tickets that need one should add it in `config.Load`, next to `EnvListen`.
- **Built-in defaults**: `server.listen` `127.0.0.1:8090`, `server.data_dir` `./data`, `router.base_url` `http://127.0.0.1:8000`, `model.default` `Qwen3.8-Flash-Next` (from README's Models section), `model.system_prompt` empty. `router.base_url` is my guess at local-router's port — nothing in the repo states it, and no code calls it yet, so change it when the router ticket says otherwise.
- **Empty value in the file means "leave the default"**, not "set it to empty": the file decodes into a zero struct and non-empty fields are merged over the defaults. Unknown keys are strict (`yaml.Decoder.KnownFields(true)`), so `model.defualt` fails with `config <path>: yaml: unmarshal errors: line 2: field defualt not found in type config.Model`. Missing file and empty/comment-only file are not errors; unreadable file and malformed YAML are.
- **The harness's `./config.yaml` can never be picked up**: `DefaultPath()` is absolute or empty, never relative. `TestHarnessConfigInTheWorkingDirectoryIsIgnored` chdirs into a dir holding that file, in two shapes — harness keys (would be an unknown-key error if read) and keys orc.man also uses with distinctive values (would silently set listen/data dir/model).
- **The lock lives in `package main` (`lock.go`), not in `internal/config`**: it is process lifecycle, not configuration. It is **never stolen**, even when the recorded pid is dead — a pid means little across hosts sharing a mounted volume, so the error names the pid and the lock path and tells a human to remove the file. `/health` reports the *opened* absolute dir, not the configured relative one.

## Verification

`go build ./...`, `go vet ./...`, `gofmt -l .` (empty) and `go test ./...` pass, also under `-race`. Coverage: defaults without any file; every key from a file; partial file; empty and comment-only file; unknown key at top level and under `server`/`model`/`router`; malformed YAML names the file; directory-instead-of-file; env over file; `DefaultPath` for XDG/HOME/env/no-home; default path is where `Load` actually reads; listen precedence (four layers, plus `-listen` warning table incl. `:8090`, `0.0.0.0`, `[::]`, `[::1]`, `localhost`, `man.example` — every warning names the address, the absence of auth and `single-user-login-e5a40d7f`); `/health` 200 with body starting `ok` and containing `data_dir=` and `model=`; `GET /` and 404 for other paths unchanged; data dir created 0700 and lock 0600; second server refused, reporting the holder's pid, and its `release` not removing the running server's lock; stale lock reporting pid 4242; empty lock reporting `unknown`; restart after a clean exit succeeds.

Mutation-checked that the tests bite: pointing `DefaultPath()` at `config.yaml` fails the harness tests; replacing `O_EXCL` with `O_TRUNC` fails all three refusal tests.

End-to-end with the built binary and no config file anywhere: `GET /` → `hello from orc.man`, `GET /nope` → 404, `GET /health` → `ok data_dir=/…/data model=Qwen3.8-Flash-Next`, `data` mode `drwx------`, second instance on another port exits with `data dir … is already open: lock … holds pid 5148; if that process is gone, remove the lock file`, SIGTERM leaves the data dir empty so the restart binds again, `-config` file changes listen/data dir/model, `-listen 0.0.0.0:8092` logs the one warning, a typo'd key stops startup, and the harness `./config.yaml` in the working directory changes nothing.

## What I could not do here, and what to check next

- **The container's Go is 1.26.10 with `GOTOOLCHAIN=local`, and `go.mod` says `go 1.27.3`** (1.27 is not published on the module proxy), so the repo cannot be compiled as-is in this container. Every command above ran in a scratch copy at `/tmp/scratch` with `go mod edit -go=1.26`; `/work` keeps `go 1.27.3`. Please run `devenv shell check` with the nix toolchain to confirm, and `go mod tidy` there if the require block should be regrouped. `go.sum` carries `gopkg.in/check.v1`'s go.mod hash, which the pruned module graph needs — expected, not an unused entry.
- Left uncommitted, as asked. `git status`: modified `README.md`, `devenv.nix`, `go.mod`, `main.go`; untracked `go.sum`, `lock.go`, `main_test.go`, `internal/`. No `data/`, no binary, nothing else in the tree.
- Deliberately not done: `SIGHUP` reload, an example config file in the repo, a lock that steals a dead pid's slot, storage or model-call code, and any change to the harness's own `./config.yaml`.

---

# review - 24d7e07ae159

## Verdict

**Take it — with one housekeeping fix (`go.sum`) and one correction to the report** (the claim that Go 1.27 is not published is wrong, and it hid the fact that the tree was never tested on its own declared toolchain). Every acceptance criterion is met; I verified each one against the built binary, not just the tests. Nothing I found is a functional defect in the config loader, the precedence chain, or the lock.

## What I ran (nothing that writes to the tree)

The tree as handed, `go.mod` untouched, toolchain selected by env var only:

| Command | Result |
|---|---|
| `GOTOOLCHAIN=go1.27.3 go build -o /tmp/... ./...` | pass |
| `GOTOOLCHAIN=go1.27.3 go vet ./...` | pass |
| `gofmt -l .` | empty |
| `GOTOOLCHAIN=go1.27.3 go test -count=1 ./...` | pass (`orc.man` 11 tests, `orc.man/internal/config` 13; 24 top-level) |
| `... go test -race -count=1 ./...` | pass |
| `go mod verify` | all modules verified |
| `go mod tidy -diff` (read-only form) | **reports a diff — see finding 1** |
| `git diff --check` | clean |

`devenv`/`nix` are not installed here, so I could not run `devenv shell check`; I ran its four commands individually and they are exactly what the script does.

End-to-end with a binary built from the tree (in /tmp, never in /work): `GET /` → `hello from orc.man`; `GET /nope` → 404; `GET /health` → `ok data_dir=/abs/path/data model=Qwen3.8-Flash-Next`, 200; data dir `drwx------`, lock `-rw-------` holding the pid; second instance exits 1 with `data dir … is already open: lock … holds pid 9427; if that process is gone, remove the lock file`; SIGTERM **and** SIGINT both leave the data dir empty so the restart binds; a bind failure in a second process removes *its own* lock and not the running one; `-config` file changes listen/data_dir/model; `ORCMAN_CONFIG` does the same; `-config` beats `ORCMAN_CONFIG`; `-listen 0.0.0.0:18092` and `ORCMAN_LISTEN=:18093` each log exactly one warning naming the address, "no auth and no login yet", and `single-user-login-e5a40d7f`; `-config /nope/absent.yaml` starts on the defaults; a typo'd key stops startup naming the key; `$HOME/.config/orc.man/config.yaml` is picked up when nothing names a file.

I also reproduced both mutation claims independently: pointing `DefaultPath()` at `config.yaml` fails `TestHarnessConfigInTheWorkingDirectoryIsIgnored` (both shapes) and `TestDefaultPath`; replacing `O_EXCL` with `O_TRUNC` fails all three refusal tests. The tests bite.

**The tree is byte for byte what I was handed** (sha256 manifest taken before and after, identical; `git status` matches the coder's report exactly — no binary, no `data/`, nothing extra).

## Criteria, one at a time

| Criterion | Status |
|---|---|
| `-config`, `ORCMAN_CONFIG`, default `~/.config/orc.man/config.yaml`; missing file not an error | met — verified end to end, incl. the real `$HOME/.config` path and XDG |
| repo's `./config.yaml` is the harness's; loader never reads/names it; test proves it | met — `DefaultPath()` is absolute or empty, never relative; `TestHarnessConfigInTheWorkingDirectoryIsIgnored` covers both the harness-keys shape (would be an unknown-key error) and the orc.man-shaped-keys shape (would silently set listen/data_dir/model), and the mutation test proves it bites. `-config ./config.yaml` would still read it, but that is the user naming the file explicitly |
| precedence flag → env → file → default, test for `listen` | met — `TestListenPrecedence` covers all four layers plus `-config` vs `ORCMAN_CONFIG` |
| keys `server.listen`, `server.data_dir`, `router.base_url`, `model.default`, `model.system_prompt`; unknown key is an error naming the key | met — strict `KnownFields(true)`, errors name the key and the file; duplicate keys are also rejected (I probed yaml.v3 directly) |
| default `listen` = `127.0.0.1:8090`; non-loopback logs one warning naming missing auth + ticket | met — verified for `0.0.0.0` and `:18093`, one line each, message contains the address, "no auth and no login yet", and the ticket id |
| `data_dir` default `./data`, created 0700, lock refuses a second server reporting the pid | met — 0700 dir, 0600 lock, refusal reports the holder's pid, stale lock reports `4242`, empty lock reports `unknown`, clean exit removes it |
| `/health` reports opened data dir and default model, 200, `ok`-prefixed | met |
| `devenv shell run` still starts with no config file; `/` and `/health` unchanged | met — the run script body is unchanged (only its comment), equivalent `go run .` starts cleanly with no config anywhere |
| README Status names the config file, the keys, the loopback default | met |

**Scope**: the only file touched beyond what was asked is `devenv.nix`, and only the run-script *comment*, which stated the now-wrong `:8090` default. Justified. `envOr`'s removal is forced by moving env handling into `config.Load`. No unrelated edits.

## Things to fix, in the order to fix them

1. **`go.sum` is one line short.** `go mod tidy -diff` says the tree's `go.sum` needs `gopkg.in/check.v1 v0.0.0-20161208181325-20d25e280405 h1:yhCVgyC4o1eVCa2tZl7eS0r+SDo693bJlVdllGtEeKM=`. The build/vet/test/check script all pass without it (the h1 hash of a test-only dep of a dep isn't needed to compile the main module), so this is not a broken tree — but the next agent to run `go mod tidy` gets an unrelated diff in their changeset, and `go mod download all`, `go test all`, or any future `go mod vendor` will fail on the missing hash. Fix: one `go mod tidy` with the project toolchain.

2. **Correct the report's toolchain claim; it is misleading for the next run.** "The container's Go is 1.26.10 … and 1.27 is not published on the module proxy" is false: `golang.org/toolchain@v0.0.1-go1.27.3.linux-amd64` resolves and `GOTOOLCHAIN=go1.27.3 go version` downloads and runs it. The only obstacle is `GOTOOLCHAIN=local` in the container's environment. Consequence: the coder's whole verification ran on a `/tmp` copy with `go mod edit -go=1.26`, i.e. not on the tree as committed. I have now run the unmodified tree on the declared toolchain and it is green, so this is a report defect, not a code defect — but the next agent must not conclude the tree is unbuildable and keep patching `go.mod` in scratch. Use `GOTOOLCHAIN=go1.27.3 <go cmd>`, and never `go build ./...` bare in `/work` (it drops an `orc.man` binary in the tree; it's gitignored but it isn't the work).

3. **`Load` decodes only the first YAML document.** `mergeFile` calls `dec.Decode(&f)` once, so a file with `---` separators has every document after the first silently ignored — the one place the loader is quietly permissive in a file whose whole design stance is "a typo must not be silent". Right shape: loop the decoder to `io.EOF` and reject a second document (or merge it), the same way the strict-keys path does.

4. **The lock is keyed on the literal path, not the resolved one.** `openDataDir` uses `filepath.Abs`, which does not resolve symlinks, so the same directory reached by two paths (a symlinked `data`, a bind-mounted volume seen two ways) takes two locks and both servers write the same conversations — exactly the corruption the lock exists to prevent. `filepath.EvalSymlinks` before joining `orc.man.lock` closes it (and would make `/health` report the resolved dir). If it is deliberately left, say so in the `lock.go` comment next to the "never stolen" rationale, because the comment currently reads as if the lock is complete.

5. **`/health` prints an absolute filesystem path on an unauthenticated endpoint.** Harmless on loopback; leaks the layout the moment someone heeds nothing and binds `0.0.0.0`, which the code permits with only a warning. Fine for this ticket — hand it to `single-user-login-e5a40d7f` as something to gate.

6. **A vacuous test.** `main_test.go:TestOpenDataDirOnAnExistingDirectory` walks the tree asserting `d.Name() == lockName && p != filepath.Join(dir, lockName)` — inside `dir` that second condition can never hold for a file named `orc.man.lock`, so the walk asserts nothing and the test really only checks that `openDataDir` returned no error. Either assert what it means (the lock exists at exactly that path and nothing else was created) or drop the walk. Related: the "existing directory opens like a new one" case is worth keeping, the walk is not.

7. **`run()` itself is untested.** Flag wiring, the `/health` response over a real listener, and the release-on-signal / release-on-bind-error paths are all hand-verified (by the coder and again by me — all correct) but nothing in `main_test.go` covers them; coverage for package main is 54%. A test that runs `run()` against a listener on a free loopback port, then cancels, would cover the release contract the code is structured around. Also, `main_test.go` has no harness-`./config.yaml` case — my `DefaultPath()` mutation fails only in the config package; a main-level test chdir'd into a directory holding that file would prove the full chain rather than the layer that implements it.

8. **Report inaccuracy, minor:** "11 tests" per file — `main_test.go` has 11, `internal/config/config_test.go` has 13.

## Judgments worth a human nod (not defects)

- **`router.base_url` = `http://127.0.0.1:8000` is invented.** Nothing in the repo states local-router's port, and no code calls it — but it is now in both `config.go` and the README as if it were fact. The router ticket must confirm it rather than inherit it.
- **Env parity exists only for `listen`.** No `ORCMAN_DATA_DIR`, `ORCMAN_MODEL`, etc. The criterion states the precedence rule generally but asks for a test only for `listen`, and `Load` documents where to add more, so this is defensible — flagging it in case the intent was parity for all five keys.
- **"Empty value in the file means leave the default."** Reasonable, and documented on `Load`, but the README example lists `system_prompt: ""` as though it did something. Either drop that line from the example or add half a sentence saying an empty value keeps the default (which also means no key can be explicitly cleared below its default).
- **The lock never reclaims a dead pid.** Matches the ticket's letter ("report the pid rather than quietly taking over") and the reasoning is in the comment; it does mean a crash leaves a box that needs a human or a `rm`. Acceptable, just worth knowing before the storage ticket makes the data dir precious.
- **First non-stdlib module means the devshell now needs network on first build** — the repo was previously stdlib-only and built offline. Sanctioned by the ticket's plan; `vendor/` is the follow-up if offline dev matters.

## Style

It reads like the rest of the repo: package and function doc comments in full sentences explaining *why*, `0o700`-style octals, errors that name the file/path/pid rather than a bare category, table-driven subtests with named map keys, `t.Setenv`/`t.TempDir` hygiene throughout, and the `run()`-returns-error split that lets `main` own the exit. Two nits: the new README Status block wraps at ~80 columns while the rest of that file wraps at ~90–99 (internally consistent, visibly narrower than its neighbours), and `main.go:107`'s warning format string at 159 columns is the longest line in the repository — the surrounding code keeps lines well under 100, so splitting that string into two concatenated halves would match. Neither is worth a re-spin on its own.

---

# coder - c26ebc0481dc

## What this run was

The tree already had the config loader, the lock and the README from the first pass; the review
said "take it" with two report corrections and five code/test fixes. Those fixes are now in, plus
one defect the fixes exposed. Nothing else was added.

## Changes

| Path | Change |
|---|---|
| `go.sum` | `go mod tidy` with the project toolchain: adds `gopkg.in/check.v1 … h1:`, the one line the review found missing. `go.mod` bytes unchanged (`go 1.27.3`, one require). `go mod tidy -diff` is now clean, `go mod verify` passes |
| `internal/config/config.go` | `mergeFile` loops the decoder to `io.EOF` and rejects a second document that carries keys, naming the file and the document number. Merge logic moved to `Config.merge` |
| `lock.go` | `openDataDir` resolves the directory before taking the lock: `filepath.Abs` **then** `filepath.EvalSymlinks`, so the lock is keyed on the directory and not on a spelling of it. Returns and reports the resolved dir |
| `main.go` | Split for testability, behaviour kept: `run(args []string)`, `configFromFlags(args)` on its own `flag.FlagSet` (the process default FlagSet panics on a second registration, so flag wiring was untestable), and `serve(ctx, cfg)` which owns the data dir, the listener and the release. `net.Listen` + `srv.Serve(ln)` instead of `ListenAndServe`. `-h` exits 0 |
| `main_test.go` | 7 new tests, 1 rewritten (details below) |
| `internal/config/config_test.go` | 2 new tests |
| `README.md` | Status: "one YAML document per file", and "an empty value for a key leaves that key's default in place" (the example shows `system_prompt: ""`, which does mean "keep the default"). The Status block is rewrapped to the ~90–99 columns the rest of the file uses |

`devenv.nix` is still only the run-script comment from the first pass; the script body is untouched.

### The defect the symlink fix exposed

In Go 1.27 `filepath.EvalSymlinks` does **not** absolutise: `EvalSymlinks("./data")` returns
`"data"`. Applying it alone made `/health` report `data_dir=data` and the refusal message name a
relative path. `openDataDir` now makes the path absolute first and resolves second; the comment in
`lock.go` says why both calls are needed, because the pair reads as redundant. `go test` did not
catch this (its data dirs are absolute) — the end-to-end run did.

## Review items

1. **`go.sum`** — fixed, see above.
2. **Toolchain claim** — confirmed the reviewer: `GOTOOLCHAIN=go1.27.3` resolves and downloads
   go1.27.3 in this container; the only obstacle is `GOTOOLCHAIN=local` in the environment. Every
   command below ran on the tree as it stands, with `go.mod` untouched, and nothing was patched in
   scratch. `devenv`/`nix` are not installed here, so the check script was executed literally, line
   by line, in a copy of the tree with `DEVENV_ROOT` pointing at it: build to a temp dir, vet,
   `gofmt -l .`, `go test ./...` — passes.
3. **Multiple YAML documents** — rejected rather than merged, naming file and document. A second
   document with unknown keys still reports the key (KnownFields applies to later documents). A
   trailing `---` with nothing after it is not an error, and that is now a test so the permissiveness
   is deliberate rather than accidental.
4. **Lock keyed on the literal path** — fixed as above, including `/health` reporting the resolved
   directory.
5. **`/health` prints an absolute path on an unauthenticated endpoint** — left alone, as the review
   said. Hand it to `single-user-login-e5a40d7f` to gate.
6. **Vacuous test** — `TestOpenDataDirOnAnExistingDirectory` now asserts the lock exists at exactly
   that path, with the mode it wants, and that the directory holds nothing but that lock and the
   conversation file it started with. The walk is gone.
7. **`run()` untested** — now covered, and the chain is covered at the top as well as the layer:
   `TestServeServesAndReleasesTheLockOnCancel` (real listener, `/health` and `/` over TCP, refusal of
   a second server while it runs, lock gone after cancel, next server gets in),
   `TestServeReleasesTheLockWhenTheListenFails` (port held by the test; error names the address, lock
   removed, data dir kept), `TestRunStopsOnSIGTERMAndReleasesTheLock` (`run(["-config",…,"-listen",…])`,
   `/health` up, lock holds this pid, `SIGTERM`, clean return, lock gone, dir kept),
   `TestConfigFromFlags` (no flags, `-config`, `-listen` over env and file, a bad file named by
   `-config` is fatal), and a main-level `TestHarnessConfigInTheWorkingDirectoryIsIgnored` chdir'd
   into a directory holding that file, in both shapes.
8. **Test counts** — the report was wrong; now: `main_test.go` 18 top-level tests,
   `internal/config/config_test.go` 15, 33 top-level plus 28 subtests, all passing.

Small behaviour deltas from the flag refactor, both deliberate: a bad flag exits 1 via
`log.Fatalf` instead of flag's 2 (usage is still printed; nothing in the repo keys off the code),
and a bind failure no longer logs "listening on …" before failing — the log line now prints the
address actually bound, which also makes port 0 report the port it got.

## Verification

`gofmt -l .` empty · `go build -o $tmp ./...` · `go vet ./...` · `go test -count=1 ./...` ·
`go test -count=1 -race ./...` · `go test -count=3`, `-race -count=2`, `-race -shuffle=on` ×20 ·
the port/signal/lock tests at `-count=40` (40 real SIGTERMs) — all green. `git diff --check` clean.
Coverage: package main 76.8% (was 54%), `internal/config` 100%.

Mutation-checked that the new tests bite — each of these fails the suite: `DefaultPath` pointed at
`./config.yaml` (both packages); `O_EXCL` dropped; symlink resolution dropped (symlink test);
`Abs` dropped (relative-path test); the single-document rule dropped; `defer release()` removed from
`serve` (all three lifecycle tests); `signal.NotifyContext` notified on a signal that never arrives;
`-listen` override ignored; the loopback warning suppressed.

End-to-end with the built binary, nothing but `/tmp` touched, HOME pointed at an empty dir:

- No config anywhere: `/` → `hello from orc.man`, `/nope` → 404,
  `/health` → `ok data_dir=/abs/path/data model=Qwen3.8-Flash-Next`, dir `drwx------`, lock
  `-rw-------` with the live pid.
- Second instance on another port, same data dir: exit 1, names the resolved dir, the lock path and
  the holder's pid; the running server keeps serving and keeps its lock.
- SIGTERM and SIGINT both leave the data dir empty, and the restart binds again.
- The harness `./config.yaml` in the working directory, in both shapes, changes nothing: `/health`
  stays on the defaults, no `./harness-state`, nothing listening on the file's port.
- A symlinked `data_dir` refuses a second server that reaches the same directory through the link.
- `-config`, then `ORCMAN_CONFIG`, then `-listen` over `ORCMAN_LISTEN` over the file: all report the
  configured data dir and model on the configured port.
- `-listen 0.0.0.0:…`: exactly one warning naming the address, the absence of auth and login, and
  `single-user-login-e5a40d7f`.
- Typo'd key: startup stops naming the key. Two documents: startup stops naming file and document 2.
  Trailing `---`: starts normally. Absent `-config` file: starts on defaults. `-h`: usage, exit 0.

## One thing the next agent should know

In roughly 90 clean runs I saw a **single** failure of `package orc.man` under
`go test -count=1 -race ./...`, and could not reproduce it in any of 20 `-race -shuffle=on` runs,
15 plain runs, 12 more race runs or 40 repetitions of the lifecycle tests. The truncated output was
consistent with the test binary dying on a `SIGTERM` it was not holding — which the new
`TestRunStopsOnSIGTERMAndReleasesTheLock` is exposed to for a few milliseconds, and which an
external signal to the process group would cause. If it reappears, re-run that test with `-v` and
look at whether it printed its "listening on" line before dying, rather than assuming a lock bug.

## Left deliberately undone

Everything the review called a judgment, not a defect: `router.base_url =
http://127.0.0.1:8000` is still an invented default that the router ticket must confirm rather than
inherit; env-var parity exists only for `listen` (`ORCMAN_LISTEN`) and the file (`ORCMAN_CONFIG`),
no `ORCMAN_DATA_DIR`/`ORCMAN_MODEL`; the lock still never reclaims a dead pid; `/health` still
reports an absolute path; no `SIGHUP` reload, no example config file in the repo, no `vendor/`.
`data_dir` and `/orc.man` remain gitignored.

Tree is uncommitted: modified `README.md`, `devenv.nix`, `go.mod`, `main.go`; untracked `go.sum`,
`lock.go`, `main_test.go`, `internal/config/config.go`, `internal/config/config_test.go`. No
binary, no `data/`, nothing else in `/work`.

---

# orc.ai (timeout) - 657f0b1716d0

Timed out after 4h0m0s, the deadline agents.review.timeout gives this agent's runs. The container was stopped with SIGTERM and, still running, killed 10s later, so the exit code the history records is the kill's rather than an answer.

Agent: review
Run: 657f0b1716d0
Log: /home/cfrench/src/orc.man/logs/config-and-data-dir-0ae6fb60/review-657f0b1716d0.log

---

# orc.ai (cancel) - 69bc922b5d27

Cancelled: the container was stopped from outside the run - SIGTERM, and, still running, killed 10s later - so the exit code the history records is the stop's rather than an answer. The ticket is back in the blocked directory for a person to read it and send the run again.

Agent: review
Run: 69bc922b5d27
Log: /home/cfrench/src/orc.man/logs/config-and-data-dir-0ae6fb60/review-69bc922b5d27.log

---

# review - ee191c6726b0

## Verdict

**Take it as it stands.** Every acceptance criterion is met — verified against the built binary, not just the tests — and every fix the previous review asked for is in and works. I found no functional defect. What remains is a list of nits and carried-over judgment calls, none worth a re-spin.

## What I ran (nothing that writes to the tree)

This container has Go 1.27.3 with `GOTOOLCHAIN` unset, so the tree ran on its own declared toolchain with `go.mod` untouched — the earlier runs' toolchain excuse is fully dead.

| Command | Result |
|---|---|
| `gofmt -l .` | empty |
| `go build -o /tmp/… ./...` | pass (build into a dir, not a file — `./...` is two packages) |
| `go vet ./...` | pass |
| `go test -count=1 ./...`, `-count=2` | pass: 33 top-level + 28 subtests, 0 failures, 0 skips |
| `go test -count=1 -cover ./...` | main 76.8%, `internal/config` 100% — matches the report exactly |
| `go mod tidy -diff` | **clean** — the previous `go.sum` finding is fixed and stays fixed |
| `go mod verify` | all modules verified |
| `git diff --check` | clean |
| `go test -run TestRunStopsOnSIGTERM… -count=100` | 100/100 green |

**`-race` could not run here**: `-race` requires cgo and this container has no C compiler (`gcc`/`cc`/`clang` absent). The coder's race-green claim is unverifiable in this environment; the design makes a race unlikely (one goroutine handoff, buffered channel), but one race run on a machine with a toolchain would close the gap. `devenv`/`nix` are also not installed; the check script's four commands are exactly what I ran individually, and the `run` script body (`go run .`) is unchanged, so its criterion rests on the equivalent end-to-end runs below.

End-to-end with the built binary, HOME pointed at an empty dir, only `/tmp` touched:

- No config anywhere: `GET /` → `hello from orc.man`; `/nope` → 404; `/health` → `ok data_dir=/tmp/e2e/repo/data model=Qwen3.8-Flash-Next`, 200; data dir `700`, lock `600` holding the live pid; listening on `127.0.0.1:8090`.
- Second instance on another port, same data dir: exit 1, `data dir /tmp/e2e/repo/data is already open: lock … holds pid 8632; if that process is gone, remove the lock file`; the running server kept serving and kept its lock.
- SIGTERM: clean exit, lock gone, data dir kept.
- Harness `./config.yaml` in the working directory with **orc.man-shaped keys**: `/health` stays on defaults, no `./harness-state` created, nothing on the file's port.
- `-config` changes data_dir/model; `ORCMAN_CONFIG` does the same; **`-config` beats `ORCMAN_CONFIG`** (verified e2e — see nit 3); `-listen` beats `ORCMAN_LISTEN` beats the file.
- `ORCMAN_LISTEN=0.0.0.0:18093`: exactly one warning naming the address, "no auth and no login yet", and `single-user-login-e5a40d7f`.
- Typo'd key: exit 1 naming file and key. Two YAML documents: exit 1 naming file and "document 2". Trailing `---`: starts normally. Absent `-config` file: starts on defaults. `-h`: exit 0.

Mutations, run only in a `/tmp` scratch copy (restored green after; `/work` never touched): dropping `EvalSymlinks` fails the symlink lock test; dropping `Abs` fails the relative-path test; `O_EXCL`→`O_TRUNC` fails six tests; pointing `DefaultPath()` at `./config.yaml` fails the harness tests in **both** packages (and the `ORCMAN_CONFIG` precedence subtest, as expected); dropping the single-document rule fails `TestSecondYAMLDocumentIsAnError`. Every new test bites.

**The tree is byte for byte what I was handed**: sha256 manifest before and after, identical; `git status` matches the coder's report exactly — no binary, no `data/`, nothing extra.

## Criteria, one at a time

| Criterion | Status |
|---|---|
| `-config`, `ORCMAN_CONFIG`, default `~/.config/orc.man/config.yaml`; missing file not an error | met — e2e on all three sources plus XDG; absent file starts on defaults |
| repo's `./config.yaml` is the harness's; never read or named; test proves it | met — `DefaultPath()` is absolute or empty; harness tests exist in **both** packages now (main-level one covers the whole chain); mutation proves they bite |
| precedence flag → env → file → default, test for `listen` | met — `TestListenPrecedence` covers all four layers |
| the five keys; unknown key is an error naming the key | met — strict `KnownFields(true)`; errors name key and file; e2e confirmed |
| default listen `127.0.0.1:8090`; non-loopback logs one warning naming missing auth + ticket | met — default verified; warning verified for `0.0.0.0`; table covers `:8090`, `[::]`, `[::1]`, `localhost`, bare hostname |
| `data_dir` default `./data`, created 0700, lock refuses a second server reporting the pid | met — 700 dir, 600 lock, refusal reports pid, stale pid, `unknown`; resolved-path keying verified via symlink e2e and mutation |
| `/health` reports opened data dir + default model, 200, `ok`-prefixed | met |
| `devenv shell run` starts with no config; `/` and `/health` unchanged | met — script body unchanged; equivalent `go run .` behavior verified e2e (devenv itself not installed here) |
| README Status names the config file, the keys, the loopback default | met — plus precedence, one-document rule, empty-value semantics, lock; rewrapped to the file's ~99 columns |

**Scope**: the only file touched beyond the ticket is `devenv.nix`, and only the run-script comment that stated the now-wrong `:8090` default. Justified. No unrelated edits.

## The previous review's items

1 `go.sum` — fixed, `tidy -diff` clean. 2 toolchain — dead issue, everything here ran on go1.27.3. 3 multi-document — rejected with file and document number, trailing-separator permissiveness made explicit by a test. 4 symlink-keyed lock — fixed with `Abs` then `EvalSymlinks`, both calls justified in the comment, `/health` reports the resolved dir, and the defect the fix exposed (relative `EvalSymlinks` output) has its own regression test. 5 — left per instruction, for the login ticket. 6 vacuous test — rewritten as promised: asserts the lock at exactly that path and that the dir holds nothing else. 7 `run()` untested — now covered top-down (serve-and-release, listen-failure release, SIGTERM lifecycle, flag wiring, main-level harness test). 8 test counts — now accurate (18 + 15).

## Nits (not blocking, no re-spin needed)

1. **`-race` unverified in this environment** (no C compiler). If a CI box has a toolchain, run it once; treat the coder's one-off flake note as consistent with an external SIGTERM hitting the test binary — the in-process signal test is inherently exposed to that, and 100 clean local runs support the code, not a lock bug.
2. **`-config` vs `ORCMAN_CONFIG` (which *file* wins) has no test.** Behavior is correct (verified e2e: `-config` wins because an explicit path bypasses `DefaultPath`), and the criterion only requires a precedence test for the `listen` value, which exists — but a subtest in `TestConfigFromFlags` setting both would close the last corner the report claims.
3. Second-document rule keys on `f != (Config{})`, so a later document containing *only empty-string values* is silently accepted. Consistent with "empty means leave the default" (nothing is dropped that would change anything), but worth knowing it's value-based, not key-based.
4. `TestServeServesAndReleasesTheLockOnCancel`'s `GET /` uses `http.Get` with the default (no-timeout) client; a hang would fall to the test deadline rather than the client. Harmless.
5. Carried-over judgments, unchanged and still correct to carry: `router.base_url = http://127.0.0.1:8000` is invented and the router ticket must confirm, not inherit, it; `/health`'s absolute path needs gating by `single-user-login-e5a40d7f`; the lock never reclaims a dead pid; env parity exists only for `listen`/`config`.

## Style

Reads like the repo: full-sentence doc comments that explain *why*, `0o700` octals, errors naming file/path/pid, table-driven map-keyed subtests, `t.Setenv`/`t.TempDir`/`t.Chdir` hygiene, no `t.Parallel` (correct — the tests chdir and signal the process). The previous long-line nits are fixed: max width is now 103 (`lock.go`), the warning string is split, README matches its own ~99-column wrap. The deliberate behavior deltas (bad flag exits 1 not 2; bind failure no longer logs "listening" first) are documented in the report and defensible.

---

# commit - f67bcf256fe4

## What was done

Committed the task's work and rebased the branch onto main. No conflicts; checks green before and after.

**1. Staged and committed.** `git status --porcelain` showed exactly the nine files this task's work touched — no build output, no scratch, no `data/`, no binary:

`README.md`, `devenv.nix`, `go.mod`, `go.sum`, `lock.go`, `main.go`, `main_test.go`, `internal/config/config.go`, `internal/config/config_test.go`

Committed once on the branch as `fd8f0fe` — *"Add config file, data dir and lock; default listen 127.0.0.1:8090"*, body covering the config file/precedence/strict-keys rule, the 0700 data dir with resolved-path lock, the `/health` change, the harness-`./config.yaml` exclusion, and yaml.v3 as first non-stdlib module.

**2. Checked the commit on its own base** (devenv is not installed in this container, so I ran the check script from `devenv.nix` literally):

| Check | Before rebase (fd8f0fe, old base) | After rebase (2ca60bf, on main) |
|---|---|---|
| `go build -o $tmp/ ./...` | pass | pass |
| `go vet ./...` | pass | pass |
| `gofmt -l .` | empty | empty |
| `go test ./...` | **pass** (2 pkgs) | **pass** (4 pkgs, `-count=1` and `-count=2`) |

Diagnosis: **passed before, passed after — done.**

**3. Rebase.** `git rebase main` applied the single commit cleanly onto main's tip `c893ecb` — no conflicts. I then verified both sides genuinely survived rather than one silently winning:
- **README.md** (modified on both sides): our full Status config block is present *and* main's new `internal/store` paragraph below it is intact.
- **devenv.nix** (modified on both sides): our corrected `run`-script comment (defaults + `-config`/`ORCMAN_CONFIG`) merged cleanly with main's reworked `check` section.
- **go.mod/go.sum**: our `require gopkg.in/yaml.v3 v3.0.1` plus `go 1.27.3`, untouched by main.
- No conflict markers anywhere; `git diff --check HEAD~1 HEAD` clean.

## Notes for the next agent

- **`-race` could not be run in this container, before or after the rebase.** With `CGO_ENABLED=1`, `-race` fails to build *all four* packages — ours and main's `internal/store`/`internal/transcript` alike — because there is no `gcc`. This is environmental, not code. Note that main changed the check script to `go test -race ./...` (commit `1138dfa` says the merge gate itself runs plain `go test ./...` for exactly this reason), so the branch's own gate now names `-race`; the coder's earlier race-green run predates main's new store/transcript packages. One `-race` run on a machine with a cgo toolchain is still worth doing and covers main's code as much as this task's.
- **New interaction introduced by the rebase, and it passes:** main now *tracks* `./config.yaml` (the harness config, commit `5532ccc`), so the harness file is present in every working tree. The whole suite — including both `TestHarnessConfigInTheWorkingDirectoryIsIgnored` tests — passes with it on disk at the repo root; this ticket's "app ignores it" criterion is now exercised by the real file, not just by test-constructed copies.
- main did **not** move while I worked (`c893ecb` at start and at end).

## Final position

```
2ca60bf Add config file, data dir and lock; default listen 127.0.0.1:8090
c893ecb Merge branch 'project-log-to-chat-messages-41f92b1c'   <- main
1138dfa Say that the gate does not run -race, and never did
```

`git merge-base --is-ancestor main HEAD` confirms main's tip is an ancestor of HEAD: exactly one commit on top of main. Working tree clean, no rebase in progress, nothing pushed, nothing rewritten from before this run.
