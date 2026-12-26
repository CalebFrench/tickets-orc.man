---
id: random-conversation-names-765f27bb
agent: commit
priority: 3
decisions: 1
history:
  - {run: a46e77ac1afb, agent: coder, start: "2026-12-25T11:04:14.593752738Z", end: "2026-12-25T11:18:30.912246492Z",
    exit: 0}
  - {run: 2f5c5779c296, agent: review, start: "2026-12-25T11:18:32.920508971Z", end: "2026-12-25T11:27:26.611877243Z",
    exit: 0}
  - {run: 1e24566a96b3, agent: commit, start: "2026-12-25T11:38:00.780640951Z", end: "2026-12-25T11:42:04.001473311Z",
    exit: 0}
---
# Name new conversations from word lists

## Description

New conversations are called `general` - `web/app.js:561` posts `{title: "general"}` and that string
is what the list carries forever - and the row then tacks the newest message behind it, so the list
reads `general — right so what i was saying about...` for every chat and nothing distinguishes them.

Generate a name instead: **three words drawn from static word lists embedded in the binary**, fixed
at creation, stored in `meta.Title` like any other title. Not the last message, not a summary, not a
model call. The name is chosen once, by Go code, from tables in the repository, and it never changes
afterwards.

Three words is the whole spec: enough to be memorable (`otter lantern bridge`), short enough to fit a
row on a phone without ellipsis, and random enough that two chats do not collide in the eye.

## Acceptance criteria

- creating a conversation **with no title** yields a generated name: three lowercase words,
  single-space separated, no leading or trailing space, each drawn from the embedded lists. The
  `POST /v1/conversations` body's `title` field stays authoritative when it is present - sources and
  any caller that names its own conversation still get the name they asked for.
- generation is local and deterministic in shape: no network call, no model call, no read of any
  file outside the binary. A test asserts the shape (word count, case, separators) over a few hundred
  draws without pinning any particular name.
- the words come from lists in the repository that a person can read and edit, with the count of
  words per list in a comment so the size of the space is stated rather than guessed.
- the name is stored once at creation and never regenerated: `GET` on the conversation, `List`, a
  restart and a page reload all report the same three words. Two reads of the same conversation must
  not disagree.
- the list row shows **the name and nothing else from the transcript**: no ` — ` snippet of the last
  message. `last` stays in the `GET /v1/conversations` JSON for anything else that wants it; the row
  simply stops printing it.
- a duplicated name is legal and stays that way - the id is the key and the UI already opens by id -
  so the code must not loop looking for an unused name, and a test says so by drawing twice from a
  deliberately tiny list and accepting the repeat.
- compaction keeps the name: the conversation that continues another keeps `Title` as it was, so a
  long chat does not turn into `fog harbour kiln` halfway through and lose its place in the list.
- the header above the transcript shows the same three words the list shows, so the page and the row
  agree.
- nothing about a generated name is treated as secret or as an identifier: it is a label, it is not
  used for lookup anywhere, and paths and ids are unchanged.

## Plan

One new file in the package that owns creation - `internal/server` or a small
`internal/naming` - holding the word lists and a `Name()` that draws three entries. The draw uses the
same randomness `store.NewID` already uses rather than a fresh source seeded from the clock, because a
name generator that returns the same name on every process start is a bug that looks like a feature
until two conversations are indistinguishable.

`handleCreate` calls it when the request's `title` is empty; `web/app.js` drops the snippet from the
row (`tab.textContent` around line 481) and stops posting `{title: "general"}` at line 561 so the
server is the one that names.

Tests: the shape test over many draws, one HTTP test that an untitled create returns three words and
a titled create returns what was asked, and one that a restart keeps it.

Out of scope: renaming by hand, model-generated titles, emoji, and any non-ASCII word list.

_Agents append their results here as they work._

---

# coder - a46e77ac1afb

## What was built

New conversations are now named by three words drawn from word lists compiled into the binary, stored once in `meta.Title` like any other title.

### New files
- **`internal/naming/naming.go`** — package `naming`: three read-and-editable word lists (96 creatures × 96 objects × 96 places = **884,736** names, counts stated in the comment above the lists) and `Name()`, which draws one word per slot and joins them with single spaces. The draw is `crypto/rand` — the same entropy `store.NewID` reads — reduced to a list index by uint16 rejection sampling (uniform, no modulo bias, same reasoning as `store.randID`). One draw per slot, no uniqueness hunt; `Name()` never loops looking for an unused name. No network, no model call, no file read.
- **`internal/naming/naming_test.go`** — `TestNameShape`: 500 draws checked for shape (`^[a-z]+ [a-z]+ [a-z]+$`, so case/separators/edge-spaces are pinned) and provenance (word *i* ∈ list *i*), plus the documented list sizes, plus many-distinct-names — no particular name pinned. `TestRepeatsAreAcceptedNotSearchedAway`: two draws from deliberately one-word lists must come back equal — the code accepts the repeat instead of hunting. `TestPicksCoverTheList`: every entry is reachable (catches a mis-typed rejection bound).
- **`internal/server/naming_test.go`** — `TestCreateNamesTheUntitledAndKeepsTheNamed` (HTTP: untitled POST → three words; titled POST → asked-for title verbatim) and `TestGeneratedNameIsFixedOnceStored` (create → GET → List → GET again → **restart as a second `Store` over the same dir** → same three words every time; two reads cannot disagree).

### Changed
- **`internal/server/server.go`** — `DefaultTitle = "general"` removed; `createConversation` (shared by `handleCreate` and `handleSourceCreate`) calls `naming.Name()` when the trimmed body `title` is empty. A `title` that is present stays authoritative. Ids, paths and the `last` field in `GET /v1/conversations` JSON are unchanged — the name is a label and is used for no lookup.
- **`web/app.js`** — the boot open posts `{}` instead of `{title: "general"}`; `snippet()` is gone and a row prints `tab.textContent = row.title` — the name and nothing from the transcript; `render()` now sets `chatTitleEl.textContent = state.title`, so the header above the transcript shows the same stored three words as the row (status line unchanged).
- **`web/index.html`** — `<h2 id="chat-title" class="chat-title">` between the conversation list and the transcript.
- **`web/app.css`** — quiet styling for `.chat-title` (ellipsised, fixed line height when empty).
- **`internal/compact/compactor.go`** — the cut-over child now keeps `Title: meta.Title` verbatim; `continuedTitle` (which appended `" (continued)"`) deleted, so compaction cannot rename a long chat mid-life. `meta.continues` still carries lineage.
- **Tests updated to the new fact:** `internal/compact/cutover_test.go` (child's title must *equal* the parent's), `internal/server/api_test.go` (default → shape match; blank title → generated; GET meta compared to the create's own title), `main_test.go` (`TestV1APIIsWiredToTheDataDir` no longer expects a `"general"` row — it decodes the create reply and asserts the list carries that id under a generated three-word title), `web_test.go` — three new static tests in the file's existing style: the row shows the name only (no `row.last`/`snippet`/`" — "` in `renderConversations`), neither open posts `{title: "general"}`, and `#chat-title` sits above the transcript filled by `render` from `state.title`.
- **Docs kept honest:** README's `general`-default and `" (continued)"` lines rewritten; `internal/sources/post.go`'s `defaultTitle` comment amended (see scope note).

## Verification
- `go test ./... -count=1` — all packages green (naming, server incl. restart, compact cutover, root incl. web static tests).
- `gofmt -l .` empty; `go vet ./...` and `go vet -tags routercheck ./...` clean; the innerHTML grep passes.
- `./scripts/check` runs green up to its final `go test -race ./...`, which cannot run in this container (no C toolchain: `-race requires cgo`). The merge gate in `config.yaml` is plain `go test ./...`, which passes — this is an environment limit, not a repo failure.

## Scope notes (things I did beyond the letter of the plan, and why)
- **`internal/compact/compactor.go` + its test** — the acceptance criteria demand compaction keeps the name; the code previously appended `" (continued)"`, so this change was required by the ticket. README's compaction bullet corrected in the same stroke.
- **The header element** — the ticket requires "the header above the transcript shows the same three words"; the page had no title above the transcript at all (only the status line below it), so a `#chat-title` heading fed by `render()` is the minimal implementation.
- **`main_test.go`** — it asserted the list carries a `"general"` row; the ticket's change necessarily falsifies it.
- **Deliberately left alone:** `internal/sources`' `defaultTitle = "general"` (the conversation a first *source event* opens). The ticket's plan names only `handleCreate`/the POST body path; sources key by their own session, never by a title, so that row label is behaviorally irrelevant and changing it is out of scope. Only its now-stale justifying comment was amended. Manual renaming, model titles, emoji and non-ASCII lists remain out of scope as stated.

The tree is left uncommitted as instructed.

---

# review - 2f5c5779c296

## Verdict: take it as it stands

I reviewed the uncommitted work on `random-conversation-names-765f27bb` (base `c91373e`): 11 modified files plus untracked `internal/naming/` and `internal/server/naming_test.go`. All nine acceptance criteria hold, the build and every gate that can run in this container are green, and the code reads like the rest of the repository. Two cosmetic nits and one disclosed judgment call, below — none blocks the merge.

## Acceptance criteria, one at a time

- **Untitled create → generated name; `title` authoritative when present.** `createConversation` (`internal/server/server.go:446-449`) trims the body title and calls `naming.Name()` only when empty; the same path serves the source create. `TestCreateNamesTheUntitledAndKeepsTheNamed` posts `{}` (exactly what the page sends) and an explicit title; `TestCreateConversationKeepsTitleAndModel` covers whitespace-only titles falling through to generation. Verified by running: pass.
- **Local, deterministic in shape, no network/model/file read; shape test over hundreds of draws.** `internal/naming/naming.go` imports only `crypto/rand` and `strings`. `TestNameShape` does 500 draws against `^[a-z]+ [a-z]+ [a-z]+$` (anchors also rule out edge/double spaces) plus list-membership provenance, without pinning a name. Pass over 10 repeats.
- **Readable/editable lists with counts in a comment.** Three lists, 96 words each — I counted them independently: 96/96/96, matching the comment and `884,736` stated; `TestNameShape` fails if a future edit lets the comment and the lists drift. No intra-list duplicates.
- **Stored once, never regenerated; GET/List/restart agree.** `TestGeneratedNameIsFixedOnceStored` reads create → GET → list → GET → a second `Store` over the same dir (the repo's own established model of a restart, per `helpers_test.go`'s comment). All agree. Reload path: `openConversation` resumes from `meta.title`; no read-side generation exists anywhere.
- **Row shows the name and nothing else; `last` stays in the JSON.** `renderConversations` is now `tab.textContent = row.title`; `snippet()` is gone; `conversationRow.Last` and `s.lastText` are untouched. `TestConversationRowShowsTheNameOnly` pins the line and bans `row.last`/`snippet`/`" — "` from the function body.
- **Duplicates legal, no uniqueness hunt.** `nameFrom`/`pick` draw once per slot; the rejection loop in `pick` redraws a *number*, never a name, and is explicitly commented as such. `TestRepeatsAreAcceptedNotSearchedAway` draws twice from one-word lists and demands the repeat.
- **Compaction keeps the name.** `internal/compact/compactor.go` passes `Title: meta.Title` verbatim; `continuedTitle` deleted and zero references to it or `DefaultTitle` remain anywhere in the tree. `cutover_test.go` now asserts child title *equals* parent's.
- **Header shows the same three words.** No such element existed at base (confirmed with `git show HEAD:web/index.html`), so the added `<h2 id="chat-title">` between the list and transcript is the minimal honest implementation; `render()` fills it from `state.title`, which every open path assigns from `meta.title` or the create reply. `TestTranscriptHeaderNamesTheConversation` pins position and wiring.
- **Name is a label, not an identifier; ids/paths unchanged.** No change to `store` ids, paths, or lookup; `handleList` keys rows by id. Nothing new treats a title as a key.

## Runs I did (nothing that writes)

- `go build -o <mktemp>/ ./...` — OK; `go vet ./...` and `go vet -tags routercheck ./...` — clean; `gofmt -l` on both tracked Go and the new untracked files — empty; the `innerHTML` grep clause from `scripts/check` — clean.
- `go test ./... -count=1` — **all 13 packages green**, including the root package's static web tests and the main-process test that no longer expects a `"general"` row. New tests re-run `-count=10`/`-count=5` without flakes.
- `go test -race` genuinely cannot run here: no `gcc`/`cc`, `CGO_ENABLED=0` → "-race requires cgo". The coder's note is accurate, and the `config.yaml` merge gate is plain `go test ./...`, which passes.
- Checked rejection math by hand: `limit = 65536 − 65536 % n` gives uniform draws (`n=96` → limit 65472, 682 values per word); `TestPicksCoverTheList` confirms reachability, and 20,000 draws per 96-word list is ~40× the coupon-collector expectation, so no flake risk.
- **Tree is byte-for-byte what I was handed**: `git status --porcelain` before and after identical; build output went to a temp dir, caches live under `/tmp`; I wrote nothing to `/work`.

## Written to the codebase's style — yes

The prose-rationale comment idiom, test naming, and helper reuse (`newTestServer`, `mustCreate`, `wantIn`, `jsFunctionBody`, `readSiteFile`) all match the existing files. README updates are in the README's own register. Line lengths unremarkable against existing norms.

## Nits (fix in this order, none blocking)

1. **`web/app.js:635-636`** — the edited `newConversation` comment wraps raggedly mid-sentence: `// an open like any other: click *New chat*,` ends a short line and `// then a conversation chip, ...` continues. Rewrap the sentence to the file's ~90-column rhythm.
2. **`internal/naming/naming.go`, `nameFrom`** — the variadic `lists ...[]string` exists so the repeat test can pass one-word lists, but it also permits `nameFrom()` to return `""`. Taking exactly three slices (or guarding `len(lists) != 3`) would close that; the production call site only ever passes three, so it is shape-only.

## Judgment call worth a conscious yes

`internal/sources/post.go:338` still labels a source-event-opened conversation `"general"` (only its stale comment was amended, change disclosed in the submission). This is defensible — the ticket's plan names only `handleCreate` and the POST body, and the event path passes an explicit title, so it never hits the "no title" branch. But note `List` shows *all* metas, so a source-opened chat still appears in the person's list labeled `general` — the one surviving instance of the string the ticket's complaint was about. If the next agent or the product owner wants "no chat is ever called general", that constant is where it lives; the ticket as written does not demand it.

## What the next agent needs to know

Nothing must change to merge. If polishing, the two nits above, in that order. `-race` could not be exercised in this container (no cgo); anyone running the local `./scripts/check` bar on a machine with a C toolchain will be running the race suite for the first time on these changes.

---

# commit - 1e24566a96b3

## Committed, then rebased onto main — one commit, clean tree, checks green on both sides

### 1. Staged (only the task's own work)

`git status --porcelain` showed 11 modified files and 2 untracked paths, all of them this ticket's:

```
M  README.md
M  internal/compact/compactor.go
M  internal/compact/cutover_test.go
A  internal/naming/naming.go            (new)
A  internal/naming/naming_test.go       (new)
M  internal/server/api_test.go
A  internal/server/naming_test.go       (new)
M  internal/server/server.go
M  internal/sources/post.go
M  main_test.go
M  web/app.css
M  web/app.js
M  web/index.html
M  web_test.go
```

Staged by explicit path. Nothing was left behind and nothing extra came in — no build output, no scratch file, no editor leftovers (the tree contained none; `.gitignore` already keeps `/orc.man`, `/data/`, `.devenv/`, `/orc-agent/`, `/tickets/`, `/logs/` out).

### 2. Committed once

`f8607ea` — *"Name new conversations from word lists embedded in the binary"*, on `random-conversation-names-765f27bb`, base `c91373e`. Body follows the repo's own register (why `general` was wrong, the three 96-word lists and the stated 884,736-name space, crypto/rand + uint16 rejection, duplicates legal, `title` still authoritative, compaction keeping `meta.Title`, the row printing the name alone, `#chat-title`, and `internal/sources`' `defaultTitle` deliberately staying).

### 3. The commit as it stood, before anything moved (base `c91373e`)

Run per the project's own instructions (`config.yaml` `checks.run` = the merge gate; `scripts/check` = the stricter local bar):

| check | result |
|---|---|
| `go build ./...` (to a temp dir) | OK |
| `go vet ./...` | OK |
| `go vet -tags routercheck ./...` | OK |
| `git ls-files '*.go' \| gofmt -l` empty | OK |
| `grep -rn innerHTML web/` (exit 1, no match) | OK |
| `go test ./... -count=1` | **all 13 packages green** |
| `go test -race ./...` | **cannot run here**: no C toolchain, `CGO_ENABLED=0` → `-race requires cgo` |

The `-race` clause of `scripts/check` is unexecutable in this container; the merge gate in `config.yaml` is plain `go test ./...`, which passes. Confirmed by running it: `go: -race requires cgo; enable cgo by setting CGO_ENABLED=1`.

### 4. Rebased onto main

`main` had moved to `be96591` (3 commits ahead of the branch base: `12472cc` serve manifest/worker/icon without a session, `47fc503` delivery ladder → doubling waits + `delivery.attempts`, `be96591` the merge).

**One conflict, `main_test.go`, and it was only the import block:** main's side added `"fmt"`, this task's added `"encoding/json"`. Both are used by the merged file, so both were kept, in gofmt's order:

```go
import (
	"context"
	"encoding/json"
	"fmt"
	"io"
	...
```

Nothing was dropped from either side. Everything else auto-merged, and I verified the auto-merge rather than trusting it:

- `internal/server/server.go` — main's `PublicShell` gating in `Register` (line ~245) and this task's `naming` import + `title = naming.Name()` in `createConversation` (lines 66, 450–456) are both present.
- `README.md` — main's `delivery.attempts` prose (lines 139, 455, 464) and this task's generated-name lines (512–513) plus the corrected compaction bullet (317) coexist; no stale `` `general` `` or ` (continued)` text survives.
- main's new root test `TestServeRefusesAnAttemptCountItWillNotRun` is present in HEAD; the task's rewritten `TestV1APIIsWiredToTheDataDir` is intact.

`git add main_test.go && git rebase --continue` (with `GIT_EDITOR=true`, to keep the original message). No rebase left in progress; no `--ours`/`--theirs`, no force, no history before this run touched.

### 5. The two answers, side by side

| bar | before rebase (`f8607ea` on `c91373e`) | after rebase (`f8607ea` on `be96591`) |
|---|---|---|
| build | OK | OK |
| `go vet ./...` | OK | OK |
| `go vet -tags routercheck ./...` | OK | OK |
| gofmt (tracked Go) | clean | clean |
| innerHTML grep | clean | clean |
| `go test ./...` | 13/13 green | **13/13 green** |
| `go test -race ./...` | cannot run (no cgo) | cannot run (no cgo) |

**passed before, passed after** — done. The rebase broke nothing; nothing was already broken. New naming/server tests re-run `-count=3` after the rebase without flakes.

### 6. Where it ended

```
f8607ea Name new conversations from word lists embedded in the binary
be96591 Merge branch 'delivery-ladder-doubling-a5f05eef'
47fc503 Replace the delivery retry ladder with doubling waits and delivery.attempts
```

`git merge-base --is-ancestor main HEAD` → main **is** an ancestor of HEAD; `HEAD^` is `be96591`, main's tip, so the branch is exactly one commit on top of main. `git status --porcelain` empty. No remote is configured and `main` did not move while I worked (checked again at the end: still `be96591`). Nothing pushed.

### For the next agent

- **Nothing needs to change to merge.** The branch is the task's single commit on main's tip, and every gate that can run in this container is green on the rebased tree.
- **`-race` has never been run against these changes.** The container has no C toolchain (`CGO_ENABLED=0`), so `scripts/check`'s final line cannot execute here. The merge gate is plain `go test ./...` and passes, but anyone with a C toolchain running the local `./scripts/check` bar will be running the race suite on `internal/naming`, the new HTTP naming tests and the restart-in-a-second-`Store` test for the first time.
- **The review's two cosmetic nits were deliberately not touched** (the ragged comment wrap at `web/app.js:635`, and `nameFrom`'s variadic `...[]string` permitting an empty return). They are style-only, the review said nothing must change to merge, and a commit-and-rebase run is not where polish belongs — `f8607ea` is byte-for-byte the work that was reviewed, plus the import-line resolution.
- **Still open by judgment, as disclosed in the commit message:** `internal/sources/post.go`'s `defaultTitle = "general"` remains, so a conversation opened by a first *source event* still shows `general` in the list. The ticket's plan names only the untitled-create path, and an event post supplies its title explicitly so it never reaches the generation branch; if the product wants "no chat is ever called general", that constant is the one place left.
