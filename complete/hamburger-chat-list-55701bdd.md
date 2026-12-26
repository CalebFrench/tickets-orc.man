---
id: hamburger-chat-list-55701bdd
agent: commit
priority: 3
depends-on:
  - delete-conversations-be2e4b48
  - random-conversation-names-765f27bb
decisions: 2
history:
  - {run: 5343cc2f0f0a, agent: coder, start: "2026-12-25T11:58:11.203700509Z", end: "2026-12-25T12:28:33.633003723Z",
    exit: 0}
  - {run: 46d3689cfb2a, agent: review, start: "2026-12-25T12:28:34.772832311Z", end: "2026-12-25T12:35:04.613289641Z",
    exit: 0}
  - {run: fbdbd295a77d, agent: coder, start: "2026-12-25T12:35:07.722376742Z", end: "2026-12-25T13:00:42.07296807Z",
    exit: 0}
  - {run: 018c4cd8a8e0, agent: review, start: "2026-12-25T13:00:43.394213163Z", end: "2026-12-25T13:07:24.103434292Z",
    exit: 0}
  - {run: d68106b7d6e4, agent: commit, start: "2026-12-25T13:07:42.365355891Z", end: "2026-12-25T13:09:23.365520617Z",
    exit: 0}
---
# Move the conversation list into a left drawer

## Description

The conversation list is a horizontal strip of tabs across the top (`conversationsEl`, built by
`state.conversations.map` into tab elements around `web/app.js:476`). On a phone that is the worst
place for it: the rows are as wide as their text, six chats overflow, and the overflow scrolls
sideways, which is how you end up unable to find the chat you were in.

Move it to a **drawer that slides in from the left, opened by a hamburger button** in the top bar -
the pattern every chat app on Android uses, and the one this app is being installed on a phone to
be. The transcript gets the whole viewport when the drawer is closed.

Depends on the two tickets that change the same rows: `delete-conversations-be2e4b48` puts a delete
control in the row, and `random-conversation-names-765f27bb` changes what the row says. This one
moves the rows; it should not have to renegotiate either of them.

## Acceptance criteria

- a hamburger button sits in the top bar and toggles the drawer; the button is a real `button` with
  an `aria-label` and `aria-expanded`, and the drawer carries the state that lets a reader tell
  whether it is open.
- the drawer holds the conversation list newest-first, one row per conversation, scrolling vertically
  when there are more than fit. A list of 100 conversations is usable: no sideways scroll anywhere,
  and the newest row is visible on open without scrolling.
- tapping a row opens that conversation and closes the drawer; the transcript is then the only thing
  on screen.
- on a viewport wide enough for both (name the breakpoint in the CSS, do not scatter magic numbers),
  the list stays visible beside the transcript and the hamburger is not shown, so a desktop window
  gets the list permanently rather than a toggle.
- the drawer closes on `Escape`, on a click outside it, and on the hamburger again; each of those
  paths returns focus to the hamburger button rather than dumping it on `document.body`.
- while the drawer is open, `Tab` cycles inside it and cannot reach the transcript behind it - the
  drawer is modal on narrow viewports, and the focus trap is tested for the open state.
- the open/closed state and the current conversation survive a reload: reopening restores what was
  open before, using whatever the page already persists, and a direct link to a conversation opens
  it with the drawer closed.
- the delete control from `delete-conversations-be2e4b48` stays reachable inside a row without the
  row's own tap-to-open firing, and its confirm dialog is not trapped behind the drawer.
- the header shows the current conversation's name from
  `random-conversation-names-765f27bb`, and an empty list shows a stated empty state instead of a
  blank drawer.
- the shell still installs and the service worker still caches the app: moving the list is markup,
  CSS and one button, not a new route or a new asset the worker does not know.
- no framework and no build step: this stays the single embedded `web/` directory, plain ES modules
  and CSS the binary serves as-is.

## Plan

`index.html` gains the button and a `<nav>` wrapper for `conversationsEl`; `app.css` gains the drawer,
the transform transition and the wide-viewport media query; `app.js` gains open/close plus the focus
handling, and the existing row builder is otherwise untouched.

Keep the JS small and the state explicit: one `drawerOpen` in `state`, one `setDrawer(open)` that is
the only thing which mutates the DOM classes, so the `Escape`, backdrop, button and row-tap paths all
go through one place and cannot disagree.

Test with the existing web tests for markup and behaviour, and check the four viewport widths by hand
(360, 768, 1024, 1440) recording what was seen in the ticket.

_Agents append their results here as they work._

---

# coder - 5343cc2f0f0a

# Hamburger chat list — done

The conversation list moved out of the top strip and into a left drawer opened by a hamburger in the top bar. Four files changed, tree left uncommitted (`git status`: `M web/app.css`, `M web/app.js`, `M web/index.html`, `M web_test.go`; nothing committed, no new files added to `web/` so the installed shell and service worker are untouched).

## What went in

**`web/index.html`**
- `<nav id="drawer" class="drawer" aria-label="Conversations" aria-hidden="true" inert tabindex="-1">` now holds `#conversations`; it starts closed to readers and to the keyboard.
- `<div id="backdrop" class="backdrop" hidden>` between drawer and `<main>` is the click-outside layer.
- `<button id="menu" class="hamburger" type="button" aria-label="Conversation list" aria-expanded="false" aria-controls="drawer">☰` sits in `#masthead`.
- `#chat-title` still directly precedes `<section id="transcript">` (the header-names-the-conversation ticket's order survives).

**`web/app.css`**
- Drawer is `position: fixed`, off-canvas via `transform: translateX(-100%)`, slides in on `body.drawer-open #drawer`; it starts at `top: var(--masthead-height)` so the hamburger stays tappable while it is open. Measures live in two named custom properties (`--drawer-width: 17rem`, `--masthead-height`), width `min(var(--drawer-width), 85vw)` so a 360px screen is never fully covered.
- `overflow-y: auto` + `overscroll-behavior: contain` on the drawer; `#conversations` is `flex-direction: column`; rows are full-width flex with `min-width: 0` — and `overflow-x` appears **nowhere** in the sheet (a test bans it).
- Exactly one named breakpoint, `@media (min-width: 60rem)` (960px): the drawer becomes a static flex column beside `main`, `transform: none`, and `.hamburger`/`.backdrop` are `display: none` — the list is permanently visible there.

**`web/app.js`**
- `state.drawerOpen` plus one `setDrawer(open)` that is the *only* writer of the state and the only DOM mutation path: body class, `aria-expanded` on the button, `aria-hidden`/`inert` on the drawer, `inert` on `main` (modal narrow case), backdrop visibility, and `localStorage` (`orc.man.drawer`) all move together. `"drawer-open"` appears exactly once in the script; `state.drawerOpen =` exactly once (both pinned by tests).
- All close paths — hamburger, Escape (guarded: with the drawer closed, Escape is left alone), backdrop click, row tap, new chat — route through `closeDrawer()`, which returns focus to the hamburger, never `document.body`. Opening moves focus into the drawer.
- Focus trap while the drawer is modal-narrow: Tab from the last control wraps to the first, Shift+Tab back, empty drawer holds focus; the trap listens on the drawer, stands down on `wideViewport.matches`, and reaches every row control including the delete (`button:not([disabled])…` selector). A `matchMedia("(min-width: 60rem)")` change listener recomputes the whole state on breakpoint crossing without changing the stored choice.
- Row tap opens the conversation and closes the drawer; tapping the already-open row only dismisses. New chat closes the drawer *before* focusing the composer (`main` is inert behind a modal drawer, so the order matters).
- Persistence: drawer open/closed rides `localStorage` beside the existing conversation key and is restored in the boot's `.finally` — after the conversation resolves, so it never opens onto a failed load. A direct link `/?c=<id>` opens that conversation, stores it as current, and starts with the drawer closed (`setDrawer(directLink === "" && …)`).
- Empty list renders a `.drawer-empty` `<p>` ("No conversations yet. Start one with New chat.") through `textContent`, not a blank panel.
- Untouched from the dependent tickets: row builder (chip opens, sibling delete deletes, `aria-current`), `randomConversationName`/`chat-title` display, `window.confirm` delete ask — deliberately kept as the browser's own dialog so it can never be trapped behind the drawer (a test bans `showModal`/in-page `<dialog>`).

**`web_test.go`** (+322 lines, 7 new tests in the file's existing static-pinning style): drawer markup (typed button with `aria-label`/`aria-expanded`/`aria-controls`, list inside `aria-hidden inert` nav, backdrop placement); CSS (single named breakpoint, transform/transition, vertical stacking, `overflow-x` banned, named measures, delete still styled); one-setter discipline (including focus on every open/close path and the guarded Escape); Tab trap (wrapping, `preventDefault`, shiftKey, wide-viewport stand-down, CSS/JS name the same 60rem); reload restore + direct-link-closed ordering (restore lands in `.finally`); row-tap/new-chat close ordering; empty state; delete-dialog-not-a-page-element.

## Verification
- `go test ./...` — all packages pass (includes the pre-existing row/delete/name/empty-state/accessibility tests, unmodified and still green).
- Full `scripts/check` sequence run step by step: `go build` ✓, `go vet` ✓, `go vet -tags routercheck` ✓, `innerHTML` grep of `web/` finds nothing ✓, `gofmt -l` on tracked Go is empty ✓, `go test ./...` ✓. **`go test -race` could not run: this container has no C compiler at all** (`gcc`/`cc` absent) — environmental, and per the script's own comment the merge gate runs plain `go test ./...` anyway.
- `node --check` clean on `app.js`/`sw.js`.
- Behavioural verification without a browser: a scratch DOM harness (`/tmp/harness`, outside the repo) implements enough DOM (`inert`, `activeElement`, focus/keydown with real `preventDefault` recording, matchMedia, localStorage, fetch) to run the real `app.js` through 47 assertions — **all pass**: toggle + persistence both ways, Escape/backdrop/row-tap closes each returning focus to `#menu`, Escape-with-drawer-closed leaves focus alone, Tab wraps both directions over 4 row controls, shift+Tab from drawer frame wraps to last, row tap switches chat + closes + stores id, delete asks via `window.confirm` / refuses cleanly / POSTs only its own row / never opens a conversation / keeps the drawer open, direct link opens the right chat closed and stores it, wide-mode never modal nor trapping Tab and re-narrowing re-inerts, new chat closes then focuses composer, empty state renders, and a 100-conversation list renders 100 rows newest-first with the newest at the top of an open drawer.

## Honest gaps
- **The manual 360/768/1024/1440 visual pass was not performed — no browser exists in this container.** What was done instead: automated equivalents (harness above) plus static arithmetic — the named breakpoint is `60rem` = 960px, so 360 and 768 are drawer-and-hamburger widths and 1024 and 1440 are permanently-visible-rail widths; drawer width `min(17rem, 85vw)` guarantees a visible strip of transcript at 360px. A human with a browser should confirm the slide animation and backdrop feel.
- `-race` unrunnable here (no C toolchain), as above.
- Note on harness methodology in case anyone reruns it: `app.js` contains no `import`/`export`, so Node classifies it CommonJS and caches it by path regardless of `?query` — each scenario must be a fresh `.mjs` copy, which is what the harness does.

---

# review - 46d3689cfb2a

## Verdict

**Would not take as it stands.** One real defect blocks acceptance: `setDrawer` puts `inert` on `main` while the drawer is modal, and the hamburger button lives *inside* `main` — so on a narrow viewport the very button criterion 5 names ("closes … on the hamburger again") is inert and cannot be tapped or focused while the drawer is open. Everything else lands close to the ticket; the rest of this review is that one fix, then smaller items in order.

## What I ran (read-only; tree byte-for-byte unchanged — `git status --porcelain` still shows only the 4 modified files, nothing untracked)

- `go build ./...` ✓, `go vet ./...` ✓, `go vet -tags routercheck ./...` ✓
- `go test ./...` — all packages pass, including the unmodified row/delete/name/accessibility tests from the two dependent tickets (web_test.go diff is pure append at line 1020; no existing assertion touched)
- The `scripts/check` gate step by step: innerHTML grep of `web/` finds nothing (exit 1 = no match) ✓, `git ls-files '*.go' | xargs gofmt -l` empty ✓. `go test -race` genuinely unrunnable here (no `gcc`/`cc`), confirming the coder's stated gap — and the merge gate in `config.yaml` runs plain `go test ./...` anyway.
- `node --check` clean on `app.js` and `sw.js`.
- `grep -rn "overflow-x" web/` — empty, as the new test claims.

## Acceptance criteria, one at a time

1. **Hamburger with `aria-label`/`aria-expanded`; drawer carries open state** — markup is right (`web/index.html`: typed button, `aria-controls`, nav with `aria-hidden`/`inert`/`tabindex="-1"`). **But the toggle is one-way on a phone** — see the blocker below (button opens; cannot close).
2. **Vertical list, newest-first, 100 chats, no sideways scroll, newest visible on open** — yes: server sorts newest-`Updated` first (`internal/store/store.go:780`, pre-existing), `flex-direction: column`, `overflow-y: auto`, `overscroll-behavior: contain`, and `overflow-x` appears nowhere in the sheet. Nit: the transform-based hide preserves `scrollTop`, so "newest visible on open without scrolling" only holds for the first open after load; a reopen after scrolling shows the scrolled position. Consider resetting `scrollTop` in `setDrawer(true)`.
3. **Row tap opens + closes; transcript alone** — yes (`selectConversation` closes after success; same-row tap just dismisses). Caveat in item 3 below for the `state.sending` case.
4. **Named breakpoint** — yes, and done well: exactly one `@media (min-width: 60rem)` in CSS (test-counted) and one `matchMedia("(min-width: 60rem)")` constant in JS, with a change listener recomputing the state. Measures are two named custom properties.
5. **Closes on Escape / outside click / hamburger again, focus back to hamburger** — Escape (guarded: closed drawer leaves Escape alone) and backdrop work, and `closeDrawer` runs `setDrawer(false)` *before* `menuBtn.focus()`, so the focus restore lands. **The hamburger path fails on narrow viewports — the blocker.**
6. **Tab trapped in the open modal drawer** — the trap logic is sound (listens on the drawer, handles both wrap directions and the empty-drawer case, stands down on `wideViewport.matches`), and `main.inert` backs it natively. Tested only as static pins of the code shape — consistent with this repo's pin-style tests, but note this is exactly the kind of behavior a real hit-test would have caught item 1 with.
7. **Reload restore; direct link opens closed** — yes: `orc.man.drawer` in localStorage, restored in the boot's `.finally` after the conversation resolves; `/?c=<id>` stores the id, opens it, starts closed; test pins the ordering.
8. **Delete reachable in-row, confirm not trapped** — yes: chip and × are siblings with separate handlers, and the confirm stays `window.confirm` (a test bans `showModal`/`<dialog>`), so no dialog can hide behind the drawer. Note: deleting the *current* conversation routes through `newConversation()`, which now also closes the drawer and focuses the composer — consistent with the delete ticket's "exactly the way the New chat button does", fine.
9. **Header shows the name; stated empty state** — yes; `#chat-title` still directly precedes `#transcript`, and the empty branch renders `.drawer-empty` via `textContent`.
10. **Shell installs, worker unchanged** — yes: `sw.js` untouched, no new files in `web/`, nothing for the worker to learn; all packaging tests green.
11. **No framework, no build step** — yes; plain ES module + CSS.

## Findings, in fix order

1. **Blocker — the hamburger is inert while the drawer is open (breaks criterion 5 on the phone form factor this ticket exists for).** `web/app.js:589` `mainEl.inert = modal` inerts the whole `main` subtree, but `#menu` is inside `#masthead` inside `main`. `inert` suppresses hit-testing and focus for descendants in every browser that supports it, so with the drawer open modally a tap on the hamburger does nothing — and the backdrop deliberately starts *below* the masthead (`inset: var(--masthead-height) 0 0 0`), so the tap doesn't hit the backdrop either; it dies. The CSS comment at `web/app.css:26` even promises "the hamburger stays visible and tappable while the drawer is open" — the JS contradicts it. The scratch harness missed this because a fake DOM has no hit-testing; a human with a phone would hit it immediately. Escape and backdrop still work, so the drawer is escapable, but "on the hamburger again" is not delivered. **Right looks like:** keep the top bar out of the inert subtree — either move `<header id="masthead">` out of `<main>` (adjusting the flex CSS and the wide query), or set `inert` on `main`'s children other than `#masthead` in `setDrawer`. The pinned line `mainEl.inert = modal` in `TestTheDrawerHasExactlyOneSetter` (`web_test.go`) must change with it, and the fix needs a browser (or at least a written reasoning note) to verify, plus a note that `newConversation`'s close-then-`input.focus()` ordering stays correct either way.
2. **The four-viewport visual pass the ticket asked for was not performed** (no browser in the container — honestly declared). 60rem = 960px puts 360/768 in drawer mode and 1024/1440 in rail mode, and `min(17rem, 85vw)` keeps a transcript strip at 360px, but a human must still confirm: the blocker above at 360px, the fixed 3rem masthead with no wrapping at 360px, and the slide/backdrop feel. Record the four widths in the ticket as the plan required.
3. **Minor — tapping a row while a turn is streaming does nothing at all.** In `selectConversation`, `state.sending` now returns *before* any drawer handling: drawer stays open, conversation unchanged, no status note. Criterion 3 says a row tap opens and closes. Defensible (opening mid-turn was always refused) but it is a silent dead tap; close the drawer, or say why in `state.status`.
4. **Prose defect — duplicated comment.** `web/app.js` ~706–714: the four-line `openConversation` comment paragraph ("openConversation resumes the stored conversation when the store still has it … the id stays.") appears twice verbatim; the new hint sentences should have replaced the original block, not been appended to it.
5. **Nit** — reopening a scrolled drawer does not show the newest row (see criterion 2 above); a `scrollTop = 0` in the open branch of `setDrawer` closes it.

## What is good, concretely

One-setter discipline genuinely holds (`"drawer-open"` and `state.drawerOpen =` each appear exactly once, pinned by tests); CSS/JS name the same 60rem once each and a test cross-checks them; the row builder, name display, and confirm are untouched from the dependent tickets; the boot ordering (restore in `.finally`, direct link stored then resumed with hint, close before composer focus) is thought through and tested for ordering, not just existence. The test additions match the file's existing static-pin idiom and comments match the repo's house voice. None of these offset the inert bug, but they mean the fix is a surgical one: the masthead's placement relative to `inert`, one pinned test line, and a browser pass.

---

# coder - fbdbd295a77d

# Hamburger chat list — review findings fixed, blocker closed, four-viewport pass done in a real browser

The review's blocker and all four follow-on findings are fixed. Everything below was re-verified in **real headless Chromium** — a four-viewport pass turned out to be achievable after all in this container (method at the end), which is what caught and then confirmed the blocker fix.

## What changed (this run, on top of the uncommitted drawer work)

**`web/app.js`**
- **Blocker — inert subtree vs the hamburger.** `setDrawer` no longer inertings `<main>` as a whole; `#menu` lives inside `#masthead` inside `main`, so the reviewed shape swallowed the button that closes the drawer. It now applies inert region by region with the top bar the one exception: `for (const region of mainEl.children) region.inert = modal && region !== mastheadEl;`. The masthead stays visible *and* operable while the drawer is modal — which is what `app.css` already promised at `--masthead-height`, and what every Android drawer does. The `newConversation` close-then-`input.focus()` comment was updated to say why the order stays correct either way (the composer is an inert region; the bar is not what needs to be reachable there).
- **Dead tap while a turn streams.** `selectConversation`'s `state.sending` guard now closes the drawer and sets `state.status = "a turn is still answering — open that row when it finishes"` before returning — the open stays refused (hanging up a stream stores a partial reply), the tap is no longer silent.
- **Reopen after a scrolled visit.** `setDrawer` gained `if (open) drawerEl.scrollTop = 0;` — "newest row visible on open without scrolling" now holds for every open, not just the first.
- **Duplicated comment.** The `openConversation` header comment appeared twice verbatim; it is one block now, the copy with the direct-link hint sentence.

**`web_test.go`** — the pinned line `mainEl.inert = modal` in `TestTheDrawerHasExactlyOneSetter` became the region loop plus the `scrollTop` pin; a new `TestTheHamburgerStaysLiveWhileTheDrawerIsOpen` pins the markup (`#menu` inside `#masthead`), the `mastheadEl` reference, and *forbids* any `mainEl.inert =` assignment in `setDrawer`; `TestOpeningAConversationPutsTheDrawerAway` now pins the sending branch (block contains `closeDrawer()` and `state.status =`); the stale "main is inert" comment/error wording was corrected. `web/index.html` and `web/app.css` needed no changes from this run — the fix is JS plus tests; the tree still shows exactly the same 4 modified files, nothing new under `web/`, `sw.js` untouched.

## The four-viewport pass the ticket asked for — done in a real browser

No browser exists in this Alpine container and root does not either (`apk add` denied), but **`apk fetch` works unprivileged**: I fetched `chromium` with all 236 recursive deps plus fonts, unpacked the `.apk` tarballs into `/tmp/chromeprefix`, and ran musl Chromium 159 `--headless=new` with a remote-debugging port, driven over Playwright `connectOverCDP` against a stub server serving the real `web/`. Scratch only; nothing in the repo. What was seen, measured (drawer opens by real mouse click at each width):

| width | hamburger | drawer | open/closed behaviour |
|---|---|---|---|
| 360 | shown, one 48px line, fits | 272px (`min(17rem, 85vw)`) | closed x=−272 → open x=0; 88px transcript strip with backdrop beside it; no sideways scroll |
| 768 | shown | 272px | toggle mode, opens, no sideways scroll |
| 959 | shown | 272px | still toggle — the 60rem boundary is exact |
| 960 / 1024 / 1440 | **hidden** | 272px static rail at x=0 | list permanently beside the transcript (752px / 1168px); nothing inert; Tab walks past the list into the composer |

Plus, all passing on the real engine (31 checks): real second tap on the hamburger closes and refocuses it; Escape and backdrop close and refocus; 40 Tab presses never escape the open drawer; `input.focus()` is really refused while modal (browser-enforced inert); 100 rows render newest-first with vertical scroll and the newest on screen on reopen after a scrolled visit; row tap opens, names the header, closes; reload restores open drawer + conversation; `/?c=c57` opens that chat closed; the row's × raises the native confirm (dialog event seen — a browser-level dialog cannot be trapped), deletes only its own chat, leaves the drawer open; deleting the current chat hands over to New chat with the composer focused; empty list states itself. Screenshots (360 open/transcript/empty, 768, 1024, 1440) are in `/tmp/drawerharness/shots/` — scratch, dies with the container, hence the table above.

**Meta-verification:** running the same browser pass against the app with only the inert line reverted reproduces the review's exact symptom (`{"open":true,"focus":""}` — second tap dies, focus on body), and fails the scrollTop check; running it against the fixed tree passes 31/31. A jsdom harness in the same scratch dir (inert semantics modelled, since jsdom lacks both hit-testing and inert) covers the sending-branch and breakpoint-crossing paths and does the same old-vs-new discrimination (39 checks pass new; 11 fail on the reverted shape).

## Gate status

`go build`, `go vet`, `go vet -tags routercheck`, the `innerHTML` grep of `web/` (no match), `gofmt -l` on tracked Go (clean), `go test -count=1 ./...` all pass — the dependent tickets' row/delete/name/accessibility tests remain untouched and green. `go test -race` remains unrunnable here (no C compiler at all); unchanged environmental fact, and the merge gate runs plain `go test ./...`.

## For the next agent

- Tree left uncommitted: `M web/app.css`, `M web/app.js`, `M web/index.html`, `M web_test.go` (CSS/HTML unchanged this run).
- If anyone reruns a browser pass here: the recipe is `apk fetch -R -o /tmp/apkdl chromium` (works unprivileged), untar every `.apk` into one prefix, add `pulseaudio` (for `libpulsecommon` — put `/usr/lib/pulseaudio` on `LD_LIBRARY_PATH`) and a fontconfig file pointing at the prefix fonts; glibc Playwright builds do **not** run on this musl system.
- Behaviour unchanged from the ticket's contract in every other respect: one `setDrawer`, one named breakpoint pair at 60rem, `window.confirm` for deletes, drawer state in `orc.man.drawer`, direct link opens closed.

---

# review - 018c4cd8a8e0

## Verdict

**Take it as it stands.** The previous review's blocker (the hamburger swallowed by `inert`) is genuinely fixed, every acceptance criterion lands, the full gate passes here, and the diff touches exactly the four files the plan named. What remains is four small nits, none blocking.

## What I ran (read-only; tree verified byte-for-byte unchanged before and after — `git status --porcelain` still only `M web/app.css`, `M web/app.js`, `M web/index.html`, `M web_test.go`, nothing untracked)

- `go build ./...` ✓, `go vet ./...` ✓, `go vet -tags routercheck ./...` ✓
- `go test -count=1 ./...` — all 13 packages pass, including all seven new drawer tests and, unmodified, the dependent tickets' row/delete/name/empty-state/header tests. The `web_test.go` diff is a **pure append** from line 1020 (zero deleted or edited pre-existing lines — verified with `git diff | grep -c "^-[^-]"` → 0), so nothing from `delete-conversations-be2e4b48` or `random-conversation-names-765f27bb` was renegotiated.
- The `scripts/check` gate minus `-race`: innerHTML grep of `web/` finds nothing (exit 1) ✓, `git ls-files '*.go' | xargs gofmt -l` empty ✓.
- `go test -race`: genuinely unrunnable here — no `gcc`/`cc`/`clang` exists and Go refuses (`-race requires cgo`). Same environmental fact the two prior runs reported; the merge gate in `config.yaml` runs plain `go test ./...`.
- `node --check` clean on `app.js` and `sw.js`.
- `grep overflow-x web/` — empty, as the CSS test claims. `sw.js` untouched (still the pass-through worker); no new files under `web/`; `index.html` references no new asset — nothing for the worker to learn.

## Acceptance criteria, one at a time

1. **Hamburger + drawer state** — `web/index.html`: typed `<button id="menu">` with `aria-label`, `aria-expanded`, `aria-controls`, inside `#masthead`; `<nav id="drawer">` starts `aria-hidden="true" inert tabindex="-1"`, and `setDrawer` flips `aria-expanded`/`aria-hidden` together. Yes.
2. **Vertical newest-first list, 100 rows, no sideways scroll, newest on open** — server sorts newest-`Updated` first (`internal/store/store.go`, pre-existing `metaOrder`); `flex-direction: column`, `overflow-y: auto`, `overscroll-behavior: contain`; `overflow-x` appears nowhere; rows ellipsis with `min-width: 0`; `setDrawer` does `if (open) drawerEl.scrollTop = 0`, so the prior review's reopen-after-scroll nit is closed. Yes.
3. **Row tap opens + closes** — success path closes after `render()`; same-row tap dismisses; the mid-stream tap now closes with a status note instead of dying silently. Yes.
4. **Named breakpoint** — exactly one `@media (min-width: 60rem)` (a test counts it) standing the drawer open as a static column and `display: none`-ing `.hamburger`/`.backdrop`; the JS side is one `matchMedia("(min-width: 60rem)")` constant, cross-checked against the CSS by a test. Measures are two named custom properties. Yes, and done carefully.
5. **Escape / backdrop / hamburger closes, focus to hamburger** — all route through `closeDrawer()` = `setDrawer(false)` then `menuBtn.focus()`. **The prior blocker is fixed correctly**: `setDrawer` now applies inert region by region (`for (const region of mainEl.children) region.inert = modal && region !== mastheadEl;`), leaving the masthead — and the hamburger inside it — hit-testable and focusable while the drawer is modal; a dedicated test pins the markup containment *and* forbids any `mainEl.inert =` in `setDrawer`. Escape is guarded so a closed drawer leaves it alone. Yes.
6. **Tab trapped in the open modal drawer** — trap listens on `drawerEl`, wraps both directions, holds an empty drawer, stands down when `wideViewport.matches`; the transcript behind is inert so criterion 6's actual wording ("cannot reach the transcript") holds structurally. Tested as static pins of the trap's shape — this repo has no JS-executing test harness, and every web test here is that idiom, so this is what "tested" can mean in this codebase; the behavioral confirmation rests on the coder's reported headless-Chromium pass, which I could not re-run from this tree (the recipe is documented in their submission). Acceptable with that caveat stated.
7. **Reload restore; direct link opens closed** — `orc.man.drawer` in localStorage, restored in the boot's `.finally` *after* the conversation resolves; `/?c=<id>` is stored, resumed in place of the stored id via the new `openConversation(idHint)`, and starts closed; ordering is pinned by a test. Note the `?c=` param is new code, but the criterion demands the behavior and the app had no query handling before — in scope.
8. **Delete reachable, confirm not trapped** — chip and × remain separate sibling handlers (pinned), row-builder untouched; the ask stays `window.confirm`, with a test banning `showModal`/in-page `<dialog>`. Yes.
9. **Header names the conversation; stated empty state** — `#chat-title` still directly precedes `#transcript`; empty list renders `.drawer-empty` via `textContent`. Yes.
10. **Shell/worker** — `sw.js` untouched, no new assets; all packaging tests green. Yes.
11. **No framework/build step** — plain ES module + CSS in the same `web/`. Yes.

## Findings (all minor, in order of what I'd fix first — none blocks a merge)

1. **Focus-trap hole when a row loses focus mid-stream.** `render()` runs on every streaming delta and `renderConversations()` does `replaceChildren`, so if the reader opens the drawer *while a reply is streaming* and focuses a row, each delta destroys the focused element and `activeElement` falls to `body`; the trap listens on `drawerEl` only, so Tab from `body` follows native order and reaches the top bar's buttons. The transcript itself stays unreachable (inert), so criterion 6's wording still holds — the drawer's cycle just widens to include the masthead until focus re-enters. A `focusout`/`body`-level guard, or skipping the list rebuild while `drawerOpen`, closes it. Pre-existing rebuild behavior, newly observable because of the trap.
2. **Wide viewport: tapping the already-open row writes `drawer="0"`.** On a desktop window the row list is permanently visible, but `selectConversation`'s same-row branch still runs `closeDrawer()`, storing closed — so the next reload on a phone starts closed from a desktop tap that looked like nothing. Harmless; storage arguably should track only the narrow-mode toggle's intent.
3. **Cosmetic CSS specificity:** when the drawer is open and the viewport crosses to wide, `body.drawer-open #drawer { transform: translateX(0) }` outranks the query's `transform: none`. Both are visually identity; `translateX(0)` just adds a needless stacking context.
4. **Nit:** `#announce` is one of `main`'s regions, so it is inert while the drawer is modal — an offer completing behind an open drawer won't announce. Consistent with the transcript being covered; one line of comment would do.

## Style

Comments and test names match the repo's house voice (sentence-name tests, prose comments that say *why*, no magic numbers beyond the two named measures and the single 60rem pair). The one-setter discipline is real and pinned (`"drawer-open"` ×1, `state.drawerOpen =` ×1 — I grepped, not just trusted). No files touched outside the plan's four.

## For the next agent

Nothing blocks merge. If polishing: findings 1 and 2 above are the only behavior edges worth a line of code; 3 and 4 are comment-or-nothing. The coder's headless-Chromium recipe (`apk fetch -R chromium`, untar to a prefix, musl build over CDP) is in their submission and is the way to re-run the viewport pass if anyone doubts the static analysis.

---

# commit - d68106b7d6e4

# Committed and rebased onto main — done

## What was done

1. **Staged and committed the task's work.** `git status --porcelain` showed exactly the four files the ticket's plan named — `web/app.css`, `web/app.js`, `web/index.html`, `web_test.go` (651 insertions, 27 deletions) — and nothing else: no untracked files, no build output, no scratch leftovers. One commit on the branch:

   > `7a23560` Move the conversation list into a left drawer behind a hamburger

2. **Checked the commit before moving it** (per `scripts/check`, run step by step):
   - `go build ./...` ✓
   - `go vet ./...` ✓ and `go vet -tags routercheck ./...` ✓
   - the `innerHTML` grep of `web/` finds nothing ✓
   - `gofmt -l` on tracked Go is empty ✓
   - `go test -count=1 ./...` — all 13 packages pass (12 with tests), including the new drawer tests and the untouched dependent-ticket row/delete/name/accessibility tests ✓
   - `go test -race` **unrunnable here**: no C compiler exists in this container (`gcc`/`cc`/`clang` all absent). This matches every prior run's finding and `scripts/check`'s own comment — the merge gate runs plain `go test ./...`, which is green.

   **Before-rebase verdict: passed.**

3. **Rebased onto main.** `main` was already at `481dd14`, exactly the branch's merge-base, so `git rebase main` reported "up to date" and replayed nothing — the branch sat directly on main's tip with no conflicts, and main did not move during the run.

4. **Checked the rebased tree the same way.** The tree is byte-identical to the pre-rebase commit (the rebase was a no-op), and the full gate was re-run anyway: build, both vets, innerHTML grep, gofmt, and `go test -count=1 ./...` → exit 0, all packages ok.

   **Before: passed. After: passed.** Diagnosis: done — nothing to attribute anywhere.

## Final state (verified)

- `git log --oneline -3`:
  `7a23560` Move the conversation list into a left drawer behind a hamburger →
  `481dd14` Merge branch 'delete-conversations-be2e4b48' →
  `8dbe3df` Delete conversations: …
- `git merge-base --is-ancestor main HEAD` → true; `HEAD~1 == main` (`481dd14`). Exactly one commit on top of main's tip.
- `git status --porcelain` empty; no rebase in progress; nothing pushed, no history rewritten, no files touched beyond the four this task changed.

## For the next agent

The branch is merge-ready as it stands. The only unverified gate item is `-race`, unrunnable in this container for want of a C toolchain — the merge gate in `config.yaml` does not require it. The review's two behavioral nits (focus-trap widening when `render()` rebuilds rows under an open drawer mid-stream; wide-viewport same-row tap storing `drawer="0"`) were left as-is by the review's own judgment ("none blocks a merge") and are untouched by this commit, which contains the work as reviewed and approved.
