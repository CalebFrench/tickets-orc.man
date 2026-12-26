---
id: pwa-chat-shell-2a6fd54c
agent: commit
priority: 4
depends-on:
  - html-chat-page-77ff84b4
  - stream-assistant-replies-7e8bc4e8
decisions: 2
history:
  - {run: 0f7c17264fec, agent: coder, start: "2026-12-24T09:26:58.499249675Z", end: "2026-12-24T09:50:28.53899031Z",
    exit: 0}
  - {run: 58c65d140b33, agent: review, start: "2026-12-24T09:50:29.655506145Z", end: "2026-12-24T10:03:27.783087197Z",
    exit: 0}
  - {run: b6a3ed5d03dc, agent: coder, start: "2026-12-24T10:03:30.575157856Z", end: "2026-12-24T10:20:58.363834818Z",
    exit: 0}
  - {run: a087b54a875c, agent: review, start: "2026-12-24T10:20:59.82306453Z", end: "2026-12-25T03:21:19.854525943Z",
    exit: 0}
  - {run: 8921973f6e4c, agent: commit, start: "2026-12-25T03:21:49.893847493Z", end: "2026-12-25T03:30:59.910299723Z",
    exit: 0}
---
# PWA chat shell

## Description

What `html-chat-page-77ff84b4` left out, in one ticket: the page becomes an installed app. It is
vanilla HTML, CSS and JavaScript, no framework, no build step, no CDN, and it inherits the embedded
static serving, the `general` conversation, the composer and the `textContent` rule from that
ticket rather than restating them. What lands here is the manifest, the service worker, the
conversation list, and streaming replies replacing the wait-for-the-whole-answer round trip.

The choice buttons are `choice-offer-ui-d0948655`, which depends on the source protocol, so an
installed chat app does not wait for it.

## Acceptance criteria

- no `node_modules`, no bundler, no npm anywhere in the repo, and `devenv shell check` still passes
  with only the Go toolchain present.
- `GET /` returns the app, `GET /manifest.webmanifest` and `GET /sw.js` return theirs with correct
  `Content-Type`, and `sw.js` is served at a scope that covers `/`.
- the app opens or resumes a conversation titled `general` (created on first use, remembered in
  `localStorage`), and switches between conversations in the list, keeping the transcript straight
  after a switch.
- sending a message appends the assistant's tokens as the ndjson lines arrive, over the waiting
  state `html-chat-page-77ff84b4` ships with; a failed or incomplete request says so in the
  transcript instead of going quiet.
- `sw.js` registers and only passes `fetch` through in this version — no offline caching, which is
  out of scope — so that push has somewhere to hang later.
- the manifest is present and valid (name, `start_url: /`, `display: standalone`, icons), and
  installability itself wants a non-localhost origin, which is `deploy-on-vps-e7121242`. Nothing here
  waits on it: localhost is a secure context, so the manifest, the service worker and the install
  prompt are all checkable today at `http://localhost:8090`.
- Enter sends, Shift+Enter is a newline, an empty message does not send, and a long reply wraps
  without breaking the layout. `prefers-color-scheme: dark` is honoured.
- README gains how to run it and where to point a browser.

## Plan

`web/index.html`, `web/app.css`, `web/app.js` (plain ES modules, no dependencies),
`web/manifest.webmanifest`, `web/sw.js`. `internal/server` gains a static handler taking an
`fs.FS`. Read the stream with `fetch` + `response.body.getReader()` and a line-buffering splitter
that matches the ndjson helper on the server. Keep state in one object and re-render the transcript
from it — no incremental DOM surgery in a first pass.

_Agents append their results here as they work._

---

# coder - 0f7c17264fec

## pwa-chat-shell-2a6fd54c — the chat page is an installed app shell

### What changed

**`web/manifest.webmanifest` (new)** — valid JSON manifest: `name`/`short_name`/`description`, `start_url: "/"`, `scope: "/"`, `display: "standalone"`, theme/background colors, and an icon.
**`web/icon.svg` (new)** — the icon the manifest promises, served as `image/svg+xml`.
**`web/sw.js` (new)** — service worker: install/activate pass-through and an empty `fetch` listener. It never calls `respondWith` and never touches the Cache API — every fetch goes to the network untouched, **no offline caching**, as scoped.
**`web/index.html`** — `<link rel="manifest" href="/manifest.webmanifest">`, icon link, a masthead with a *New chat* button, a conversation-list nav, and the script loaded as `type="module"`.
**`web/app.js`** — rewritten as a dependency-free ES module, same two standing rules (store is the only truth; message text enters the DOM only through `renderEntry`'s `textContent`):
- Opens/resumes a `general` conversation via a `localStorage` id, creating it when absent or the store no longer has it.
- Lists conversations (`GET /v1/conversations`) as switchable chips (title + first line of the last word, capped). Each switch re-reads the whole transcript from the store; a monotonic token makes a read that lands after a later switch land on nothing, so the screen is always the conversation asked for last. The id is remembered, so a reload resumes here.
- Sends with `{"content": …, "stream": true}` and renders the ndjson as it arrives: "answering…" holds until the first `{"delta": …}`, the assistant line then grows per delta, and the terminal `entry`/`offer` line replaces it with the stored record. The line splitter handles chunk boundaries mid-line and mid-UTF-8 character (decoder stream mode), exactly matching `stream.go`'s framing.
- Failure is never silent: a pre-head refusal (400/404/413/500/502, or an unreachable server) puts `error — detail` in the transcript, withdraws the optimistic line and restores the composer text (nothing was stored); a stream that dies or stops short keeps the partial the server stored and says so; a malformed line, an unreadable terminal line or a body with no terminal line each name themselves.
- Registers `/sw.js` with `scope: "/"`; a failed registration (insecure context) is a console warning, not a broken page.
- Enter sends, Shift+Enter newline, empty sends nothing (unchanged, tested).

**`internal/server/static.go`** — `GET /manifest.webmanifest` is answered by hand with `application/manifest+json` (Go's mime table does not know the extension); the read goes through `fs.ReadFile` on the sub-filesystem so it cannot escape the site root. `/sw.js` rides the normal file path at the site root, where its served-from-directory scope **is** `/`. `/` and the rest are unchanged; unknown names still 404 (including `/manifest.webmanifest/extra`).

**`web/app.css`** — masthead, conversation chips (sideways-scrolling row, active chip marked by border as well as fill), dashed edge for the streaming line. Existing wrapping and `prefers-color-scheme: dark` kept.

**README** — "Chatting in a browser" rewritten: how to run (`devenv shell run` / `go run .`), where to point the browser (**http://localhost:8090/**), the shell files and their types, resume/switch behavior, streaming, the failure rules, and an explicit note that **the service worker caches nothing in this version** and installing wants the non-localhost secure origin of `deploy-on-vps-e7121242`.

### Tests (Go only — the gate stays passable with nothing but the Go toolchain)

- `internal/server/static_test.go` — `/manifest.webmanifest` → `application/manifest+json`, `/sw.js` → `text/javascript`, both bodies pinned to the right file; `/manifest.webmanifest/extra` 404s.
- `main_test.go` — the shipped-binary test now asks for `/manifest.webmanifest`, `/sw.js` and `/icon.svg` with their types.
- `web_test.go` (new) — reads the real embed: manifest parses with name/`start_url:"/"`/`display:"standalone"`/icons whose files exist; `sw.js` registers a fetch listener and contains no `respondWith`/cache call; page↔script wiring names (`/manifest.webmanifest`, `type="module"`, `register("/sw.js"`, `scope:"/"`, `stream: true`, `getReader`); and `web/` carries exactly the six plain files — no `node_modules`, no `package.json`.

### Verification

- `gofmt` clean; `go build ./...`, `go vet ./...`, `go vet -tags routercheck ./...`, the `innerHTML` grep, and `go test ./... -count=1` all pass (`-race` needs cgo, which this container lacks — every other `scripts/check` step was run individually).
- Ran the built binary against a fake OpenAI upstream: `/`, `/manifest.webmanifest` (application/manifest+json), `/sw.js` (text/javascript), `/icon.svg` (image/svg+xml) all correct; a streamed post produced `{"delta":…}` lines then the terminal `entry`, and the transcript held user+assistant.
- The JS streaming client, split-chunk handling, conversation switching under out-of-order reads, and every failure path were additionally exercised in a throwaway DOM/fetch harness outside the repo (no tooling was added to it).

Tree left uncommitted, as instructed.

---

# review - 58c65d140b33

## Verdict

**I would take this as it stands.** All eight acceptance criteria hold, verified by running things, and the two defects I found are narrow races/corners that should be fixed forward, not blockers. Details in the order someone should fix them at the end.

## What I ran (nothing that writes; `/work` is mounted read-only, so the tree is byte-for-byte what I was handed — `git status` re-checked at the end)

- `go build ./...`, `go vet ./...`, `go vet -tags routercheck ./...` — clean (build over multiple packages writes nothing into the tree; verified no `orc.man` binary appeared).
- `git ls-files '*.go' | xargs gofmt -l` — empty; the `innerHTML` grep over `web/` — no match (exit 1, the passing answer).
- `go test ./... -count=1` — all green, root package (incl. the new `web_test.go` and the built-binary test) and `internal/server` included. `go test -race` cannot run here: the container has no cgo, which is the documented local-environment situation (the merge gate in `config.yaml` runs plain `go test`, and the image builder is where `-race` runs). So `devenv shell check` was executed as its `scripts/check` steps, individually — devenv itself isn't installed in this container.
- **Live end-to-end run**: built the binary to `/tmp`, ran it on loopback against a node fake OpenAI upstream (serving `/models` and streaming SSE), and confirmed over HTTP: `GET /` → `text/html`; `/manifest.webmanifest` → `application/manifest+json`; `/sw.js` → `text/javascript; charset=utf-8`; `/icon.svg` → `image/svg+xml`; `/manifest.webmanifest/extra` → 404; a `{"content":…,"stream":true}` post produced `{"delta":…}` lines then the terminal `{"entry":…,"last_prompt_tokens":42}`, and the transcript then held user+assistant.
- **Client-side harnesses in node** (in `/tmp` only, no tooling added to the repo): loaded `web/app.js` in a stubbed DOM via `vm` and exercised — the ndjson splitter across a chunk boundary mid-line and mid-UTF-8 character (passes; decoder stream mode does its job); truncated-line and bad-line raising; success stream (user entry kept, stored terminal entry replaces the streamed one, tokens shown, composer cleared); empty send (no-op); pre-stream 404 (optimistic line withdrawn, composer restored, failure named); unreachable server (`the server could not be reached`); mid-stream cut (committed partial kept, failure named); missing terminal line (`the reply ended before it finished`); mid-stream `{"error":…,"detail":…}` line (partial kept once, failure names both, no double push, no spurious "ended before finished"); `{"offer":…}` terminal accepted; unknown line type named. All pass after I corrected one unrealistic harness scenario of mine (I had cut the stream before a line's trailing `\n`; the server never writes a delta without one).
- `node --check` on `app.js` and `sw.js`; manifest parses as JSON.
- Checked `Dockerfile` (`COPY . .` picks the new files up), `devenv.nix`, repo-wide find for `package.json`/`node_modules`/bundler config — none, and `web_test.go` pins `web/` to exactly the six plain files.

## Acceptance criteria, one at a time

1. **No node_modules/bundler/npm; `devenv shell check` passes with only Go** — yes. `web_test.go:TestEmbeddedSiteIsPlainFiles` pins the file list; all gate steps green as above.
2. **`/`, `/manifest.webmanifest`, `/sw.js` with correct `Content-Type`; `sw.js` scope covers `/`** — yes, verified live. The hand-answered manifest name is the right call (Go's mime table doesn't know `.webmanifest`) and is read through `fs.ReadFile` on the sub-FS, so it cannot name a file outside the site. The scope promise is the file's location at the site root; correctly, no header was invented for it, and the test comment says why.
3. **general open/resume via `localStorage`; switching; transcript straight after a switch** — yes. Resume, 404→create, switch-with-store-reload, and the out-of-order-read token were reviewed and exercised; server list order is `Updated` newest-first, matching the app's comment. One narrow hole: see defect A below.
4. **Streaming deltas replace the wait; failures never silent** — yes, live-confirmed server side, and every client failure path enumerated above behaves as the code comments and README claim, including the keep-vs-withdraw rule that mirrors `stream.go`'s commit point.
5. **`sw.js` registers, fetch pass-through only, no caching** — yes: `respondWith` never called, no Cache API (test greps the stripped file for `respondWith`/`caches`/`cache(`); registration failure is a console warning, page unaffected.
6. **Manifest valid** — yes: `name`, `start_url: "/"`, `scope: "/"`, `display: standalone`, icon with `sizes: "any"`/`type` whose file is in the embed; the localhost-vs-deploy note is in the README and is accurate.
7. **Enter sends / Shift+Enter newline / empty no-send / long-reply wrap / dark scheme** — yes; keydown rules unchanged from the base ticket and verified empty-send; `pre-wrap` + `overflow-wrap: anywhere` kept; dark variables all present and the new chip/masthead rules ride them; the active chip marks selection by border as well as fill (the `button` base rule supplies the border the `.active` rule recolors — cascade checked).
8. **README how-to-run and where to point the browser** — yes: run commands, `http://localhost:8090/`, the shell files and their types, resume/switch/streaming/failure rules, and an explicit "this version caches nothing".

## Did it touch what it shouldn't

No. The diff is `README.md`, `internal/server/static.go` (+its test), `main.go` and `internal/server/server.go` **comment-only** updates keeping the prose honest about the file count, `main_test.go`, and `web/*` plus new `web_test.go`. No API, protocol, store or routing changes beyond the one hand-served name. That is exactly the ticket's footprint.

## What's wrong, in fix order

- **A. `web/app.js`, `newConversation()` — the new-chat POST can overwrite a later switch.** `selectConversation` guards its render with `selectToken`, and `newConversation` invalidates older selects (`++selectToken` after the POST) — but it never checks a token when its *own* POST lands. Click *New chat*, then click a conversation chip while the POST is still in flight: if the GET wins the race, the screen shows the chosen conversation, and the late POST then re-points the screen and `localStorage` at the new chat — violating the file's own "the screen is always the conversation asked for last" rule. Right looks like: `const token = ++selectToken;` at entry and applying the result only `if (token === selectToken)` — symmetric with `selectConversation`.
- **B. `web/app.js`, `selectConversation()` catch — a failed open can go quiet.** It sets `state.failure` and then calls `loadConversations()`, which renders *only on success*; if the list call also fails it returns after a `console.warn` without rendering, and the "could not open the conversation" line never reaches the transcript — the one corner where a failed request does go silent. Right looks like: `render()` after setting the failure (or before the `loadConversations()` call).
- **Nits, not blockers:** Enter during IME composition sends (no `isComposing` guard) — pre-existing from `html-chat-page-77ff84b4`, not introduced here; a chip click during a live turn is a silent no-op rather than feedback (by design per the "refuse switching mid-stream" comment); `snippet`'s 59-unit slice can split a surrogate pair at the cap — cosmetic.

## Style

It reads like the rest of this codebase: why-comments over what-comments, ticket cross-references, prose headers per file, tests named as sentences that say what breaks if the assertion goes (`stripJSComments` even documents its own naivety and why sw.js cannot hit it). The JS and CSS voice match the files they grew out of. No style complaints.

---

# coder - b6a3ed5d03dc

## pwa-chat-shell-2a6fd54c — the shell was already built; this run closed the review's two defects

The ticket's implementation was in the tree from the earlier coder run (uncommitted), and the review that followed it found two defects worth fixing forward plus three nits. This run fixed A and B, added the repo's own automated tests for them, and kept everything else as it stood.

### What changed

**Defect A — `web/app.js`, `newConversation()`: a new chat could overwrite a later switch.**
The token is now claimed at entry (`const token = ++selectToken; // this open, and no older one, owns the screen`) and re-held twice: before applying the POST's result, and before the catch writes its failure line. Symmetric with `selectConversation`. A new chat that loses the race is still created and still reaches the list (`loadConversations()` in the loser branch) — it just does not take the transcript or `localStorage` out from under the conversation the person clicked last.

**Defect B — `web/app.js`, `selectConversation()` catch: a failed open could go quiet.**
The catch now calls `render()` after naming the failure, instead of leaving the drawing to `loadConversations()`, which renders only when the list call succeeds. A failed open and a failed list at once (the likely pair — the same dead server, the next request) now still says so in the transcript.

Comments updated to keep the prose honest: `selectToken`'s header now says a creation is an open like any other and that both kinds write the screen and the stored id, and each fix site says why it is there.

**`web_test.go`** — two tests, Go-only, so the gate stays passable with nothing but the Go toolchain:
- `TestConversationOpensYieldToTheLatestOne` — for both `selectConversation` and `newConversation`: the token is claimed before the request that can lose, it is held before `state.id` is written, and it is held at least twice (over the result *and* over the failure line, or a late failure is reported on a screen that has moved on).
- `TestFailedConversationOpenSaysSo` — each open's catch names the failure in `state.failure` *and* draws it itself; a catch that leaves the render to `loadConversations()` fails with the sentence describing the silence.
- Helpers `readSiteFile`, `jsFunctionBody`, `jsBlock`: brace-matching over the shipped source that skips comments (their text is dropped, so a test cannot find prose instead of code) and string literals. Writing this found a bug in my own scanner — it dropped closing quotes, so a second pass over a function body saw an unterminated literal running to end of text and reported a balanced catch as unbalanced; literals are now copied whole, closing quote included. An unfindable function is the test's error, never a free pass.

**README** — one clause in "Chatting in a browser" now states the rule the fix makes true: an open, whether a switch's read or *New chat*'s creation, that lands after a later one lands on nothing, and a new chat that lost that race is created and listed all the same; plus that opening a conversation that cannot be read says so even when the list refresh after it fails too. Nothing else in the README moved.

### Verification

- `gofmt` clean; `go build -o <tmp>/ ./...`, `go vet ./...`, `go vet -tags routercheck ./...`, and the `innerHTML` grep over `web/` (exit 1, the passing answer) all clean. `go test ./... -count=1`: 8/8 packages ok. `go test -race` still cannot run in this container (`-race requires cgo`), the documented situation — `scripts/check`'s other steps were each run by hand, and the merge gate in `config.yaml` runs plain `go test`.
- **The tests bite.** Both were run against a copy of `app.js` reverted to the pre-fix shape: A fails three ways (token claimed after the request, `state.id` written without holding it, guards counted 0 times where 2 are wanted) and B fails naming the silence. `app.js` was restored and `cmp`-verified byte-identical to the fixed file.
- **Behaviour checked in a throwaway node/`vm` DOM harness in `/tmp`** (nothing added to the repo — no npm, no node_modules, no test tooling): new chat clicked then a chip clicked with the chip's GET landing first → transcript and `localStorage` stay on the chip, the created chat appears in the refreshed list, no failure line invented; the same race with the POST landing last → the new chat wins and the late read lands on nothing; failed open with the list also failing → the error line reaches the transcript and the screen does not move. Regressions of the previous run's paths all still pass: empty send is a no-op, the typed line plus "answering…" appear at once, the reply grows per delta with a chunk boundary mid-string, the terminal `entry` replaces the streamed line, the status carries the token count, a pre-stream 404 withdraws the optimistic line and hands the words back, an unreachable server is named (with a same-realm `TypeError`, which is what `describe()` recognises), and a cut stream keeps the committed partial. Run against the pre-fix shape the harness fails exactly the two scenarios it is meant to catch.
- **Shipped binary checked live**: `GET /` → `text/html`, `/manifest.webmanifest` → `application/manifest+json`, `/sw.js` and `/app.js` → `text/javascript`, `/icon.svg` → `image/svg+xml`, `/manifest.webmanifest/extra` → 404, `/health` → ok, and the `/app.js` it serves carries the fix (four guard sites). A message post with no router upstream is a pre-stream 502 — the client path the harness covers.

### Left out on purpose

The review's nits, none of them acceptance criteria: no `isComposing` guard on Enter (pre-existing from `html-chat-page-77ff84b4`, not introduced here), a chip click during a live turn stays the deliberate silent no-op, and `snippet`'s 60-character cap can still split a surrogate pair. Fixing them here would have been scope creep past this ticket.

Tree left uncommitted; `git status` shows the same nine modified and four untracked paths the earlier run reported, with `web/app.js`, `web_test.go` and `README.md` carrying this run's work.

---

# review - a087b54a875c

## Verdict

**I would take this as it stands.** All eight acceptance criteria hold under my own runs; the two defects the previous review found (A: a late *New chat* POST overwriting a later switch; B: a failed open that could go quiet when the list refresh fails with it) are fixed, and I verified both fixes **behaviorally and by mutation** — reverting each fix in a scratch copy makes exactly the right test fail with the right sentence. No blockers; a handful of nits at the end, in fix order.

## What I ran (nothing that writes; tree re-checked at the end — see "Tree")

- The `scripts/check` steps by hand: `go build -o <tmp>/ ./...`, `go vet ./...`, `go vet -tags routercheck ./...`, `git ls-files '*.go' | xargs gofmt -l` (empty), the `innerHTML` grep over `web/` (exit 1, the passing answer). `go test ./... -count=1`: **8/8 packages ok**. `go test -race` cannot run here (no cgo in this container — the documented situation; `config.yaml`'s gate runs plain `go test`, and the image builder carries the race runtime). `devenv` itself is not installed here, so `devenv shell check` was executed as its steps.
- **Shipped binary, live**: built to /tmp, ran on loopback — `GET /` → `text/html`; `/manifest.webmanifest` → `application/manifest+json`; `/sw.js` and `/app.js` → `text/javascript; charset=utf-8`; `/icon.svg` → `image/svg+xml`; `/manifest.webmanifest/extra` → 404. Method handling checked (a worry of mine, resolved): `POST /manifest.webmanifest` → 405 because the mux registers `GET /`; the hand-answered name never sees a write method. HEAD works.
- **Node `vm` DOM harnesses in /tmp** (no tooling added to the repo — the gate stays Go-only). Loaded the *shipped* `web/app.js` against a stub DOM/fetch/localStorage and verified: boot resume of the stored id; Shift+Enter does not send; empty send is a no-op; the optimistic line plus "answering…" appear at once; `{"content":…, "stream":true}` is what goes out; **deltas assemble across a chunk boundary mid-line and mid-UTF-8** (é split across chunks); the terminal `entry` replaces the streamed line; status carries `last_prompt_tokens`; composer clears; a mid-stream `{"error":…,"detail":…}` line keeps the committed partial and names the failure once; a pre-stream 404 withdraws the optimistic line and hands the words back.
- **Both race directions of the fix**: New chat clicked then a chip clicked, chip GET landing first → screen and `localStorage` stay on the chip, the created chat still reaches the list, no error line invented; the reverse order → the new chat wins and the late read lands on nothing. Failed open with the list also failing → the line reaches the transcript and the screen does not move.
- **Mutation checks** (in a /tmp copy; `/work` untouched): reverting fix A to its pre-fix shape (`++selectToken` after the POST, no guards) fails `TestConversationOpensYieldToTheLatestOne` three ways *and* fails my behavioral harness (storage moves to the lost race); reverting fix B (catch renders nowhere) fails `TestFailedConversationOpenSaysSo` with the silence sentence *and* a clean-boot harness run goes demonstrably quiet on the mutated copy while the shipped file prints the error line. So the tests bite, and the fixes are real.
- `node --check` on `app.js` and `sw.js`; manifest parses; server-side contract cross-read: `stream.go`'s commit point (head and the user append together — the client's keep-vs-withdraw rule keyed on `res.ok` matches it exactly), terminal-line shapes, `upstreamErrorBody` carrying `detail`, `storePartial` setting `Incomplete: true` (the README's claim), list rows carrying `{id,title,updated,last}` newest-touched-first, `DefaultTitle = "general"` so `newConversation`'s empty POST title is right.
- `Dockerfile` `COPY . .` ships the new files; `.dockerignore` excludes none of them; repo-wide find for `package.json`/`node_modules`/bundler config — none, and `web_test.go:TestEmbeddedSiteIsPlainFiles` pins `web/` to exactly the six files.

## Acceptance criteria, one at a time

1. **No node_modules/bundler/npm; check passes with only Go** — yes; pinned by the file-list test, all gate steps green.
2. **`/`, `/manifest.webmanifest`, `/sw.js` types; sw scope covers `/`** — yes, live. Hand-serving the manifest type is the right call (Go's mime table doesn't know `.webmanifest`), read through `fs.ReadFile` on the sub-FS so it cannot name a file outside the site. The scope promise is the file's root location; correctly, no header was invented, and the test comment says why.
3. **general open/resume, switching, straight transcript** — yes; resume, create-on-404, switch re-read, and the token rule in both directions verified live in the harness, including that a loser creation is still made and still listed.
4. **Streaming replaces the wait; failures never silent** — yes, end to end, including the two fixed corners.
5. **`sw.js` registers, pass-through only** — yes: `respondWith` never called, no Cache API (test greps the comment-stripped file), registration failure a console warning; the `addEventListener("fetch", …)` handshake is there for the push ticket.
6. **Manifest valid** — yes: name/short_name, `start_url: "/"`, `scope: "/"`, `display: "standalone"`, icon whose file exists in the embed; the localhost/deploy caveat is accurate and in the README.
7. **Enter / Shift+Enter / empty / wrap / dark** — yes; harness-verified keys, `pre-wrap` + `overflow-wrap: anywhere` kept, dark variables present, active chip marked by border as well as fill.
8. **README how-to-run and browser target** — yes; run commands, `http://localhost:8090/`, the shell files and their types, resume/switch/streaming/failure rules, and the explicit "this version caches nothing".

## Did it touch what it shouldn't

No. The diff is `README.md`, `internal/server/static.go` (+ its test), `main.go` and `internal/server/server.go` **comment-only**, `main_test.go`, `web/*`, and the new `web_test.go` — 487 insertions / 96 deletions across exactly the ticket's footprint. No API, protocol, store or routing change beyond the one hand-served name.

## What's wrong, in fix order — all nits, none blockers

1. **`web_test.go`'s guard is a spelling, not a meaning.** `TestConversationOpensYieldToTheLatestOne` greps the exact string `token !== selectToken`; a future rewrite to `selectToken !== token` — same meaning — fails the test. That is the accepted price of Go-only client tests (the test's own comment says it reads shape, not behavior), but whoever next edits `app.js` should know the string is load-bearing, and the comment naming it could say so outright.
2. **The `jsBlock` scanner is a dialect of one file.** Brace-matching that skips comments and string literals but not regex literals; correct for today's `app.js` (which has none, as the comment says), silently wrong if someone adds a `/`-regex with braces or quotes to these two functions. Its failure mode is `t.Fatalf` — an error, never a free pass — which is the right design. Leave it; extend-or-replace deliberately.
3. **The manifest handler answers no `Range`/conditional requests** (FileServer would have answered 304). Irrelevant for a manifest today; worth knowing if asset caching ever lands with the offline ticket.
4. **SVG-only icon vs Chromium install prompt.** The manifest is valid per spec (`sizes: "any"`, file exists), but Chromium's installability check has historically wanted a raster PNG ≥192px. The ticket's criterion is "present and valid", which holds, and real installability is explicitly `deploy-on-vps-e7121242`'s — but if install is ever *demoed* on the VPS, adding a PNG icon there may be the unblock. Flag it to that ticket.
5. **Pre-existing nits the last review listed and this run deliberately left** (agree it was right to leave): Enter during IME composition sends (no `isComposing` guard, from `html-chat-page-77ff84b4`); `snippet`'s 59-unit slice can split a surrogate pair; a chip click during a live turn is the silent no-op the comment says it is.

## Style

Reads like the rest of this codebase — why-comments over what-comments, ticket cross-references, prose headers per file, tests named as sentences that say what breaks if the assertion dies (`readSiteFile` fails rather than hand back empty text a grep would read as absence; `jsBlock` documents its own naivety and makes an unfindable function the test's error). The README's new clause about lost-race opens matches the code's rule exactly. No style complaints.

## Tree

`/work` is byte-for-byte what I was handed: my builds went to mktemp dirs, `GOMODCACHE` is `/tmp`, and no check or harness wrote into the tree — `git status` at the end shows the same 9 modified + 4 untracked paths as at the start, and `git diff --stat` is unchanged at 487/96. Nothing left running.

---

# commit - 8921973f6e4c

## Committed and rebased onto main — one commit, green

**Branch state at the end:** `3d57a12` "Make the chat page an installed app shell: manifest, worker, list, streaming" sits directly on `a7f8a22` (= `main`). `git merge-base --is-ancestor main HEAD` is true, `git status` is clean, and `main` did not move while I worked (checked against `/repo.git`: both `a7f8a22`). `git log --oneline -3`: `3d57a12`, `a7f8a22 Merge branch 'conversation-compaction-e421c72c'`, `23d4642 Compact a full conversation…`.

### What was committed

All 13 paths were this task's work; nothing in the tree was build output or scratch (`/orc.man`, `/bin/`, `/data/` are gitignored and none appeared):

- modified: `README.md`, `main.go`, `main_test.go`, `internal/server/{server.go,static.go,static_test.go}`, `web/{app.css,app.js,index.html}`
- added: `web/manifest.webmanifest`, `web/sw.js`, `web/icon.svg`, `web_test.go`

Committed once, then rebased. Final diff against `main` is those 13 files and nothing else (945 insertions / 97 deletions).

### Checks: before and after, side by side

`devenv` is not installed here, so I ran `scripts/check`'s steps by hand (build into a scratch dir, both vets, gofmt over tracked Go, the `innerHTML` grep, tests), which is what the project's instructions describe for this container.

| step | before rebase (base `60b3b04`) | after rebase (on `a7f8a22`) |
|---|---|---|
| `go build -o $tmp ./...` | ok | ok |
| `go vet ./...`, `go vet -tags routercheck ./...` | ok | ok |
| `git ls-files '*.go' \| xargs gofmt -l` | empty | empty |
| `grep -rn innerHTML web/` | exit 1 (the passing answer) | exit 1 |
| `go test ./... -count=1` | **8/8 packages ok** | **first run: 2 failures** → fixed → **9/9 ok** (incl. main's new `internal/compact`; `internal/fakeupstream` has no test files) |
| `go test -race` | cannot run: no cdo/gcc, `CGO_ENABLED=0` | same — documented environment situation; `config.yaml`'s merge gate runs plain `go test` |

**Passed before, failed after — the rebase's fault, fixed in the commit being rebased.**
`TestReadMeStatesTheSizeOfWhatTheImageShips` (root, `dockerfile_test.go`): README claimed "the stripped static binary is 8,192,160 bytes"; the Dockerfile's build line on the rebased tree produces **8,286,368** — 94,208 off, and the test allows 1% (82,863). Measured the cause rather than guessing: `main` alone builds to 8,265,888 (73,728 off — inside the band, which is why `main` is green and the pre-rebase tree was green), and this commit's embedded `web/` files add 20,480 bytes on top, crossing it. So both sides contributed and only the merge showed it. Fix: amended the commit to state the measured number, `8,286,368`, with a paragraph in the message saying why the figure moves with the embedded site. The sibling claim ("final stage is about 8.0 MiB uncompressed") is still inside the test's band (binary = 7.90 MiB) and was left as-is.

**Failed once, pre-existing, left alone.**
`TestMetaIsReplacedAtomically` (`internal/store`) failed in the first post-rebase full run and passed in every other run — three further full-suite runs, repeated package runs, and in isolation on both the rebased tree and a main-only tree extracted to `/tmp`. This commit touches nothing in `internal/store` (that package is main's `conversation-compaction` work), and the assertion is `os.SameFile` after five append/rename cycles — inode reuse across the renames is the plausible flake. Pre-existing and unrelated; not touched, not blamed on main's merge.

### The rebase

`git rebase main` replayed the single commit with **no conflicts** and nothing was dropped. Since a clean auto-merge across 4,599 lines of incoming change is exactly where a semantic break hides, I read the overlaps rather than trusting the green build:

- **`internal/server/stream.go`** gained `messageReply.Conversation` (and `CompactedInto` on the waited path). The ndjson framing is unchanged — `{"delta":…}` lines plus exactly one terminal line that always carries `entry` or `offer` — so `web/app.js`'s splitter and its `delta`/`entry`/`offer`/`error` branching are unaffected and no line can fall through to the "a line the page cannot read" throw. The extra `conversation` key is inert for the client.
- **`README.md`** took both sides: main's compaction prose is intact (27 mentions), and this commit's README hunks touch no compaction line.
- **`main.go`, `internal/server/server.go`, `main_test.go`** merged cleanly and the shipped-binary test still asks for `/manifest.webmanifest`, `/sw.js`, `/icon.svg` with their types.

**Live smoke of the rebased binary** (fresh data dir, router deliberately down): `/` → `text/html`; `/manifest.webmanifest` → `application/manifest+json`; `/sw.js`, `/app.js` → `text/javascript; charset=utf-8`; `/app.css` → `text/css`; `/icon.svg` → `image/svg+xml`; `/manifest.webmanifest/extra` → 404; `/health` → 200; `POST /v1/conversations` → `title: "general"`; the list returns `{id,title,updated,last}` newest-first as the page expects; a `{"content":…,"stream":true}` post returned the ndjson `{"error":…,"detail":…}` line the client names in the transcript. Nothing left running; scratch builds went to `mktemp -d`.

### For the next agent

- The README byte count is load-bearing (a test measures it against the Dockerfile's own build line, within 1%) and moves with anything embedded into the binary.
- Compaction landed on main after this branch was cut, and the chat page knows nothing about it — deliberately left that way, since the repoint is not this ticket's. Two consequences worth watching: a streamed turn never reports a cut-over (main's own comment in `stream.go` says so, and main keeps appending to a compacted conversation's source "until the repoint ticket"), so the page keeps appending to the one id in `localStorage` correctly for now; and a conversation opened by a handoff now appears in the conversation list alongside its predecessor.
- Pre-existing on this branch and unchanged by main, so untouched: the streamed zero-delta failure (router down) answers 200 with an error line but commits nothing, so the client's `res.ok` keep-vs-withdraw rule leaves an optimistic user line on screen that a reload drops. The turn is never silent, which is what the criterion asks.
- Review nit 4 still stands for `deploy-on-vps-e7121242`: the manifest icon is SVG-only, and Chromium's install prompt has historically wanted a raster PNG ≥192px.
- `-race` has never run in this container (no cgo); anyone wanting the race bar needs the image builder.
