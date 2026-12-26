---
id: chat-viewport-scroll-50b5a717
agent: commit
priority: 2
decisions: 1
history:
  - {run: be9028f3c4e6, agent: coder, start: "2026-12-25T21:58:14.948245786Z", end: "2026-12-25T22:58:17.825081434Z",
    exit: 0}
  - {run: 1713ec0c4c5f, agent: review, start: "2026-12-25T22:58:19.575606701Z", end: "2026-12-25T23:06:03.418764786Z",
    exit: 0}
  - {run: d98200f21ad2, agent: commit, start: "2026-12-25T23:11:36.969387635Z", end: "2026-12-25T23:13:46.001205096Z",
    exit: 0}
---
# Keep the composer pinned and the newest message in view

## Description

On a phone the app is wrong in three related ways, and they are one bug with three symptoms:

- the composer is not stuck to the bottom, and when the on-screen keyboard opens it does not come up
  with the rest of the layout - it ends up under the keyboard or off screen;
- the transcript renders in a box taller than the screen, so the page is scrolled to somewhere that
  is neither the top nor the bottom;
- when you send the first message, or a reply arrives, it is **not visible** - you have to scroll
  down to find the thing you just said.

Two concrete defects, both verifiable in the tree now:

1. `#transcript` (`web/app.css:226`) is `flex: 1` inside a `flex-direction: column` `main` with no
   `min-height: 0`. A flex item's default `min-height: auto` lets it grow to its content height, so
   the scroll box never becomes the size of the remaining viewport: it becomes as tall as the
   conversation, which pushes `#composer` below the fold and makes the transcript's own scrolling
   meaningless. This is the root cause of all three symptoms, and the fix is not cosmetic.
2. Autoscroll exists in exactly one place, `web/app.js:496` (`transcriptEl.scrollTop =
   transcriptEl.scrollHeight`), on load. Nothing scrolls when a message is appended, when a streamed
   delta arrives, or when the keyboard changes the space available.

What the app has to do instead: the composer is always on screen; the newest message is always on
screen, from the very first exchange; and the view follows new content while it is being followed,
without ever dragging a person back down while they are reading history.

## Acceptance criteria

- `#transcript` is the only scrolling region, and it is exactly the space the viewport has left after
  the masthead, the status line and the composer. Prove the mechanism, not just the look: the
  scrollable flex child carries `min-height: 0`, and a test asserts the composer's height plus the
  transcript's height plus the masthead's height is at most the viewport height.
- the composer's bottom edge sits on the viewport's bottom edge at rest, and `#input` is fully
  visible and focused-ready without any scrolling, at 360x640, 390x844, 412x915 and 768x1024.
- **with the on-screen keyboard open the composer stays visible.** The viewport meta carries
  `interactive-widget=resizes-content` so Chrome on Android shrinks the layout viewport to the space
  above the keyboard rather than overlaying it, and the JS fallback watches `visualViewport` and
  keeps the composer above `visualViewport.height` when the browser does not honour it. Record which
  of the two the phone actually used.
- opening a conversation puts you at the **bottom**, not the top, and that holds even when the first
  render is short and grows a moment later (markdown settling, an image, a `--masthead-height`
  change): re-assert the bottom on a `ResizeObserver` of the transcript's content rather than hoping
  one assignment lands at the right time.
- **the first message you send is visible without touching the screen**, and so is the reply to it:
  the send path scrolls the user's own entry into view immediately - before the model has started -
  and again when the reply arrives. A test asserts both, because "scrolled out of view on the very
  first exchange" is the bug being reported.
- streamed deltas keep the newest line in view for as long as the view is at the bottom, measured
  against a threshold of a few lines rather than `=== scrollHeight`, so a sub-pixel rounding cannot
  break following.
- a person who has scrolled up to read history is **never pulled back down** by arriving content,
  including by the end of a stream. Return to the bottom and following resumes on the same gesture,
  with no button needed; while they are away from the bottom, a "new messages" affordance appears and
  its tap scrolls to the latest.
- scrolling state survives the things that redraw the transcript: switching conversations resets to
  the bottom, a compaction handoff landing does not leave the view at the top, and a re-render from
  the poll's beat does not move the scroll position at all when the user is not following.
- `env(safe-area-inset-bottom)` is honoured: on a device with a home bar or a notch the composer sits
  above the inset, not under it, and `viewport-fit=cover` is set where the inset is used.
- textarea growth does not fight the pin: as `#input` grows the transcript shrinks to match, the
  composer's top edge moves up, and the newest message stays where it was rather than sliding off.
- the drawer, the offer buttons and the `status` line remain reachable and unchanged in behaviour:
  this ticket pins the composer and owns the scroll, nothing else.
- plain CSS and the existing ES modules - no library, no build step, no new asset the service worker
  has to learn about.
- `web_test.go` covers: bottom on open, bottom after send-before-reply, bottom after reply, following
  a stream, and **not** following when scrolled up. Each one asserts a position, not an absence of
  error.

## Plan

Three pieces, in this order.

`app.css`: `min-height: 0` on `#transcript`, the composer out of the scroll flow with
`flex: 0 0 auto` and `padding-bottom: env(safe-area-inset-bottom)`, and `viewport-fit=cover` plus
`interactive-widget=resizes-content` on the meta tag in `index.html`.

`app.js`: one `scrollToLatest()` and one `following` flag, the flag maintained by a single `scroll`
listener that computes distance-from-bottom against a threshold, called from the append path, the
stream-delta path, the conversation-open path, and the `visualViewport` resize path. One place owns
`scrollTop` afterwards - grep shows assignments only at `app.js:496` and the drawer's own line 612,
so there is nothing else to reconcile.

Verify on the installed app at a real phone width with the keyboard actually open, and write down
what was seen: viewport height at rest, `visualViewport.height` with the keyboard up, composer
`getBoundingClientRect().bottom`, and whether the first exchange was visible without scrolling.

Out of scope: virtualising the transcript, message timestamps, and any change to how the poll beat
works.

_Agents append their results here as they work._

---

# coder - be9028f3c4e6

## chat-viewport-scroll-50b5a717 — done, uncommitted on `chat-viewport-scroll-50b5a717`

Five files touched: `web/index.html`, `web/app.css`, `web/app.js`, `web_test.go`, `README.md`. Plain CSS and the existing ES module; no new assets, no libraries, no build step. `git status` shows exactly those five modified; nothing committed.

### The mechanism

**The column fits** (the root cause was the scrollable flex child carrying the default `min-height: auto`, so the transcript box grew to the conversation instead of the viewport's remainder):
- `#transcript` gains `min-height: 0` — it is now exactly the space left after masthead, title, status line and composer, and `main` gains `overflow: hidden`, so it is the page's only scrolling region.
- `#composer` gains `flex: 0 0 auto` and `padding-bottom: calc(0.75rem + env(safe-area-inset-bottom))`; the meta gains `viewport-fit=cover`, so the inset is honoured rather than covered. The composer is the column's last row: its bottom edge is the viewport's bottom edge, and textarea growth takes height off the transcript's remainder (the composer's top edge moves up; the newest message stays on screen).

**One scroll owner** in `app.js`: one `following` flag whose only writer is `setFollowing` (which also shows/hides the affordance, so the pill can never disagree with the view), one `scrollToLatest()` — the file's only `transcriptEl.scrollTop` assignment besides the drawer's own — one `scroll` listener that maintains the flag against `followSlackPx` (four body lines, not `=== scrollHeight`). It is called from `send`'s optimistic append (unconditionally: your own words appear before the model starts), from `render` only while following (deltas, beats, compaction handoffs), from every conversation open and switch, from the boot render, and from the new-messages tap. A scrolled-up reader is never pulled back; the "New messages ↓" pill (in the markup, hidden, absolutely anchored to the composer's top edge so a growing textarea carries it up) resumes following on the tap.

**Late growth and the keyboard**: a `ResizeObserver` over the transcript box and its entries re-asserts the bottom when content settles after the first render (render re-observes fresh children, un-observing the outgoing ones). The meta carries `interactive-widget=resizes-content`; `pinComposerToViewport()` detects a browser that ignores it (innerHeight ≠ visualViewport.height) and pins `main`'s height to `visualViewport.height`. Which mechanism the device took is recorded on `main` as `data-viewport-pinning` — the readable answer to "meta or fallback", since this container has no phone to ask.

### Tests (`web_test.go`)

- `TestTranscriptCarriesTheFlexFloorThatMakesItTheOnlyScrollRegion` — pins the declarations read out of the shipped CSS/HTML, including the `min-height: 0` whose absence *is* the bug.
- `TestComposerAndTranscriptFitEveryPhoneViewport` — lays the column out with the numbers parsed from the sheet (masthead 48, title, status+margin, textarea rows/padding/border/min-height, safe-area 0) and asserts at 360×640, 390×844, 412×915, 768×1024: masthead + transcript + composer ≤ viewport, transcript exactly the remainder, composer's bottom edge on the viewport's bottom edge. It floors the transcript at its parsed `min-height`, so deleting the declaration fails all four viewports with "the composer is below the fold" — verified by removing it and watching the test bite.
- `TestTheTranscriptHasOneScrollOwner` — the ownership invariants: one scrollTop assignment (inside `scrollToLatest`), one flag writer, one scroll listener, `render` scroll-free except through the flag, `send` scrolling after its append, opens and boot re-asserting, the watcher's guard, the keyboard recording.
- `TestViewportScrollBehaviourUnderNode` — the shipped `app.js`, whole, under a stub DOM with a one-dimensional layout model (content-height leaves, clamping scroll box that dispatches `scroll`, a reply stream delivering exactly the chunks pushed, scriptable `ResizeObserver`). 30 position assertions covering the ticket's list: bottom on open; growth-after-first-render stays at bottom; switch from a scrolled-up view lands at bottom; the **first exchange** — user entry in view at send with zero stream bytes pushed (`scrollTop 860 of 1260`), reply last and on screen at bottom; stream followed at and near bottom; scrolled-up view unmoved during the stream, at stream end, and by the beat's redraw; pill shows away from bottom, tap returns, following resumes, beat while following keeps the bottom; keyboard records `resizes-content` vs `visual-viewport-fallback` with the composer's bottom edge on the visible band in both; textarea growth shrinks only the transcript with the newest line still in view. Verified the harness reports 11 false failures against the pre-fix `app.js` (`git show HEAD:web/app.js`) and all-true against the new one. Skips without Node, per the existing smoke-test precedent.

### Verification

`go build ./...`, `go vet ./...`, `go vet -tags routercheck ./...`, the `innerHTML` grep, and `go test ./...` all pass (root suite plus every internal package). `./scripts/check`'s `-race` leg cannot run here — the container has no C toolchain for the race runtime, exactly the case its comment describes; everything up to that line was run by hand. The on-device walk (real `visualViewport.height`, safe-area insets, thumb-feel of the follow slack) is a browser I do not have, and is recorded as such in the README paragraph I added under "Chatting in a browser".

Existing behaviour untouched: the drawer still owns its own `drawerEl.scrollTop = 0`, offers, status line, auth, push and polling are unchanged (their tests all still pass), and the diff adds no route, endpoint or asset.

---

# review - 1713ec0c4c5f

## Verdict: I would take this as it stands — with one honest, environment-blocked gap and a handful of minor notes

This is a review of the uncommitted diff on `chat-viewport-scroll-50b5a717` (five files: `web/index.html`, `web/app.css`, `web/app.js`, `web_test.go`, `README.md`). Judging the first question — does it do what the ticket asked — then correctness, then style.

### 1. Acceptance criteria, one at a time

- **`#transcript` is the only scrolling region, `min-height: 0`, test asserts the sum** — yes. `web/app.css:247` carries `min-height: 0`, `main` gains `overflow: hidden`, composer `flex: 0 0 auto`. `TestComposerAndTranscriptFitEveryPhoneViewport` lays the column out from the parsed sheet and asserts masthead+transcript+composer ≤ viewport at 640/844/915/1024; I reproduced the coder's claim that deleting the declaration makes it bite (via the floor logic it models `min-height: auto` as the conversation height).
- **Composer bottom on the viewport's bottom edge, `#input` visible, four phone viewports** — asserted in the same geometry test (`bottom == viewportH`). "Focused-ready" rides existing focus behavior, untouched by the diff.
- **Keyboard: composer stays visible; meta + JS fallback; record which the phone used** — the *mechanism* is fully there: `interactive-widget=resizes-content` on the meta, `pinComposerToViewport()` watching `visualViewport` resize/scroll and pinning `main`'s height, mode recorded on `main`'s `data-viewport-pinning`. But **the actual recorded observation is missing**: the ticket's "record which of the two the phone actually used" and the plan's "viewport height at rest, `visualViewport.height` with the keyboard up, composer `getBoundingClientRect().bottom`, first exchange visible" were not done — no browser or phone exists in this container. The coder said so plainly and wrote it into the README as an operator pass. This is the one criterion that is not met, and it is honestly declared, not hidden.
- **Bottom on open, re-assert on `ResizeObserver`, late growth** — yes: `contentWatcher` over the transcript box and its entries (un-observe outgoing / observe incoming in `render`), tested by harness steps `openAtBottom` / `growthKeepsBottom`.
- **First send visible before the model starts; again on reply** — yes: unconditional `scrollToLatest()` after `send`'s optimistic append, and reply arrival lands through `render`→follow / `finally`. Harness asserts `noReplyStartedYet` (zero stream bytes pushed) plus `userVisibleOnSend` and `replyAtBottom`/`replyVisible`. This is the reported bug and the test pins it.
- **Streamed deltas followed with a few-line threshold** — `followSlackPx = 4 * 16 * 1.5` (96px), single scroll listener; not `=== scrollHeight`. Tested.
- **Never pulled back; return resumes on the same gesture; pill** — `render` scrolls only `if (following)`; the scroll listener recomputes the flag so reaching the bottom by thumb resumes following with no button; `#new-messages` (in markup, hidden, absolutely anchored to the composer's top edge so textarea growth carries it up) shows/hides only from `setFollowing`. Harness covers parked-through-stream, parked-at-stream-end, pill shows, tap returns, following resumes.
- **Scroll state survives redraws** — switch resets (`scrollToLatest` after `selectConversation`/`newConversation`), boot re-asserts, beat redraw moves a parked view zero pixels (`beatLeavesParkedView`) and keeps a following view at bottom (`beatKeepsFollowingAtBottom`).
- **`env(safe-area-inset-bottom)` + `viewport-fit=cover`** — both present, both pinned by the CSS/HTML test.
- **Textarea growth does not fight the pin** — `flex: 0 0 auto` composer, transcript absorbs growth; harness scenario 11.
- **Drawer, offers, status unchanged** — diff touches none of them; the drawer keeps its own `drawerEl.scrollTop = 0`; their tests pass.
- **No library, no build step, no new asset** — confirmed; `sw.js` caches nothing, so nothing to teach it.
- **`web_test.go` covers the five required behaviors with position assertions** — all five are in `TestViewportScrollBehaviourUnderNode`, and each asserts a numeric position, not an absence of error.

### 2. Correctness — what I ran

- `go build ./...`, `go vet ./...`, `go vet -tags routercheck ./...`: pass.
- `gofmt -l` over tracked Go (as `scripts/check` does): empty. The `innerHTML` grep over `web/`: no match.
- `go test ./...`: entire suite green (root 9.4s, all internal packages).
- The four new tests pass; Node v26 is present so `TestViewportScrollBehaviourUnderNode` really ran (30 position assertions).
- **Independent regression bite-check**: I extracted the harness to `/tmp` and ran the shipped `app.js` vs `git show HEAD:web/app.js` — exactly **11 assertions fail** against the pre-fix script, matching the coder's claim. The tests are not vacuous.
- `-race` genuinely cannot run here (`-race requires cgo`), which is the case `scripts/check`'s own comment describes; everything else in that gate was reproduced.
- Ownership invariants hold in the real source: the only `transcriptEl.scrollTop =` is inside `scrollToLatest` (app.js:124); the drawer's own is separate; `render` is scroll-free except via the flag.

Real-browser reasoning checks out too: `replaceChildren` preserving `scrollTop` while parked, the clamping-on-shrink → scroll-event → flag path, the scroll listener's negative slack when the transcript is shorter than the box (stays following), RO callbacks firing only on box size (no loop from `scrollTop` writes), and the fallback path releasing `style.height` back to `100dvh` when the keyboard closes.

**Nothing outside the ticket's scope was touched.** No routes, endpoints, assets, or sw changes; README additions follow the repo's convention (previous feature merges added README paragraphs too).

### 3. Style

Consistent with the codebase: the long explanatory comment voice matches `app.js`/`app.css`; the source-pinning tests reuse the existing `wantIn`/`readSiteFile`/`jsFunctionBody`/`jsBlock` helpers; skip-without-Node follows the `push_smoke_test.go` precedent. No notes.

### Minor points for the next agent (none block the merge)

1. **The device walk remains owed to a human.** When someone runs it, the README's operator-pass paragraph is the place the four numbers go.
2. `web_test.go` geometry model **understates the fixed rows by ~13px**: it uses `.chat-title`/`.status` font-size as their height, ignoring the body's 1.5 line-height (13.6 vs 20.4, 17.6 vs 23.6 px). The ~450px transcript remainder at 640 absorbs this today, but the model is optimistic if rows ever grow.
3. `data-viewport-pinning` reads `"resizes-content"` at boot on every browser (at rest `innerHeight == vv.height` everywhere), so the attribute only answers the "meta or fallback" question *while the keyboard is open*. A third value like `"at-rest"` before the first keyboard resize would stop it from being read as a tested answer when it hasn't been.
4. `padding-bottom: calc(0.75rem + env(safe-area-inset-bottom))` in one declaration means a browser without `env()` support loses the base 0.75rem too; the belt-and-braces form is a plain `padding-bottom: 0.75rem;` line before it. Academic for the supported range, one line to make it moot.
5. The geometry test models the default-hidden `#push` row; when shown for notification users it takes height off the transcript's remainder (the pin still holds — flex absorbs), untested either way.
6. The stub `ResizeObserver` doesn't fire the initial callback a real browser fires on `observe()`; the extra real-world `scrollToLatest()` calls it would cause are harmless while following and guarded while parked — no coverage gap, just a fidelity note.

### Tree state

I changed nothing I was asked not to change and nothing else: no formatters, no fixes. The worktree at submission is byte-for-byte what I received — same five modified files, nothing staged or committed, no untracked files, `git diff` checksum `bf00ee3ce6af14d9e4417b0fe20d8e78`. All builds and test runs wrote only to `/tmp` and the module/test caches outside the repo.

---

# commit - d98200f21ad2

## Committed and rebased onto main — one commit, clean, green on both sides

### What was done

1. **Staged exactly the task's work.** `git status --porcelain` showed five modified files and nothing else — `README.md`, `web/app.css`, `web/app.js`, `web/index.html`, `web_test.go` — which is precisely the diff the coder and review describe. No untracked, ignored or scratch files were present, so nothing was excluded and nothing extra was added.
2. **Committed once** on `chat-viewport-scroll-50b5a717`: `0f5f3e2` "Pin the composer and own the transcript scroll" (5 files, +1076/−4), message covering the `min-height: 0` root-cause fix, the single scroll owner (`following` flag + `scrollToLatest()` + the ResizeObserver), and the keyboard meta/fallback.
3. **Checked the commit before moving it** — the gate is `./scripts/check` (build, vet, `vet -tags routercheck`, the `innerHTML` grep over `web/`, gofmt over tracked Go, then `go test -race ./...`):
   - build, both vets, innerHTML grep and gofmt: **pass**.
   - `go test -race ./...`: **cannot run here** — `-race requires cgo` and the container has no C compiler (no gcc/cc/clang). This is exactly the limitation `scripts/check`'s own comment describes (the merge gate runs plain `go test ./...` for this reason), so it is an environment fact, not a code failure.
   - Plain `go test ./...`: **exit 0, 13 packages ok, no FAILs**. Node v26 is present, so `TestViewportScrollBehaviourUnderNode` really executed rather than skipping.
4. **Rebased onto main.** main had moved from `42f9e61` to `b2f0661` (the `push-notifier-test-race-151d0a4e` merge, touching only `internal/push/push.go` and `internal/push/notifier_test.go`). `git rebase main` replayed the single commit with **no conflicts** — main's changes don't touch any of the five files this task owns. Nothing was dropped; both sides survive whole.
5. **Re-checked the rebased tree** with the same legs:
   - **Before rebase: pass. After rebase: pass.** (Diagnosis: done — the rebase broke nothing.)
   - build, vet, routercheck vet, innerHTML grep, gofmt: pass. Plain `go test ./...`: exit 0, 13 packages ok. `-race`: environment-blocked identically on both sides.

### Where the branch ended

- `git log --oneline -3`: `c82adde Pin the composer and own the transcript scroll` → `b2f0661 Merge branch 'push-notifier-test-race-151d0a4e'` → `6caa51b …`
- `git merge-base --is-ancestor main HEAD` succeeds; `git log main..HEAD` shows exactly the one commit; working tree clean; main has not moved since.
- No push, no force, no history rewritten that predates this run; no rebase left in progress.

### For the next agent

- The merge is unblocked from a git standpoint. The **only outstanding item from the ticket is unchanged and environment-bound**: the on-device walk (real `visualViewport.height` with the keyboard open, composer rect, which pinning mechanism the phone used) still needs a human with a phone — the README's operator-pass paragraph is where those four numbers go, per the review.
- The `-race` leg has still never executed for this commit in any container (none here has cgo); the merge gate in `config.yaml` runs plain `go test ./...`, which is green.
- The review's minor notes (geometry model undercounting line-height, `data-viewport-pinning` reading `resizes-content` at rest, belt-and-braces `padding-bottom`) were left as the reviewer left them — none block the merge and none were this run's remit.
