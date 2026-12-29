---
id: deploy-the-chat-on-fwd1-from-main-42fad0fa
agent: coder
priority: 5
history:
  - {run: eaaa13befe50, agent: coder, start: "2026-12-29T04:37:13.385047109Z", end: "2026-12-29T06:40:07.899469572Z",
    exit: 0, goal_completed: false}
---
# deploy the chat on fwd1 from main, and make it say what it is

## Description

fwd1 serves the chat at `0.0.0.0:8097`, behind `https://ai.external.calebmfrench.com`, from an image
called `orc-man-server:latest`, with `/srv/orc.man/config.yaml` and `/srv/orc.man/data` mounted into
it. It is not built from this checkout, and there is no way to find out which commit it *was* built
from: the binary answers nothing about itself, so the file's date is the only evidence, and a date is
not a commit.

That is a footnote until `drive-the-mailbox-from-a-conversation` lands, and then it is the whole
problem: the phone would be talking to a build nobody can name, on a host nobody can say is behind or
ahead, and a report of "the ticket tools don't work" has no answer except going to look. Deploy from
the checkout, and make the running thing say what it is, in that order.

## Acceptance criteria

- `orc.man version` prints the commit and the build time, stamped in at link time, and the word `dev`
  when nothing stamped it - a plain `go build` and a test binary must not claim a release they are
  not. orc.ai's `scripts/build` and `scripts/install` do this now and are the model, including the
  `--dirty` in `git describe --always --dirty` and the install that refuses a binary stamped `dev`.
- `version` is logged as the server comes up, so the log answers which build was serving at the time
  something went wrong, and `docker logs` on that container says it without anybody having to ask the
  binary what tag it was built under.
- The tests prove the stamp arrived rather than compiled: build with the script, run the binary, fail
  if the answer is `dev`. A `-X` into a variable the linker decides nobody reads is a silent success.
- The image builds from this checkout's `Dockerfile`, and fwd1 runs it with the existing config and
  data mounts unchanged. **No data moves in this ticket, and `/srv` stays out of git** - it is not a
  repository, it does not become one, and the deployed server's config file, which holds a router key,
  is not the same file as this repo's committed `config.yaml` and never gets copied onto it.
- A clean restart is proven on the box, not assumed: stop, start, and read the log for the new
  `version` line with the existing conversations still opening. If something left behind by the stop -
  a lock naming a pid that is no longer the server, most likely, since this program keeps one to
  guard a single data directory - keeps the new container down, that belongs to this ticket to fix
  rather than to work around by hand, because the workaround is the thing that will be forgotten.
- Rollback is named in the results: the tag the box ran before, and the one command that goes back to
  it.
- Tests: `version`'s output shape and its `dev` default; the install script refusing an unstamped
  binary; the built binary carrying a commit this repository has; and the existing store tests
  unaffected, since a stamp must not be a reason a data directory reads differently.

## Plan

_Agents append their results here as they work._

---

# coder - eaaa13befe50 (goal not completed)

## Short version

The version stamp, the log line, the build/install scripts, the Dockerfile args and the stale-lock fix are implemented, tested and proven by running real binaries. **The deploy to fwd1 itself is not done: this container has no `docker` binary, no docker socket and no `ssh` client, so nothing here can build an image or touch the box.** The deploy and rollback commands are written out below, with the existing `/srv/orc.man` mounts unchanged, and the restart-after-a-kill behaviour they depend on is proven locally against real processes.

## What the binary does now

`orc.man version` prints one line and nothing else:

```
commit=0d2e1ab-dirty built=2026-12-29T04:37:11Z
```

- `commit` is `git describe --always --dirty` from link time, so a build of a tree that differs from its commit says `-dirty` rather than claiming a commit it is not.
- `dev` for either half means nothing stamped it — plain `go build`, `go test` binaries, `go run`, a `docker build` with no `--build-arg`. The default is a word, not a guess.
- The command is answered **before the config is read**: no config, no data dir, no lock, no socket. It answers beside a running server, and inside a container that will not start because the config mounted into it is the broken part — which is the moment the question gets asked.
- The server logs the same line as its first act, before the reachability check, the data dir and the port, so `docker logs` answers "which build was serving when that went wrong" even for a container that came up only to refuse. Both come from one function, so a log and a `version` of the running file agree by construction.

Stale data-dir locks are fixed rather than worked around. What makes a lock someone's is the `flock` the holder still has on the file, not the file's existence — so:

- A lock a **running** process holds is a refusal, naming that pid: `data dir … is already open: lock … holds pid 37450; if no running orc.man has this data dir, remove the lock file`.
- A lock nobody holds (SIGKILL after `docker stop` ran out of patience, OOM kill, a host that rebooted under a mounted `/data`) is **taken over**, and the takeover is logged: `orc.man took over data dir lock /data/orc.man.lock, left behind by pid 59703`. The name is removed while the advisory lock on the abandoned file is held, so two simultaneous starters cannot both decide the same file is abandoned. A lock file that cannot name its writer reports `pid unknown`.
- `lock_other.go` (non-Unix, no advisory locks) treats an existing lock as held: no kernel proof, no deletion.

## Files

New: `version.go`, `lock_unix.go`, `lock_other.go`, `scripts/build`, `scripts/install`, `version_test.go`, `restart_test.go`.
Changed: `main.go` (dispatch, the log line, flags split from config resolution so `version` needs no config), `lock.go` (takeover instead of refusal-on-existence), `Dockerfile` (`ARG ORCMAN_VERSION=dev`, `ARG ORCMAN_BUILD_TIME=dev` into the shipped link line), `main_test.go` (stale-lock expectations rewritten to takeover), `dockerfile_test.go` (the image's build line is now run, not just read), `README.md`.

`Dockerfile`'s shipped-binary line is now `go build -trimpath -buildvcs=false -ldflags "-s -w -X main.commit=$ORCMAN_VERSION -X main.buildTime=$ORCMAN_BUILD_TIME"`, fed by `--build-arg`. `scripts/build` stamps the same two values outside docker and writes `./bin/orc.man` (gitignored), warning on stderr when there is no history to ask; `scripts/install` runs the binary's own `version` and refuses one that says `dev`, one that says nothing, and one that is not `orc.man` at all.

## Tests

`go vet ./...`, `go vet -tags routercheck ./...`, `go build ./...`, `gofmt -l .` clean; `go test -count=1 ./...` green (root package: 131 pass, 2 skip).

| Requirement | Test |
| --- | --- |
| version shape, `dev` default, prints to the writer handed in | `TestVersionLineShape`, `TestVersionDefaultsToDev`, `TestVersionLineIsWhatTheCommandPrints` |
| opens no data dir, takes no lock, answers over a broken config | `TestVersionOpensNoDataDirAndNoPort`, `TestVersionAnswersWhenTheConfigIsTheBrokenPart` |
| unknown command still names `version` | `TestUnknownCommandNamesVersion` |
| server logs the line as it comes up, `dev` and stamped | `TestServerLogsItsVersionAsItComesUp` |
| script-stamped binary says a commit this repo has, never `dev` | `TestScriptsBuildStampsACommitThisRepositoryHas` |
| no history ⇒ loud `dev`, build still succeeds | `TestScriptsBuildSaysDevWhenNothingNamesIt` |
| install refuses `dev` / refuses a non-orc.man file / installs a stamped one / builds-and-installs when handed nothing | `TestScriptsInstallRefusesAnUnstampedBinary`, `TestScriptsInstallInstallsAStampedBinary`, `TestScriptsInstallBuildsAndInstallsWhenHandedNoBinary` |
| Dockerfile passes the stamp, and an un-argued build says `dev` | `TestImageBuildLineCarriesTheStamp`, plus the build-line word checks in `TestDockerfileBuildsAToolchainStageAndShipsScratch` |
| restart after `SIGKILL` reopens what was open, logs the takeover and the stamp | `TestRestartAfterAKillOpensWhatWasOpen` |
| a live server's lock is not stale — the newcomer must not serve | `TestSecondServerRefusesWhileTheFirstHoldsTheLock` |
| takeover/refusal mechanics | `TestAbandonedLockIsTakenOverAndItsPidIsReported`, `TestEmptyAbandonedLockIsTakenOverToo`, `TestLockWrittenByHandIsTakenOver`, `TestSecondServerOnTheSameDataDirRefuses`, `TestSymlinkedDataDirTakesTheSameLock` |

Two tests skip **in this container only**, because `/work/.git` is a gitfile pointing at `/repo.git/worktrees/deploy-the-chat-on-fwd1-from-main-42fad0fa`, which does not exist here. I did not accept the skip as evidence: I copied the tree to a scratch directory, `git init`/committed it, and ran the suite there. With history present everything passes with **zero skips**, including the script-stamp test and the default-path install.

The tests were sabotage-checked, each one restored afterwards:

- `-X main.commitTypo=` in `scripts/build` → `TestScriptsBuildStampsACommitThisRepositoryHas` fails with *"says `commit=dev` … the stamp did not arrive"*.
- deleting `-X main.buildTime=$ORCMAN_BUILD_TIME` from the Dockerfile → three tests fail, one reading the binary: *"says `commit=… built=dev`, want the stamp it was built with"*.
- deleting `ARG ORCMAN_VERSION=dev` → three tests fail, including `TestImageBuildLineCarriesTheStamp`.
- neutering `holdLock` (always take over) → `TestSecondServerRefusesWhileTheFirstHoldsTheLock` fails: the newcomer *serves* (own port, so nothing else stops it) and the test reports it after 10s.
- `abandonedLock` always refusing → the three takeover tests and the restart test fail.

Two bugs of my own were caught this way: the stamp test read `buildTime=` where the line writes `built=`, and the original refusal test passed even with the advisory lock removed because it only asked whether the pid appeared in the output.

## Proof by running, not by reading

A stamped binary in a tree with history, killed with `SIGKILL` mid-conversation and replaced on the same data dir and port:

```
lock now names: 59703                       # the pid of the server that just died
2026-12-29 06:38:08 orc.man commit=3b0eafd-dirty built=2026-12-29T06:37:13Z
2026-12-29 06:38:08 orc.man took over data dir lock /tmp/real-data/orc.man.lock, left behind by pid 59703
2026-12-29 06:38:08 orc.man listening on 127.0.0.1:18112: data dir /tmp/real-data, model Qwen3.8-Flash-Next, compaction tool, push keys /tmp/real-data/vapid.json
$ curl -s :18112/v1/conversations
[{"id":"jtcerrwmb4","title":"open when it died","updated":"2026-12-29T06:37:48.549615504Z","last":""}]
```

`docker stop`'s side, same binary: `orc.man shutting down` then `orc.man stopped in 113.715µs`, lock file gone, next start takes it normally and logs no takeover. An unstamped build in `/work` says `commit=dev built=…` in both the log and `version`, and `scripts/build` printed `no commit to stamp, so this binary answers commit=dev` on its way there.

## Gate status

Every step of `scripts/check` except the last runs green: build, `go vet`, `go vet -tags routercheck`, the `innerHTML` grep, the `gofmt`-of-tracked-Go check, and `go test ./...`. `go test -race ./...` cannot run in this container — `-race requires cgo; enable cgo by setting CGO_ENABLED=1` and there is no C toolchain here. That is the environment, not the change: the server image's builder carries gcc, so the image build still runs the race suite, and my new process-spawning tests were written with that in mind (generous readiness/refusal deadlines, no shared state, `-short` skips them).

## What is missing: the deploy itself

Nothing in this container can reach fwd1: no `docker` binary, no `/var/run/docker.sock`, no `ssh` client. `nc` can open 22/3000/8000/8090 on 192.168.1.77, but a TCP handshake is not a deploy. So the image has not been built by a daemon and the box has not been restarted. Everything the deploy depends on is proven locally, and the Dockerfile is checked by parsing **and executing** its own build line — but "the image built here and runs there" is not something I can claim from here.

## Deploy on fwd1, mounts unchanged

From the checkout, where the docker daemon lives. Stamp at build time, tag with the commit, and read the current run spec off the live container before removing it, since I cannot see the box's actual flags:

```
docker build --build-arg ORCMAN_VERSION=$(git describe --always --dirty) \
             --build-arg ORCMAN_BUILD_TIME=$(date -u +%Y-%m-%dT%H:%M:%SZ) \
             -t orc-man-server:$(git rev-parse --short HEAD) .

PREV=$(docker inspect --format '{{.Config.Image}}' orc.man)   # the rollback tag, read before the swap
docker rm -f orc.man
docker run -d --name orc.man --restart unless-stopped \
  -p 127.0.0.1:8090:8090 \
  -v /srv/orc.man/config.yaml:/etc/orc.man/config.yaml:ro \
  -v /srv/orc.man/data:/data \
  orc-man-server:$(git rev-parse --short HEAD)
```

Same two mounts, same paths, nothing moved, `/srv` stays out of git; no store format changed, so the existing `/srv/orc.man/data` is what the new binary reads. Verify with the two things this change makes possible: `docker logs orc.man | head -1` prints the stamp, and `docker exec orc.man /orc.man version` repeats it without touching the running server's lock. If the previous container was killed rather than stopped, the first line of the new one is followed by a `took over data dir lock …, left behind by pid N` line — that is the fix working, and it names who used to hold it.

## Rollback

The previous tag is whatever the running container was started from, captured as `PREV` above before anything is removed — and the container itself now reports the same identity in its first log line, so the two agree. One command back:

```
docker rm -f orc.man && docker run -d --name orc.man --restart unless-stopped -p 127.0.0.1:8090:8090 -v /srv/orc.man/config.yaml:/etc/orc.man/config.yaml:ro -v /srv/orc.man/data:/data "$PREV"
```

No rebuild, no data move. One caveat, one way: the old image refuses a lock file it did not create (that is the behaviour this change replaced), so if the new server was killed rather than stopped and the rollback then refuses to start, confirm no `orc.man` is running and remove `/srv/orc.man/data/orc.man.lock` once. Rolling forward again needs no such removal.

The tree is left uncommitted, with no build artifacts in it.
