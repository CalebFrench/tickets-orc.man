---
id: live-conversation-list-7ccc8243
agent: commit
priority: 3
decisions: 1
history:
  - {run: 854978782674, agent: coder, start: "2026-12-25T19:28:28.259142167Z", end: "2026-12-25T19:46:41.310206418Z",
    exit: 0}
  - {run: dd410c909bcf, agent: coder, start: "2026-12-25T19:55:32.159922062Z", end: "2026-12-25T20:37:01.926005256Z",
    exit: 0}
  - {run: f7ee9028d073, agent: review, start: "2026-12-25T20:37:03.09130028Z", end: "2026-12-25T21:08:21.945316039Z",
    exit: 0}
  - {run: 40948900e3ac, agent: commit, start: "2026-12-25T21:42:54.847004107Z", end: "2026-12-25T21:56:22.459605563Z",
    exit: 0}
---
# Notice what you did not ask about

## Description

The page only knows what one of its own requests told it. `web/app.js` contains no `setInterval`,
no poll and no event stream, so anything that happens without the page asking is invisible until a
manual reload:

- a source posts an event and a new conversation appears on the server - the list does not show it,
  and the person has to refresh to find the thread they were just told about;
- an offer is answered in another tab or on the phone - the first tab keeps offering the same
  buttons, and the second answer is refused, which reads as a bug rather than as a stale view;
- a delivery goes to `held` - nothing on screen ever says so.

Fix it with a **poll, on screen only**: while the document is visible, refresh the conversation list
on an interval, refresh the open conversation's meta so its `live_offer` and `deliveries` are true,
and raise a local notification when the poll finds a conversation or an offer that was not there
before. A notification from the service worker while the app is open needs no push service, no
VAPID keys and no subscription, which is what makes this ticket independent of
`web-push-offers-b93b4fed`: that one is about reaching a device that is not looking, this one is
about not making a person who *is* looking hit reload.

Not a live stream. A chat you open twice a day does not warrant a held-open connection through the
proxy, and `web-push-offers` plus this covers both states between them. If polling turns out to be
sluggish then the stream is worth its ticket, not before.

## Acceptance criteria

- a conversation created while the page is open - by a source event, by another tab, anything -
  **appears in the drawer without a reload**, in the list's existing newest-first order.
- the open conversation's `meta` is re-read on the same beat: an offer answered elsewhere stops
  rendering as answerable here, and a delivery that has moved to `held` shows the state it now has.
- the interval runs **only while the document is visible** (`visibilitychange` drives start and
  stop). A backgrounded tab on a phone sends nothing at all; returning to the tab refreshes
  immediately rather than waiting a beat.
- the interval stops when the tab is hidden and starts when it is shown, exactly once each: no
  accumulating timers after ten hide/show cycles, and no double-refresh from a re-registering
  listener.
- two requests per beat and no more - the list, and the open conversation's meta. A test counts them
  rather than eyeballing the network panel.
- the beat stretches rather than stacking: a request still in flight when the next is due is
  abandoned or awaited, never overlapped, and the interval keeps going after a failure. One refused
  request - a dropped VPN, a proxy hiccup - does not stop the polling and does not clear the screen.
- a notification fires when the poll finds something new to look at - a conversation that was not in
  the previous set, or an offer that was not live before - and it fires **once** per event: the same
  conversation appearing again is silent, and so is the conversation currently on screen.
- permission is asked for the first time it is needed and never on load; denied means the polling
  still happens and nothing but the notification is attempted, with no repeated prompt and no
  unhandled rejection.
- notifications are produced through the service worker registration, not `new Notification()` on
  the page, so the same call works installed and in a tab.
- tapping the notification opens that conversation - `focusclick`/`data` carrying the id through to
  the existing select-the-row path, and the drawer opens to show it.
- an empty state and a first-run page poll harmlessly: with no conversations the beat is one cheap
  request and no notification, and nothing logs.
- nothing new is served: no route, no asset, no dependency on the service worker caching anything it
  does not already cache, so the install path is untouched.

## Plan

One `setInterval` owned by a `startBeat`/`stopBeat` pair in `app.js`, driven by
`document.visibilityState`, calling the two `api()` calls that already exist and diffing their
results against the previous `state.conversations` and the last-seen `live_offer`. Diffing against
the previous set is what makes "new" a fact about the response rather than about a timer.

Notifications go through `registration.showNotification`, which the worker already exists to host;
the worker gains a `notificationclick` handler that resolves the conversation id and focuses or
opens the client. Keep the interval a named constant at the top of the file with its reason, so the
next person can see why it is what it is - and keep the tick cheap enough that running it on a phone
on cellular is not rude.

Tests: the visible/hidden start-stop and its "exactly once" property, the two-requests-per-beat
count, the no-overlap-under-a-slow-response case, and the notification-once rule, in `web_test.go`
alongside the existing drawer tests.

Out of scope: the `/v1/events` live stream, push and VAPID (that is
`web-push-offers-b93b4fed`), badge counts, and sound.

_Agents append their results here as they work._

---

# orc.ai - 854978782674

Stopped without calling SubmitResults, after 2 nudge(s), so nothing it did reached the user. The run is recorded as a failure.

Its log: /home/cfrench/src/orc.man/logs/live-conversation-list-7ccc8243/coder-854978782674.log

---

# coder - dd410c909bcf

## What I implemented

**`web/app.js`** — one `setInterval` poll, owned end to end:

- `const beatMillis = 30000;` — the named interval constant at the top of the file, beside the other storage keys, with its reason (half a minute to learn of an answer given elsewhere; two small GETs per half minute stay polite on cellular).
- `startBeat`/`stopBeat` are the only writers of `beatTimer` (the test pins three writes total: declaration, assignment, release). Both are guarded (`if (beatTimer !== null) return;` / `if (beatTimer === null) return;`), so ten hide/show cycles leave exactly one live timer, never ten.
- One `visibilitychange` listener (registered exactly once): hidden → `stopBeat()` and return — a backgrounded tab sends nothing; shown → `startBeat()` **and `beat()` on the spot**, so returning refreshes immediately rather than waiting a beat. A page loading visible starts beating; one loading hidden waits for its first show. Neither start fires an immediate pair on load — boot has just read both things.
- `beat()`: the `beating` guard at the top, taken before the first request and released in a `finally` — a beat due while its predecessor is in flight returns at the guard (abandoned, never overlapped), and a failure hands the guard back so the interval keeps going. Two requests per beat and exactly two: `await loadConversations()` (the list; keeps stale rows on failure) and, only when `state.id` is set, `await refreshConversation()` wrapped in try/catch — its failure says one line in the console, clears nothing, and stops nothing. The empty/first-run page pays one cheap request, zero notifications and zero logs.
- Notifications fire once per event because "new" is a diff against the response, not a timer: `seen` (the previous id set) and `wasLive` are captured before either request rewrites state. A row not in `seen` and not `state.id` (the conversation on screen is silent) notifies once; a `live_offer` that has moved to a new non-empty value notifies once. The stream tail keeps setting `state.liveOffer` itself, so a question this page's own turn produced reads as unmoved on the next beat.
- `notifyConversation` shows through `workerRegistration.showNotification` (never the page's constructor), tags per conversation, and carries `data: {id}` for the click. Permission: never asked on load; asked the first time a notice is wanted, once per page load (`notificationAsked`); denied returns before the ask; the ask and the show are both wrapped, so no unhandled rejection ever, and the polling is entirely independent of permission.
- `navigator.serviceWorker.addEventListener("message", …)`: a worker message naming a conversation runs `selectConversation(id)` — the existing row path, mid-turn refusal and all — then `openDrawer()`, so the row stands in its list beside the transcript it opened.

**`web/sw.js`** — a `notificationclick` handler: closes the notification, reads `event.notification.data.id`, and either focuses a window (after `postMessage({conversation: id})`) or opens `/?c=<id>` — the link boot already reads. The fetch pass-through and the no-cache promise are untouched; still no route, no asset, no new file (`TestEmbeddedSiteIsPlainFiles` passes unchanged).

## One interpretation to note

"The conversation currently on screen is silent" is implemented as the exclusion of the **open conversation from the new-row notice** (`row.id === state.id` continues). The offer notice deliberately does fire for the open conversation: the poll's only sight of offers is that conversation's own `meta`, so applying the silence there too would make "an offer that was not live before" unimplementable. The comment in `beat()` says this out loud. Offer answers given elsewhere therefore stop rendering as answerable via the meta re-read (AC 2), not via a notification — which matches the ticket's own framing of that scenario.

## Tests — `web_test.go` (+298 lines, six tests)

`TestTheConversationListBeatsWhileVisible` (one interval, guarded idempotent pair, single listener, hidden-branch-first, immediate beat, load-visible start), `TestTheBeatIsTwoRequestsAndNeverOverlaps` (counted: exactly two `await`s in `beat`, one `api(` in each caller, guard before the first request, release in `finally`, no `Promise.all` overlap trick, meta gated on `state.id`), `TestTheBeatSurvivesAFailure` (no screen-clearing or timer-stopping writes; the awaited meta refresh is inside try/catch), `TestNewConversationAndNewOfferNotifyOnce` (snapshot-before-request ordering, `seen`/on-screen exclusion, pointer-moved condition), `TestNotificationsRideTheWorkerRegistrationAndAskPermissionOnce` (no `new Notification(` in the stripped source, denied-guard-before-ask, exactly one `requestPermission(` call, both fallible calls wrapped, registration carried), `TestTheWorkerOpensTheConversationANotificationNamed` (worker handler contents, page message handler, id round trip). All in the file's established read-the-shipped-source style, appended beside the drawer tests.

## Verification

- The repo gate, as far as this container allows: `go build ./...`, `go vet ./...`, `go vet -tags routercheck ./...`, `gofmt -l .` clean, the `innerHTML`-of-`web/` grep empty, and `CGO_ENABLED=0 go test -count=1 ./...` — **all packages ok**. (`scripts/check` additionally runs `go test -race ./...`; the container has no C toolchain, so `-race` could not run here — the merge gate itself runs plain `go test ./...` per its own comment.)
- Because these tests are greps by house convention, I also ran the real `app.js` and `sw.js` in throwaway DOM/worker harnesses outside the repo (node `vm`, stubbed fetch/Notification/clients). 36 checks pass: boot = create+list then one timer; beat = exactly 2 requests; a source conversation appears in the drawer with one notice carrying its id, and says nothing again next beat; offer goes live → one notice, repeat and clear silent; one `visibilitychange` listener, hidden = 0 timers 0 requests, shown = 1 timer + immediate pair, ten cycles = 10 set/10 clear/1 live; a hung beat produces zero extra requests (max one in flight) and the interval beats on after; a refused list keeps stale rows and keeps beating; permission unasked at load, asked once on need, never twice, denied = no prompt no notice but the beat beats on; empty page = one request, no notice, no log; the worker's message opens the named conversation and raises the drawer; the click handler closes, posts `{conversation:id}` + focuses, and opens `/?c=`/`/` with none. `sw.js`'s three click paths (window, no window, no id) all verified.

## For the next agent

- Tree left uncommitted as instructed: modified `web/app.js` (+195), `web/sw.js` (+34), `web_test.go` (+298). No files added, no routes, no dependencies.
- `beatMillis` is 30000 with its reason at the top of `app.js`; that constant is the whole tuning knob if the stream ticket is ever weighed against it.
- The prior run (854978782674) failed without submitting; nothing from it was on disk — this run implemented from the ticket alone.

---

# review - f7ee9028d073

## Review: take it as it stands

I would merge this. Every acceptance criterion holds under independent verification, the code is scoped to the three files the ticket names, and the style matches the house. The notes at the end are for the next agent; none blocks.

## Verification performed (nothing in /work was changed)

- Gate, as far as this container goes: `go build ./...`, `go vet ./...`, `go vet -tags routercheck ./...`, `gofmt -l` over tracked Go (empty), the `innerHTML` grep of `web/` (empty), `CGO_ENABLED=0 go test -count=1 ./...` — **all packages ok**. `-race` cannot run here (no C toolchain), same limit the coder disclosed; the merge gate runs plain `go test ./...` per its own comment.
- Because the repo's tests are greps of the shipped source, I ran the real `web/app.js` and `web/sw.js` in my **own** throwaway node/vm harness (in /tmp, reading /work read-only): 57 behavioural assertions, all pass — boot creates+lists and arms one timer; a beat makes exactly two requests; a source-created conversation appears in the drawer with exactly one notification carrying its id and stays silent the next beat; an offer going live notifies once, repeats silent, answering elsewhere clears `state.liveOffer` with no notice; `deliveries` moves to `held` in state; hidden = 0 timers 0 requests; shown = one immediate pair + one timer; ten hide/show cycles leave exactly one live timer; a hung beat causes later ticks to be abandoned with zero extra requests and the interval beats on after; a refused list keeps stale rows, a refused meta warns one line, neither stops the poll nor rejects unhandled; permission unasked at load, asked exactly once on first need, denied = no prompt no notice but two requests; the nothing-open page pays one request, no notice, no log; the worker message opens the named conversation with the drawer open; `sw.js` closes, posts `{conversation:id}` + focuses, and falls back to `/?c=<id>` / `/`.
- Mutation sanity on the new Go tests (in a /tmp copy, never /work): removing the `if (beating) return;` guard, removing `startBeat`'s idempotence guard, and removing the `seen`/on-screen skip each fail the matching test. The tests are not vacuous.
- Scope: the diff touches only `web/app.js` (+195), `web/sw.js` (+34), `web_test.go` (+298). No new files, routes, assets, or dependencies; the sw `fetch` pass-through is untouched and `TestServiceWorkerPassesFetchThrough` / `TestEmbeddedSiteIsPlainFiles` pass unchanged. `/work` verified byte-for-byte by checksum before and after my run.

## Acceptance criteria, one at a time

1. **New conversation appears without reload, newest-first** — pass. The beat re-runs `loadConversations`, whose order is the store's `meta.Updated` (server.go `handleList`); drawer row appeared in my harness.
2. **Meta re-read on the same beat** — pass. Offer answered elsewhere clears `state.liveOffer` so `groupOffers` stops rendering buttons; `deliveries` shows `held`. Both verified against state.
3. **Visible-only, immediate on return** — pass. Hidden clears the interval and my harness sent zero requests while hidden; shown beats on the spot.
4. **Exactly-once start/stop, no accumulating timers, no double listener** — pass. One `beatTimer` with guarded `startBeat`/`stopBeat`, one `visibilitychange` listener; ten cycles left one live timer. The Go test additionally pins `beatTimer = ` to exactly three writes.
5. **Two requests per beat, counted by a test** — pass behaviourally (exactly two fetches). The counting is by source shape (`await ` occurrences in `beat`, one `api(` per caller), which is the repo's grep idiom, not a network counter.
6. **Stretches, never overlaps, survives failure** — pass. Guard taken before the first request, released in `finally`; hung beat abandoned; failures warn and beat on with stale rows intact.
7. **Notify once, silent repeats, on-screen silent** — pass, with the interpretation the coder flags: the open conversation is excluded from new-row notices, but the new-offer notice can fire for the open conversation. I checked this is forced: `conversationRow` carries only id/title/updated/last (server.go), so the open conversation's `meta` is the *only* place a poll can see an offer; silencing it too would make that clause unimplementable. Defensible and said out loud in code and submission.
8. **Permission on demand, never on load, denied is harmless** — pass, all four sub-claims verified.
9. **Through the registration, not `new Notification()`** — pass; no page constructor anywhere.
10. **Tap opens the conversation, drawer opens** — pass. Uses `click` + `postMessage` + `focus`/`openWindow` rather than the AC's "focusclick" — the standardized equivalent of that old API name.
11. **Empty/first-run beat harmless** — pass on the sensible reading: with nothing open it is one request, no notice, no log. Note the app auto-creates a conversation at boot, so a live first-run page pays the standard two cheap requests; "one request" can only mean the nothing-open path.
12. **Nothing new served** — pass, see scope above.

## Notes for the next agent (non-blocking)

1. **Race with a streaming turn.** The beat runs even while `state.sending`: if the meta GET is taken server-side *before* `stream.go` points `meta.live_offer` at a new offer but lands *after* the stream tail wrote `state.liveOffer`, `refreshConversation` briefly writes the stale empty value back and the just-arrived offer's buttons dim until the next beat (≤30 s). Mirror-image: a meta response that already carries the new offer can fire "a question is waiting" milliseconds before the question paints. No data loss, self-healing; if it ever needs closing, skip the meta refresh and the offer check while `state.sending`.
2. `web/app.js` line 1108's comment is 128 columns; the file had held near ≤114. There is no JS formatter in the gate, so it is purely cosmetic.
3. `strings.Count(beat, "await ")` counts inside comments, so a future comment containing the word "await" would spuriously fail the two-request test. Accepted house brittleness — worth knowing before someone "fixes" it.
4. If a new conversation surfaces before the SW registration promise resolves, its notice is dropped forever (the row enters `seen`). Milliseconds-wide window against a 30 s first beat; negligible.

## Style

The additions speak the file's voice — reasons over mechanics, the single-writer discipline on `beatTimer`, `beatMillis` at the top with its justification exactly as the plan asked, `sw.js` handler comments matching the existing pass-through prose. The six tests use the file's established `readSiteFile`/`jsFunctionBody`/`wantIn` grep idiom and sit beside the drawer tests. README untouched, consistent with sibling web tickets. The prior failed run left nothing on disk and this diff is self-contained, as claimed.

---

# commit - 40948900e3ac

## Committed, then rebased onto main — one commit, both sides alive

**Commit** `707f466` "Beat on the conversation list while the tab is visible", three files — exactly this task's work, nothing else was in the tree:

- `web/app.js` (+217 over main), `web/sw.js` (+67/-… changed), `web_test.go` (+322).
- No build output, no scratch files, no editor leftovers existed; `git status --porcelain` was just those three modifications. Tree is clean now.

## Checks on the commit as it stood (before the branch moved)

The project's own instructions: `scripts/check` (build, vet, `vet -tags routercheck`, innerHTML grep of `web/`, gofmt over tracked Go, `go test -race ./...`) and the merge gate in `config.yaml` (`go build`, `go vet`, gofmt, `go test ./...`).

- `go build -o $tmp ./...` OK · `go vet ./...` OK · `go vet -tags routercheck ./...` OK
- `git ls-files '*.go' | xargs gofmt -l` empty · `grep -rn innerHTML web/` no matches (exit 1)
- `CGO_ENABLED=0 go test -count=1 ./...` — **all packages ok**, root package 109 tests, none skipped or failed
- `-race` (the local bar's extra clause) **cannot run in this container**: `-race requires cgo` and there is no C toolchain. Same limit the coder and reviewer disclosed; the merge gate itself runs plain `go test ./...`.

**Verdict before the rebase: passed.**

## The rebase: main had moved, and it moved into the same two files

`main` was at `0347677` — the merged `web-push-offers-b93b4fed` (internal/push, `/v1/push` routes, the page's push subscription behind a `#push` button, `push` + `notificationclick` handlers in `sw.js`, and two new Node-run tests `sw_push_test.go` / `push_smoke_test.go`). Conflicts: two regions in `web/app.js`, two in `web/sw.js`; `web_test.go` merged clean.

How each was resolved — main's changes and this ticket's all survive:

1. **`sw.js` header** — main's prose about the two push listeners kept; the local-notification half appended, and the claim "the push ticket has somewhere to hang later" (now false) replaced with what the worker actually hosts.
2. **`sw.js` `push` handler** — main's, verbatim, untouched.
3. **`sw.js` `notificationclick`** — the two handlers became **one**. Two listeners would answer a single tap twice, and main's own Node harness stores one listener per name, so a duplicate would have silently stopped pinning push. The merged handler reads main's `data.conversationID` first and this ticket's `data.id` second, then: focus a window already on `/?c=<id>`; tell a window that can be told (`postMessage({conversation: id})` + focus, so the page runs `selectConversation` + `openDrawer` with no reload — the drawer-opens path this ticket asked for); focus + navigate where the window cannot be told; `openWindow` when there is none; `/` for a notice with no id.
   **The one behavioural call to name:** for a live window that can receive a message, a tap now selects in place instead of reloading via navigate. Main's navigate path is kept as the fallback and is exactly the path main's own `TestServiceWorkerShowsTheOfferAndOpensIt` drives. Nothing was dropped from either ticket.
4. **`app.js` registration comment** — main's "push listeners that wake a shut page" kept, plus the registration the beat's notices go through, and "push is out" widened to "push and the beat's notices are out" on plain http. The `workerRegistration` capture and the worker-message listener merged without conflict.
5. **`app.js` body** — both whole blocks kept, in order: main's Web Push section (`pushSupported`, `urlBase64ToUint8Array`, `subscribeToPush`, `enablePush`, the `#push` click, the silent `enablePush(false)` boot) then this ticket's notice-and-beat section, with a paragraph added saying they share one permission, that a person who pressed the button is already granted so the beat's first notice needs no ask, and that the beat's notice is the worker's local `showNotification` — no subscription, which is the half push cannot cover while the page is open.

**Two adjustments inside this task's own tests, both because main changed a fact they rested on:**

- `TestNotificationsRideTheWorkerRegistrationAndAskPermissionOnce` pinned `Notification.requestPermission(` to exactly one call file-wide; main's push button adds a second. Now pinned to two — one per path, each named — plus exactly one inside `notifyConversation` and the boot's silent `enablePush(false)` still present. The AC ("never on load, no repeated prompt") is still pinned: both prompts sit behind either a wanted notice or a click.
- `TestTheConversationListBeatsWhileVisible`'s doc comment claimed "the gate's toolchain is Go alone"; main's own commit corrected that same sentence elsewhere in the file, since two harnesses now do run `web/` under Node. Rewritten to say why the beat is still shape-checked here (it needs a document, a visibility state and a timer on top of what the push harnesses mock).
- Added: exactly one `notificationclick` listener in `sw.js`, and that the handler reads `data.conversationID` — main's contract, now pinned by this task's test too.

## Checks on the rebased tree

Same gate: build OK, vet OK, `vet -tags routercheck` OK, gofmt empty, innerHTML grep empty, **`CGO_ENABLED=0 go test -count=1 ./...` all packages ok**, root 109 pass / 0 skip / 0 fail. Main's Node-driven `TestServiceWorkerShowsTheOfferAndOpensIt` ran (Node v26 present) and passes against the merged worker, including all three of its click cases. `scripts/check`'s `-race` still cannot run here, for the same reason as before.

**Pairing: passed before, passed after.** Nothing was broken by the rebase, so nothing needed a follow-on fix.

Extra verification beyond the greps, since the merge point was a JS handler the repo's tests only half-execute:

- A scratch Node harness over the *merged* `web/sw.js` (in `/tmp`, repo untouched): eight click paths — local notice on a live page (message + focus, no navigate), on a stale page (focus + navigate `/?c=abc`), with no window (`openWindow /?c=abc`); push payload already-there (focus only), elsewhere (message + focus), in main's mock shape (focus + navigate); bare notice with and without a window (`/`). Notification closed in every case, and the harness throws on any second listener per name.
- A comment-stripped diff of `notifyConversation`, `beat`, `startBeat`, `stopBeat` between the pre-rebase and rebased `app.js`: **code identical** — only comments and the worker's click handler changed. `sw.js` max line width unchanged at 99 chars; `web_test.go` max unchanged at 162.

## Where it ended

```
707f466 Beat on the conversation list while the tab is visible
0347677 Merge branch 'web-push-offers-b93b4fed'
3301adf Send a Web Push notification for every new offer
```

`git merge-base --is-ancestor main HEAD` holds — one commit on main's tip, working tree clean, no rebase in progress, nothing pushed or forced, no history from before this run rewritten. `git remote -v` is empty, so main could not have moved during the run.

## For the next agent

- **An offer arriving while the tab is visible and push is subscribed now produces two notifications**: the worker's `push` notice (offer title + prompt, tagged with the offer id) and the beat's "a question is waiting" (tagged `orc.man.<conversation id>`). Different tags, so they do not replace each other. Each ticket specified its own notice, so the merge keeps both; suppressing one is a product call nobody in this chain made. Same for a brand-new conversation that a source also pushes about.
- Everything the review left standing still stands: the beat's meta refresh can race a streaming turn for ≤30 s; `strings.Count(beat, "await ")` counts the word inside comments; `web/app.js:1299` is 128 columns.
- The beat's tests remain greps. The house now has a Node harness pattern (`sw_push_test.go`) that a beat harness could follow — a document, a visibility state and a timer are all it needs — but that is a piece of work, not a rebase.
