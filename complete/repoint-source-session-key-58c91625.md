---
id: repoint-source-session-key-58c91625
agent: commit
priority: 6
depends-on:
  - task-source-protocol-8b17c0f3
decisions: 1
history:
  - {run: 1cc46f1fc13d, agent: coder, start: "2026-12-25T06:16:00.865916332Z", end: "2026-12-25T06:44:07.897239701Z",
    exit: 0}
  - {run: 6b8a9844bde7, agent: review, start: "2026-12-25T06:44:09.368381533Z", end: "2026-12-25T06:52:29.606245355Z",
    exit: 0}
  - {run: e1d179d66c25, agent: commit, start: "2026-12-25T06:52:44.490238662Z", end: "2026-12-25T06:54:58.885138687Z",
    exit: 0}
---
# re-point a source session key

## Description

A source's own id can change under a conversation — an orc.ai run renamed, a task re-keyed — without
its history moving. One endpoint re-points a session key to a new one; whether the old key keeps
resolving as an alias is decided by how much it costs, as below.

## Acceptance criteria

- `POST /v1/sources/sessions/repoint` `{from, to}`, bearer-authenticated, moves the mapping to a new
  session string. The conversation id does not change and the log is untouched, byte for byte.
- after a re-point, an event with `session: to` appends to the same conversation.
- `from` is looked up in the caller token's own namespace only: one token cannot re-point a session
  string that belongs to another, which a two-token test proves.
- re-pointing onto a session string the same token already uses is refused 409 naming both
  conversation ids — two conversations would otherwise collapse with no rule for which wins.
- alias decision, and this is the part to report back on: if keeping `from` resolving to the same
  conversation costs about 30 lines or less (an `aliases: {old: new}` map in meta, consulted first
  in `Resolve`), implement it and test that both keys resolve to one conversation id. If it costs
  more than that, stop, write the reason into this ticket, and leave `from` returning 404. Either
  way README says which happened.
- whatever the outcome, re-pointing twice in a row (`a→b`, then `b→c`) leaves exactly one live key
  and does not accumulate a chain of aliases that resolves back to a stale conversation.
- README's Sources paragraph gains the two sentences that say what a source does when its own id
  changes.

## Plan

Do the 404 behaviour first, then look at the alias with the diff in front of you and decide against
the line count rather than in the abstract. `sources.Resolve` is the only reader of the mapping, so
if the alias is not cheap there, it is not cheap anywhere.

_Agents append their results here as they work._

---

# coder - 1cc46f1fc13d

## `POST /v1/sources/sessions/repoint` — done

A source re-points one of its own session keys with `POST /v1/sources/sessions/repoint`, body
`{from, to}`, bearer-authenticated. It moves the mapping and nothing else: same conversation id,
same owner, and the log file untouched byte for byte (the re-point is one `meta.json` rewrite; the
log is never opened). Events posted under the new key afterwards append to that same conversation.

**The alias question: implemented, not stopped at 404.** `from` keeps resolving to the same
conversation. `resolve` already scans every meta of the presenting subject, so the alias cost one
field on `store.Meta`, the second lookup pass in `resolve`, and the few lines in `Repoint` that
keep the record flat: **about 26 lines of non-comment Go** (plus the doc comments the surrounding
code style wants). Under the ~30-line budget, so aliasing it was, and README says so.

- `meta.source_aliases` is `map[retiredKey]liveKey`, `omitempty`, storage keeps the value and
  interprets nothing.
- `resolve` answers by the live key first and by an alias second. Within one token's namespace a
  string therefore addresses at most one conversation however it is held — live or retired — which
  is what the 409 protects.
- Re-pointing twice (`a→b`, then `b→c`) rewrites every alias that named the key it replaced, so the
  result is one live key `c` and `a→c`, `b→c`: no chain, nothing resolving back to a string the
  conversation gave up.
- `from == to` is a no-op answered with 200 and `aliased: false` — what a retry of a re-point whose
  response was lost wants.

### HTTP surface
`200 {conversation_id, from, to, aliased}`; `400` naming `from` or `to` (same rule as an event's
`session`, shared via the new `checkSessionKey`); `401` byte-identical to the rest of
`/v1/sources/*` and decided before the body is read; `404` naming the session when this token has
no conversation under `from` — indistinguishable from a key another token holds; `409` naming
**both** conversation ids when this token already answers to `to`; `413` naming the 2 KiB cap; JSON
`405` with `Allow: POST`.

### Files
- `internal/sources/repoint.go` (new) — `Repoint`, `RepointResult`, `ErrSessionTaken`,
  `SessionTakenError`, the alias bookkeeping; runs under the package lock, for the same reason
  `Post` does.
- `internal/server/sessions.go` (new) — the handler, `repointBody`/`repointReply`, error mapping.
- `internal/server/server.go` — route registered under `requireToken`.
- `internal/store/meta.go` — `SourceAliases`.
- `internal/store/store.go` — `metaTextProblem` checks alias keys and values in sorted order, so
  the new field is not the hole in "everything in `meta.json` is checked before the encode".
- `internal/sources/post.go` — alias pass in `resolve`, `aliasedTo`; `internal/sources/event.go` —
  `checkSessionKey`, package doc.
- `internal/server/helpers_test.go` — exposes the test server's data dir as `Dir`, so a test can
  read the log file itself.

### Tests (17 new, all green)
`internal/sources/repoint_test.go`: `TestRepointMovesTheKeyAndNothingElse` (id unchanged, log bytes
compared against the file, next event under the new key appends, one conversation),
`TestRepointLeavesTheOldKeyResolving` (both keys resolve to one conversation id; an event under the
retired key is answered there rather than opening a new one), `TestRepointTwiceLeavesOneLiveKey`
(one live key, every alias names it, all four keys resolve to the one conversation),
`TestRepointOntoAKeyInUseIsRefusedNamingBothConversations` (409 names both ids, nothing moved,
logs unchanged; same refusal for a key another conversation only holds as an alias),
`TestRepointReachesNoOtherTokensSession` (a token cannot re-point a key it does not hold — 404 —
and two tokens holding the same string move their own copies only),
`TestRepointRetryUnderTheOldKeyIsANoOp`, `TestRepointOntoItselfChangesNothing`,
`TestRepointBackToARetiredKey`, `TestRepointChecksBothKeys`.

`internal/server/sessions_test.go`: `TestRepointRequiresASourceToken`,
`TestRepointMovesTheKeyAndNothingElse` (end to end: reply shape, log bytes identical, events under
new and retired keys both land in the one conversation), `TestRepointReachesNoOtherTokensSession`
(the two-token proof over HTTP: `harness-two` moves its own copy, `orc.ai`'s conversation and log
untouched and still posting fine; a third token gets 404 naming the session and nothing else),
`TestRepointOntoAKeyTheSameTokenAlreadyUsesIs409` (body names both conversation ids and the taken
key), `TestRepointTwiceLeavesOneLiveKey`, `TestRepointRefusesBodiesThatAreNotTwoKeys`
(missing/blank/whitespace/over-long keys, unknown field, 413), `TestRepointRouteWrongMethod`,
`TestRepointWritesOnlyTheMeta` (everything but `source_session`/`source_aliases`/`updated` is
identical, and the entry read back is field-for-field the same).

The byte-for-byte assertions read `<data_dir>/conversations/<id>/log.jsonl` directly rather than
going through the store, so a re-point that rewrote or re-created the file could not pass by
reading itself back.

### README
Sources gains two sentences on what a source does when its own id changes — re-point the old string
at the new one and post under the new one; anything still arriving under the old is answered by the
same conversation, so a rename can happen mid-run — plus the aliasing outcome (`aliased: true`,
`meta.source_aliases`, flat not chained), the namespace rule, the 409 rule and the no-op. The
Status section's endpoint list names the new route, and the Compaction bullet no longer claims
"there is no repoint endpoint in this version"; it now says a re-point renames the conversation that
already holds the key and moves no source to a compacted one's child, which is still out.

### Verification
`gofmt -l .` clean; `go build ./...`, `go vet ./...`, `go test -count=1 ./...` all pass (whole
repo, no skips). `-race` is unavailable in this container (no cgo); no new goroutines were added —
`Repoint` runs under the same package lock `Post` already takes, and the store's own locking is
unchanged.

### Left out on purpose
Nothing in this version retires an alias, so a retired string stays addressed to the conversation
that retired it for the life of that conversation: reusing such a name for a brand-new run is the
409 that says who holds it. Dropping aliases (or expiring them) is a separate decision, and README
states the current invariant rather than implying an escape hatch.

Changes are left uncommitted, as the ticket asked.

---

# review - 6b8a9844bde7

## Review: verdict — take it as it stands

All seven acceptance criteria are met, the code builds and tests green, and nothing outside the ticket's reach was touched. Two judgment calls deserve a sentence of record (line-budget accounting, alias-vs-live lookup order); neither changes the verdict. Details below, in fix-order importance — which is mostly "nothing to fix, but know this."

## 1. Acceptance criteria, one at a time

1. **`POST /v1/sources/sessions/repoint` `{from,to}`, bearer-auth, moves the mapping, id unchanged, log untouched byte-for-byte** — Met. Route registered under `requireToken` (`internal/server/server.go:168`); `Repoint` (`internal/sources/repoint.go`) is one `UpdateMeta`, never opens the log. The byte-for-byte claim is proved the right way: `logBytes`/`logFile` read `<data_dir>/conversations/<id>/log.jsonl` straight off disk (the new `Dir` field on `testServer` exists for exactly this), so the store can't vouch for itself. `TestRepointWritesOnlyTheMeta` additionally diffs every other meta field and the log entry field-for-field.
2. **Event with `session: to` after a re-point appends to the same conversation** — Met, tested at both levels (`TestRepointMovesTheKeyAndNothingElse` ×2: one conversation, two entries, no second conversation opened).
3. **`from` looked up in the caller's namespace only, two-token proof** — Met. `resolve` and the collision scan both filter `m.Owner == subject`; a stranger gets the plain `ErrNoSession` 404 indistinguishable from a never-opened key. `TestRepointReachesNoOtherTokensSession` exists at sources level and over HTTP: two tokens sharing one string move their own copies, and the untouched token's log bytes and next event prove nothing leaked across.
4. **409 naming both conversation ids when `to` is in use by the same token** — Met. `SessionTakenError.Error()` names `to`, both conversation ids, and both session strings; `replyRepoint` maps it to 409 verbatim. Tests assert both ids appear in the body and that nothing moved. Notably the check is *stronger* than the ticket's wording: `aliasedToOrLive` also refuses a target another conversation of the token holds only as a **retired alias**. I verified this is not gold-plating — without it, `a` retired by conversation A could be taken live by conversation B, breaking the "one string, one conversation per namespace" invariant the 409 message and README claim.
5. **Alias decision reported, implemented if ≤ ~30 lines, both keys resolve, README says which happened** — Met, with one accounting note below. Implemented; `TestRepointLeavesTheOldKeyResolving` proves both keys resolve to one conversation id and that a late event under the retired key lands there instead of opening an empty twin. README states the outcome (`aliased: true`, `meta.source_aliases`, flat not chained) in two dedicated bullets.
6. **Two re-points leave exactly one live key, no chain to a stale string** — Met. The rewrite re-points every alias naming the replaced key and deletes an alias equal to the target (so a key never aliases itself). `TestRepointTwiceLeavesOneLiveKey` at both levels: one live key, every alias names it, all four strings resolve to the one conversation. I hand-traced the tricky interleavings — b→a after a→b (old key taken back live, no self-alias), retry-under-old-key where the move already happened (in-`UpdateMeta` `prev == to` no-op, alias record untouched, `aliased: true` preserved), stale aliases (value ≠ live key) resolving nothing, delete-during-range (assigning only existing keys during iteration — deterministic per the Go spec). All hold.
7. **README's Sources paragraph gains the two sentences** — Met: "When a source's own id changes it re-points the old string at the new one and posts under the new string from then on. Anything still arriving under the old one is answered by the same conversation…" Bolding is established README idiom (17 other uses).

## 2. Correctness

**Ran:** `go build ./...`, `go vet ./...`, `go vet -tags routercheck ./...` (the second vet the repo gate demands), `gofmt -l .` clean, `go test -count=1 ./...` — whole repo green, and the 17 named Repoint tests individually `-run` green. `-race` genuinely unavailable (no cgo, no gcc) — the submission's disclosure is accurate and matches what `scripts/check` itself documents about the cgo-less image. `check.sh` needs a live router and is out of scope for this change.

**Claims verified against the code:** 17 new test functions (9 sources + 8 server), matching what was listed. The "about 26 lines" alias claim is honest for its stated scope (meta field + resolve's second pass + `aliasedTo` + the bookkeeping in `UpdateMeta`/`aliasedToOrLive` ≈ 26–27 non-comment lines); including the 16 lines added to `metaTextProblem` the total is ≈ 42. Whether the store validation counts against the ticket's "about 30 lines" is a judgment — the ticket's parenthetical framed the cost as the map-plus-`Resolve`-lookup, the run disclosed its scope and the decision transparently, so the reporting criterion is met. The next agent should just know the fuller number if anyone re-litigates the budget.

**No out-of-scope changes:** every touched file is the endpoint, its route, the shared `checkSessionKey` extraction (one rule, three field names — no behavior change for events), the store field + its validation + 2 validation test rows, the test-only `Dir` helper field, and the README — where the old "There is no repoint endpoint in this version" sentence would have become a lie, so editing the Compaction bullet was obligatory and the replacement is accurate (re-point renames the holder; moving a source to a compacted conversation's child stays on the "Not in this version" list, and compaction children genuinely never inherit `source_session` — I checked `store.Create`/`compactor`).

**Concurrency:** `Repoint` takes the same package `mu` as `Post` for its read-decide-write; `UpdateMeta` re-reads under the store's per-conversation lock; no new goroutines. The 409 scan against the `List` snapshot is safe under `mu`. Single-process assumption is the repo's existing documented stance, not new exposure.

**Edge cases I probed for holes and found none:** `to` equal to `src`'s own live key or own alias (no-op, sensible `aliased: true`); `from == to` returns before any write; alias keys/values run through `metaTextProblem` in sorted key order so the JSON-safety promise of `meta.json` doesn't have a new hole; `decodeBody`'s `DisallowUnknownFields` + `MaxBytesReader` give the 400-names-the-field/413-named-limit behavior claimed; the 2 KiB cap is provably sound — worst *accepted* body is two 128-byte keys with Go-default `<`/`>`/`&` escaping (the one case where the comment's "one byte into six" is literally true for a *valid* key), ≈1.6 KiB.

## 3. Style

This is written in the house voice, closely: file headers mirror `post.go` and `events.go` almost clause for clause; the reasoning-first comment idiom ("What does not move is the point of the endpoint") is consistent; error-type doc in `event.go` was updated rather than left to drift; test names are sentences that state the promise, as throughout. README bullets match the Sources section's cadence, and the new 401/405/error bodies reuse the existing helpers so they're byte-identical to the rest of `/v1/sources/*` by construction, not by restatement.

**Cosmetic only, not worth a follow-up on its own:** a stray blank line was added between the aliases block and the `offers :=` loop in `metaTextProblem` where the surrounding blocks run contiguous.

**One recorded divergence, behaviorally inert:** the ticket's parenthetical sketched the alias map as "consulted first in `Resolve`"; the implementation consults live keys first and aliases second, with the reason (live is a claim, an alias is a trace) argued in both code and README. The two orderings can only differ in a live/alias overlap state that the 409 scan makes unreachable through the API, and both satisfy the "both keys resolve to one conversation id" criterion. No action needed; noted so nobody re-reviews it as a mismatch.

**Tree state:** unmodified by this review — same modified/untracked set and identical `git diff --stat` as at receipt; nothing was formatted, fixed, or written.

---

# commit - e1d179d66c25

## Committed, and the branch sits on main's tip — one commit, nothing else

`837e677 Re-point a source's session key, and let the retired one keep resolving` — one commit on `repoint-source-session-key-58c91625`, parent `8fe6126` = main's tip. Working tree clean, no rebase in progress, nothing pushed, no history rewritten.

## 1. What was staged

`git status --porcelain` at receipt listed 8 modified and 4 untracked files, and every one of them is this task's work — the review had already walked the same set and found nothing outside the ticket's reach, and re-reading each diff agreed. Staged by name, not `git add -A`; there was no build output, scratch file or editor leftover in the tree to exclude (the `.devenv/` module cache is absent here, and `go build` was run into a `mktemp -d` so nothing dropped a binary in `/work`).

```
M  README.md
M  internal/server/helpers_test.go     (test-only Dir field)
M  internal/server/server.go           (route under requireToken)
A  internal/server/sessions.go
A  internal/server/sessions_test.go
M  internal/sources/event.go           (checkSessionKey, package doc)
M  internal/sources/post.go            (alias pass in resolve, aliasedTo)
A  internal/sources/repoint.go
A  internal/sources/repoint_test.go
M  internal/store/meta.go              (SourceAliases)
M  internal/store/store.go             (metaTextProblem covers the new field)
M  internal/store/store_test.go        (2 validation rows)
```

The commit message is in the repo's voice — subject plus reasoning-first body, as `git log` shows for the preceding commits.

## 2. Checks: before the rebase, and after — side by side

Run from the repository root, the way the project's own instructions describe them: `config.yaml`'s `checks.run` gate, plus the two extra clauses `scripts/check` adds on top of it.

| step | commit as it stood | rebased tree |
|---|---|---|
| `go build -o <scratch>/ ./...` | pass | pass |
| `go vet ./...` | pass | pass |
| `go vet -tags routercheck ./...` | pass | pass |
| innerHTML grep of `web/` (exit 1, no match) | pass | pass |
| `git ls-files '*.go' \| xargs gofmt -l` (empty) | clean | clean |
| `go test -count=1 ./...` (all 9 packages) | pass | pass |
| `-run Repoint` in `internal/sources` + `internal/server` | pass | pass |

**passed before, passed after.** Whole repo, no skips, nothing flaky between the two runs.

One gate clause could not be run here and was not silently skipped: `scripts/check`'s last step is `go test -race ./...`, and `-race requires cgo; enable cgo by setting CGO_ENABLED=1` — this container has no cgo and no gcc, exactly the cgo-less image `scripts/check`'s own comment describes when it says the merge gate in `config.yaml` runs plain `go test ./...` for that reason. So the `-race` bar is unmeasured in this environment, before and after alike; the coder's submission said the same and the review confirmed it. No new goroutines came in with this change — `Repoint` takes the same package `mu` that `Post` already takes.

`./check.sh` is the real-router check and needs `ORCMAN_CHECK_BASE_URL`; out of scope for this change and not run.

## 3. The rebase

`git rebase main` answered `Current branch repoint-source-session-key-58c91625 is up to date.` — the branch was cut from `8fe6126` and main had not moved since, so the commit's parent already *was* main's tip. **No conflicts, nothing resolved, nothing dropped.** Main was re-read after the checks and is still `8fe6126`, so no second rebase was needed.

## 4. Where it ended

```
$ git log --oneline -3
837e677 Re-point a source's session key, and let the retired one keep resolving
8fe6126 Merge branch 'choice-offer-ui-d0948655'
2061611 Render each offer once as a question block with real answer buttons

$ git merge-base --is-ancestor main HEAD   -> 0
$ git rev-list --count main..HEAD          -> 1
$ git status --porcelain                   -> (empty)
```

Exactly one commit on top of main's tip, and the tree it produces is the tree that was tested.

## 5. For the next agent

- The branch carries the whole feature in one commit; anything of this ticket's that is still missing is not a git problem.
- Two things the review recorded that are worth knowing but asked for no change: the alias line budget is ~26 non-comment lines for the scope the ticket's parenthetical framed (meta field + `resolve`'s second pass + the bookkeeping), or ~42 once `metaTextProblem`'s validation lines are counted — the run disclosed its scope, and the ticket's ≤30 decision stands either way; and `resolve` consults live keys *first* and aliases *second*, where the ticket's parenthetical sketched the alias "consulted first", a divergence made behaviourally inert by the 409 scan and argued in both the code and README.
- Cosmetic, deliberately left alone because it is not this run's work to polish: a stray blank line between the aliases block and the `offers :=` loop in `metaTextProblem` (`internal/store/store.go`), where the surrounding blocks run contiguous. gofmt does not care and nothing else noticed.
- `-race` remains unrunnable in this container; anyone who wants the local bar's strictest step needs a cgo toolchain.
