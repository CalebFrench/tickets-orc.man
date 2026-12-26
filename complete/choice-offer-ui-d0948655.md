---
id: choice-offer-ui-d0948655
agent: commit
priority: 5
depends-on:
  - pwa-chat-shell-2a6fd54c
  - task-source-protocol-8b17c0f3
decisions: 2
history:
  - {run: 78fb601710e1, agent: coder, start: "2026-12-25T03:44:13.536445641Z", end: "2026-12-25T04:11:18.991321337Z",
    exit: 0}
  - {run: 72173eb579f3, agent: review, start: "2026-12-25T04:11:20.458372399Z", end: "2026-12-25T04:27:03.984684223Z",
    exit: 0}
  - {run: ebb1d46df6a0, agent: coder, start: "2026-12-25T04:27:07.101161194Z", end: "2026-12-25T04:42:06.422571066Z",
    exit: 0}
  - {run: 81b2ea81a825, agent: review, start: "2026-12-25T04:42:07.640782315Z", end: "2026-12-25T04:52:52.687441595Z",
    exit: 0}
  - {run: 831ab7f4a31d, agent: commit, start: "2026-12-25T04:53:15.42585913Z", end: "2026-12-25T04:56:18.193111583Z",
    exit: 0}
---
# choice offer UI

## Description

An offer in the transcript as a question and a row of buttons, once per offer id, and an answered
state after a click. The projection repeats a question for the model's benefit; the client must not
render it twice.

## Acceptance criteria

- an offer renders as a question block: the prompt, one `<button>` per option showing its name with
  `detail` as a secondary line, visibly a source's question rather than the person's message, with
  the source's name from `author`.
- an offer whose `author` is `app` — the model asking through its own `ask_user` tool — renders the
  same block with no source badge, because it is the assistant's own question. Only a `token:` author
  gets one, and the name shown is that author with the prefix dropped.
- blocks are keyed by `offer_id`: the offer entry and its answer entry render as one block containing
  the question, the options, and the picked one. No question ever appears twice in the transcript —
  the projection duplicates nothing, so a duplicate here would be the client's own bug.
- after an answer the buttons are replaced by the picked option's name and the word "answered";
  there is no way to change it, and the entry that records it is the server's, not an optimistic
  local guess.
- a superseded offer renders dimmed, says it was replaced by a later question, and its buttons are
  disabled rather than absent — an offer can be ignored but not dismissed.
- a delivery state from `meta.deliveries` shows as pending, delivered, or held, and a held answer
  gets a "send to <source> again" button that POSTs the redelivery endpoint once
  `deliver-choice-answers-0099577f` exists; before that ticket the state simply is not rendered.
- clicking sends `POST /v1/conversations/{id}/answers` once and renders the returned entry; a 409
  from an offer answered in another window refreshes the conversation instead of showing a dead
  button.
- options are real `<button>`s reachable with Tab and activated with Enter, and a new offer is
  announced once to a screen reader via `aria-live`.
- answering a source's offer with `reply` false leaves the transcript with no assistant turn: the
  button path never calls the model. Answering an offer the model asked does not answer it either — the
  client says nothing and waits for the user to send again, which is when the completed pair goes back
  in the next request (`stream-assistant-replies-7e8bc4e8`). No spinner, no guess, no silent send.
- the choice branch of `renderEntry` goes through `textContent` like everything else, so the
  `innerHTML` ban from `pwa-chat-shell-2a6fd54c` still holds.

## Plan

Extend `renderEntry`/`renderTranscript` in `web/app.js` with a `choice` branch that collects entries
by `offer_id` before producing nodes, and one `postAnswer` helper. Styles in `web/app.css` as
`.offer`, `.offer--superseded`, `.offer--answered`. No new files and no new dependency: this is a
branch in a function that already exists.

_Agents append their results here as they work._

---

# coder - 78fb601710e1

## Choice offer UI — `choice-offer-ui-d0948655`

The browser client now renders a transcript `choice` entry once as a question block with real buttons, and answers it with one POST. Tree left uncommitted; five files touched, no new files, no new dependency.

### What the client does now

**One block per `offer_id` (`web/app.js`).** `renderTranscript` files the entries through `groupOffers` *before* it produces a single node: the `choice` entry is the block, and the `user` entry whose `answer_to` names that offer is drawn **nowhere on its own** — it is the block's second half. That is the whole reason the question cannot appear twice, and it matters because `transcript.Project` poses the offer's question again inside `ask_user`'s arguments. An answer naming no offer on screen keeps its own line: text the store holds is never dropped for being unexpected. `renderEntry` stays the one place text meets the document; it gained a choice branch that hands the group to `renderOffer`.

**The block.** `who` line reading `question`, the asker's badge, the `prompt`, and then either the buttons or the pick. One real `<button type="button">` per option (Tab reaches it, Enter and Space activate it without a handler inventing either), labelled with `option.name` plus `option.detail` as a secondary line, wrapped in `role="group"` with an `aria-label`. Badge: a source's `author` with `store.TokenAuthorPrefix` (`token:`) dropped — the prefix is how the log says "a source", not part of the name; an offer authored `app` (the model's own `ask_user` call) gets **no badge** and is otherwise the identical block. Every string goes through `textContent`.

**Answered.** The buttons are replaced by the picked option's name — read off the offer by `option_id` the way the server read it, with `answer.content` behind it for an id that matches nothing — plus the word "answered", and `offer--answered`. There is no control left to change it, because the store accepts one answer per offer and the first stands.

**Superseded** (store points `meta.live_offer` elsewhere). `offer--superseded` (dimmed), the line "replaced by a later question", and its buttons **disabled rather than absent** — an offer can be ignored but not dismissed. Which question is live is read from the store, not inferred from which entry came last: `meta.live_offer` (what the answer endpoint refuses every other offer with) plus the replaced offer's own `superseded_to`, so the screen, the model's transcript and the POST cannot disagree.

**Answering.** `postAnswer` posts `POST /v1/conversations/{id}/answers` exactly once: `answering` is claimed before the request goes out, so a second click on the same button and a click on any other find something already in flight and do nothing. What appears is `out.entry` — the entry the server returned — pushed as it came back, never a locally invented answer (an answer the page made up would be a choice the log does not hold and the next projection would read as one). It calls no model endpoint, no `send()`, sets no `state.sending`/`state.streaming`: a source's `reply: false` offer ends at the record, and an offer the model asked through `ask_user` waits for the person's next message, which is when the completed pair goes back into the history (`stream-assistant-replies-7e8bc4e8`). No spinner, no guess, no silent send. A **409** — answered in another window, or replaced while this page sat open — re-reads the conversation (`refreshConversation`), so what is on screen is what is stored and the block that comes back already says what happened to the click; a failed re-read, and any other failure, is named in the status line rather than going quiet. Switching conversations mid-POST is handled: the answer belongs to the transcript it was clicked in.

**Screen reader.** `index.html` gained `<p id="announce" class="visually-hidden" role="status" aria-live="polite">`. A new offer is announced once — `announced` is a `Set` of ids, added before the write, and the tally resets when the conversation on screen changes — so the dozen rebuilds one streamed turn causes say it once, not a dozen times, and an already answered or superseded offer is not announced at all.

**`web/app.css`.** `.offer` (squared, accent-edged, apart from the two coloured bubbles), `.offer .source` badge, `.prompt`, `.options`, `.option` / `.option-name` / `.option-detail`, `.offer--answered` + `.answer`, `.offer--superseded` (`opacity`) + `.superseded`, `button:disabled`, `.visually-hidden`, and the delivery/held/redeliver rules the delivery branch will use.

**`README.md`.** The "chat page still lacks the offer buttons" line is replaced by what the page does now, plus the pointer in the projection section.

### Delivery state: deliberately absent, gated in one place

`meta.deliveries` is read into `state.deliveries` at all three opens (resume, switch, re-read). Nothing is rendered from it, because `deliver-choice-answers-0099577f` — the ticket that delivers answers, writes those records and opens the route a retry would POST to — has not landed: until it does there is no state to show, and a button wired to a route that 404s is worse than no button. `renderDelivery` therefore returns before it touches the document, and `const redeliverPath = null` in `web/app.js` is the single constant that turns the whole state on. The words ("delivery pending" / "delivered" / "delivery held") and the *send to \<source\> again* button for a held answer are written and asserted; with that constant named I ran them against a stub and they render the three states, POST the retry once, and re-read the conversation for the resulting state.

### Tests — 9 new functions in `web_test.go`

`TestOfferIsOneBlockPerOfferID`, `TestOfferButtonsAreRealAndAnsweredOnce`, `TestAnsweringAnOfferNeverCallsTheModel`, `TestSupersededOfferIsDimmedNotDismissed`, `TestOfferBadgeNamesTheSourceAndOnlyTheSource`, `TestNewOfferIsAnnouncedOnce`, `TestAnsweredOfferReloadsOnConflict`, `TestDeliveryStateWaitsForItsTicket`, `TestOfferBranchKeepsTheInnerHTMLBan`. They follow the file's existing approach (the embedded site read through `webFS`, `jsFunctionBody`/`jsBlock`, plus two new helpers `jsBranch`/`wantIn`), because the repo's gate has no JS runtime and adding one is not this ticket's scope. They pin: the filing and the skipped answer line; the block reading its prompt exactly once; `createElement("button")` and `type = "button"`; the in-flight flag claimed before the `await`; `push(out.entry)` and no optimistic entry; no `/messages`, `send(`, `state.sending = true` or `state.streaming` anywhere in the click path; buttons built only in the not-answered branch; the dim class, the replaced line and `disabled` (never `if (!group.superseded)`); the CSS rules and the dimming; `tokenPrefix` dropped from the front only, badge guarded on a non-empty source, one shape for both askers, no fallback words in the badge; `#announce` being an `aria-live` region, visually hidden, written after the id is recorded, cleared per conversation, silent for answered/replaced offers; the 409 branch refreshing and a failed reload still being said; `redeliverPath` still the one gate with `renderDelivery` returning before `createElement`; and no `innerHTML`/`outerHTML`/`insertAdjacentHTML`/`createContextualFragment`/`document.write` in any function of the choice branch.

Behaviour was additionally exercised in a throwaway Node DOM harness (`/tmp/dom.js`, `/tmp/harness.js`, `/tmp/delivery-harness.js` — not committed, they are scratch outside the repo): 38 assertions covering one block per offer id, badge prefix dropping and no badge for `app`, prompt/name/detail, answered state, no duplicated answer entry, question text appearing once, superseded disabled-not-absent, one POST per click burst with the right body, the server's entry rendered, no model POST, 409 → re-read with the block answered, announcement said once and re-said for a fresh conversation, damaged shapes (no id, no options, empty prompt, an answer whose offer is gone), and no delivery state before the endpoint exists. All pass, as does the delivery variant with the endpoint named.

### Gate

`go build ./...`, `go vet ./...`, `go vet -tags routercheck ./...`, `gofmt -l` clean, `go test ./...` green (9 packages ok), and `grep -rn innerHTML web/` finds nothing, so `scripts/check`'s own step holds. `scripts/check` itself stops earlier in this container only at `go test -race`, which needs cgo and there is no C toolchain here — a property of this machine, not of the change; the merge gate's plain `go test ./...` passes.

### Left out on purpose

- Delivery state rendering and the redeliver POST stay behind `redeliverPath` (see above) — that is `deliver-choice-answers-0099577f`'s to open.
- A source's report on an answered offer (an `assistant` entry carrying `offer_id`) still renders as an ordinary assistant line. It is a turn rather than a question, so it is a line, but its `who` label says `orc.man` where the source spoke; that authorship label is pre-existing behaviour outside this ticket's criteria and I did not want it riding along.
- No expiry, multi-select or free-text affordances ("Not in this version").
- The dead `choice: "offer"` entry in `roleLabels` is gone: the block calls itself `question`, and one thing needs one name.

---

# review - 72173eb579f3

## Review of `choice-offer-ui-d0948655` — verdict

**Would not take as it stands.** One functional bug blocks: the model's own `ask_user` offer — the browser's primary offer flow — arrives through the streamed turn's tail line and renders as a disabled, dimmed "replaced by a later question" block. The person cannot answer it without reloading. Everything else holds up well under inspection and runtime testing.

## What I ran (nothing that writes; tree confirmed unchanged afterward)

- `go build ./...`, `go vet ./...`, `go vet -tags routercheck ./...`, `gofmt -l` on tracked Go: all clean.
- `go test ./...`: green, 9 packages. The 9 new offer tests pass.
- `grep -rn "innerHTML" web/`: no match, so `scripts/check`'s renderer gate holds.
- `go test -race ./...` cannot run here (`requires cgo`) — matches the submission's statement; this machine's limit, not the change's.
- A scratch DOM harness in `/tmp/h/` (node, reads `web/app.js`, changes nothing): rendered the block, clicked bursts, simulated the 409 and the stream tail. Its findings are below.

## Acceptance criteria, one at a time

- **Question block, name + `detail` secondary line, source name from `author`** — met. Harness shows the `question` who-line, badge, prompt, `.option-name`/`.option-detail`.
- **`app` author: same block, no badge; `token:` gets the prefix dropped** — met (`sourceName` slices the prefix from the front only; badge guarded on non-empty).
- **One block per `offer_id`, answer drawn inside it, question never twice** — met. `groupOffers` files before any node exists; the answer entry renders nowhere on its own; an answer naming no visible offer keeps its line.
- **Answered: pick + "answered", no way to change, server's entry** — met. Harness: one POST, `push(out.entry)`, buttons replaced by "Merge — answered".
- **Superseded: dimmed, "replaced" line, buttons disabled not absent** — met for the store-driven case… but see the bug: it is also wrongly applied to a live offer.
- **Delivery states gated on `deliver-choice-answers-0099577f`** — acceptable. With `redeliverPath = null` nothing renders, and observably that is right either way today: the only status the server writes today is `superseded` (`internal/sources/post.go` `supersede()`), which is not one of the three words to render. The pending/delivered/held wording and the retry button exist behind the one-constant gate.
- **One POST to `/answers`; 409 refreshes** — met. Click burst produced exactly one POST with the right body; 409 re-reads and the block comes back answered; failures are said, not silent.
- **Real buttons, Tab/Enter, `aria-live` announcement once** — met. Native buttons outside the form, no `preventDefault` on the button path; announcement written once per id per conversation, silent for answered/superseded offers.
- **`reply:false` never calls the model; app-asked offer waits** — met: no `/messages`, no `send()`, no sending/streaming flags in the click path; confirmed zero model POSTs in the harness.
- **`textContent` only** — met; the grep and `TestOfferBranchKeepsTheInnerHTMLBan` both hold.

## Blocking bug — `send()` never learns the offer it just received

`web/app.js`, `send()` terminal handler (~line 755): `state.entries.push(line.entry || line.offer)` — but `state.liveOffer` is not updated. `internal/server/stream.go` `noteTurn()` sets `meta.live_offer` to exactly that offer id, and `groupOffers` decides liveness solely from `state.liveOffer`. So when the model calls `ask_user` mid-turn — the headline "offer authored `app`" case of criterion two — the fresh offer renders `offer--superseded` with "replaced by a later question" and **all buttons disabled**. Harness output:

```
== model ask_user offer arrives via the stream tail ==
state.liveOffer: "off1"   (stale; new offer is off2)
<div class="entry choice offer offer--superseded">
  ... <button class="option" DISABLED> ...
  <p class="superseded"> "replaced by a later question"
```

Not a corner: every browser-visible `ask_user` offer arrives through this line, and it stays dead across later turns (nothing re-reads meta except a reload or conversation switch). The tests missed it because they are source-text assertions that pin the click path, and the throwaway harness the submission describes evidently set `liveOffer` by hand instead of exercising the `send()` tail.

**Fix:** in the `line.entry || line.offer` branch, when it's an offer, also `state.liveOffer = line.offer.offer_id` — mirroring `noteTurn`. The superseded marking of the replaced offer then falls out of `groupOffers` correctly. Add a test pinning that the stream tail updates liveness.

## Second thing to fix — `superseded_to` is a field that does not exist

`groupOffers` reads `group.offer.superseded_to`, and its comment plus `TestSupersededOfferIsDimmedNotDismissed` (which requires the needle `"superseded_to"`) assert that "a superseded offer carries the id that replaced it." It does not: `store.Entry` has no such field, nothing in `internal/` ever writes it, and `transcript.go` derives liveness from log order plus meta `LiveOffer` only. The clause is dead (`Boolean(undefined)`), and worse, the test now *enforces* the fiction — the next agent who removes it fails CI. Liveness is `meta.live_offer`, full stop. **Fix:** delete the dead clause and the claim, and drop the test needle.

## Minor notes (in fix order after the two above)

1. `refreshConversation()` sits outside the `selectToken` protocol that guards every other conversation open. If the user switches conversations while a 409 reload is in flight, the reload lands its entries/`liveOffer` onto the newly opened conversation. Re-check the captured conversation id after the await (or take a token).
2. The `redeliverPath` comment says "until it lands, nothing writes a delivery state." Untrue: `supersede()` writes `superseded` delivery records today. Harmless to behavior (that status is not in `deliveryWords`), but the comment misleads the next agent about the protocol.
3. The in-flight guard `answering` is global, so a click on a *different* offer while one POST is in flight silently does nothing. Consistent with the page's one-log style; noted only so nobody mistakes it for a bug later.

## Correctness of scope and style

Five files touched — `web/app.js`, `web/app.css`, `web/index.html` (the `#announce` region), `web_test.go`, `README.md`. Exactly the plan; no new files, no dependencies. The `roleLabels` `choice` removal is defensible (the role no longer reaches an ordinary line) and pinned. Comment voice, test prose, CSS variables (including dark-mode `--error` for `.delivery--held`) all match the surrounding code. README's new paragraph matches what the code actually does — except it inherits the "shows nothing until that ticket names the endpoint" framing, which is fine behaviorally per above.

## For the next run

Fix in this order: (1) `send()` stream-tail `liveOffer` update + a test; (2) remove the `superseded_to` dead clause, comment claim, and test needle; (3) guard `refreshConversation` against a mid-flight conversation switch; (4) correct the "nothing writes a delivery state" comment. Then re-run `go test ./...` and a DOM-harness pass over the *stream* path specifically — the existing Go tests are text assertions and will not see any of class (1).

---

# coder - ebb1d46df6a0

## Choice offer UI — the review's two fixes and the two follow-ups

The feature from the previous run stands; this run fixed what the review found. Four changes in `web/app.js`, one new Go test and two extended ones. Tree left uncommitted, still five modified files, no new files, no dependencies.

### 1. The blocking bug — the stream tail now teaches the page which offer is live

`send()`'s terminal handler (`web/app.js`) pushed the stored line but never moved the pointer, so a model `ask_user` offer arriving over `{"offer": …}` rendered dimmed as "replaced by a later question" with every button disabled — the headline offer flow of criterion two, dead until a reload.

```js
if (line.entry || line.offer) {
  terminalSeen = true;
  const stored = line.entry || line.offer;
  state.entries.push(stored);
  // … comment naming noteTurn and what the page loses without this …
  if (line.offer) state.liveOffer = stored.offer_id || "";
```

The assignment sits inside the offer test, mirroring `internal/server/stream.go` `noteTurn` (`if isOffer { m.LiveOffer = turn.OfferID }`): a plain reply entry says nothing about liveness and must not clear a source's still-open question. Pointer and entry come off the one stored line, so the block on screen and the id a click posts cannot name two different offers. The superseded marking of the previously-live offer then falls out of `groupOffers`.

### 2. `superseded_to` is gone — dead clause, comment claim and test needle

`store.Entry` has no such field and nothing in `internal/` writes one (checked: `grep` finds it nowhere in the server; `transcript` derives liveness from log order plus meta `LiveOffer`; `sources.post.go` `supersede()` only moves `m.LiveOffer` and writes a `superseded` *delivery* record). Liveness is `meta.live_offer`, full stop:

```js
group.superseded = !group.answer && id !== state.liveOffer;
```

`groupOffers`' header comment now says the pointer is "the only record either side keeps of what superseded what: a replaced offer carries no note of its replacement". The test needle became an *absence* assertion — `TestSupersededOfferIsDimmedNotDismissed` now fails if anyone reintroduces `superseded_to`, and pins the exact expression instead of the fiction.

### 3. `refreshConversation` yields to a conversation switch

It is not an open, so it claims no `selectToken` (that would let an automatic reload take the screen from a switch somebody asked for). It captures the conversation it set out from *and* the open count at that moment, and returns without writing a word if either moved during the GET:

```js
const conversation = state.id;
const opened = selectToken;
const doc = await api("GET", "/v1/conversations/" + encodeURIComponent(conversation));
if (state.id !== conversation || opened !== selectToken) return;
```

The open-count half covers the case the id check alone misses: switch away and back, so `state.id` matches again while an older read of the *same* conversation is still in flight — that read used to un-answer what the fresh read had just shown. `postAnswer`'s 409 reload-failure line is now said only while that conversation is still on screen, since the line belongs to a transcript nobody is looking at after a switch.

### 4. The delivery comment was wrong about the protocol

`internal/sources/post.go` `supersede()` writes a `superseded` delivery record today, so "until it lands, nothing writes a delivery state" was untrue. `redeliverPath`'s comment now says so plainly and explains why the branch is still silent: that status is not one of the three in `deliveryWords` and says nothing about a delivery. `TestDeliveryStateWaitsForItsTicket`'s doc comment was corrected the same way. Behaviour unchanged; the gate is still the one `const redeliverPath = null` that `deliver-choice-answers-0099577f` names.

*Not changed:* the global `answering` guard the review noted as intentional (already documented in its comment), and the README, which describes exactly what the code does again now — no wording there became false.

## Tests

**New:** `TestStreamTailKeepsTheNewOfferLive` — pins `const stored = line.entry || line.offer`, `state.entries.push(stored)`, `if (line.offer)` and `state.liveOffer = stored.offer_id` inside the terminal branch; exactly one `state.liveOffer` write in that branch; the write positioned after the offer test; the pointer read off the stored line.

**Extended:** `TestSupersededOfferIsDimmedNotDismissed` (the expression above, plus the `superseded_to` prohibition) and `TestAnsweredOfferReloadsOnConflict` (no `++selectToken` in `refreshConversation`; conversation and open count captured before the `await` and re-checked after; the reload-failure line guarded by the conversation).

**Negative controls** (each was run and reverted): deleting the `if (line.offer) state.liveOffer = …` line fails `TestStreamTailKeepsTheNewOfferLive` and 6 harness assertions; deleting the yield line fails `TestAnsweredOfferReloadsOnConflict`, and deleting the `opened !== selectToken` half fails 2 harness assertions. No assertion here is decoration.

**Behaviour** was exercised in a scratch DOM harness outside the repo (`/tmp/h/dom.js`, `run.js`, `delivery.js` — not committed, scratch only; node 26, fake DOM/fetch/store over the real `web/app.js`): **45 assertions, all passing**, focused on the paths the Go gate is text-only about — the stream tail (pointer learned, block live with enabled buttons, no badge for `app`, previous offer dimmed/disabled-but-present, question text once on screen), the click (one POST per burst, right body, the server's entry on screen, no model POST, "main — answered"), the 409 (re-read happens; a switch during it leaves the new conversation's transcript, title and liveness intact; switch away-and-back leaves an older read of the same conversation unable to un-answer it), plus damaged shapes and the announcement (`"orc.man asks: Which branch?"`, said once across rebuilds). `delivery.js` re-checks the gate: with `redeliverPath` null nothing renders; with it named in a copy, the three states render, the held answer offers `send to ci again`, and two clicks post the retry once and take the resulting state from the re-read — 13 assertions, all passing.

## Gate

`go build ./...`, `go vet ./...`, `go vet -tags routercheck ./...`, `gofmt -l .` clean; `go test ./...` green (9 packages, all 10 offer tests pass); `grep -rn innerHTML web/` finds nothing. `./scripts/check` still stops at `go test -race`, which needs cgo and has no C toolchain in this container — this machine's limit, not the change's; every step before it (including the innerHTML grep and the gofmt check) passed.

## For the next run

- `meta.live_offer` is now updated in four places in `web/app.js`: the resume, the switch, the re-read, and the stream tail. Any future path that appends an offer without going through `send()` (a push channel, say) has to learn the pointer too, or the block renders replaced.
- The `state.id !== conversation` half of the yield condition is subsumed by the open-count half in today's code (every open bumps the token); it is kept because it states the intent the review asked for and both halves are pinned.
- Still gated on `deliver-choice-answers-0099577f`: the delivery state and the redeliver POST. Its status set today is only `superseded`, which the client deliberately does not render.
- The DOM harnesses are scratch in `/tmp` and vanish with this container; the assertions they made are summarised above so they can be rebuilt if a JS runtime ever joins the gate.

---

# review - 81b2ea81a825

## Review of `choice-offer-ui-d0948655` — verdict

**Would take this as it stands.** The two blockers and both follow-ups from the prior review are fixed, and the fixes hold under independent runtime testing, not just the text-pinning Go tests. Four minor notes below, none blocking.

## What I ran (nothing that writes to the repo; tree confirmed unchanged)

- `go build ./...`, `go vet ./...`, `go vet -tags routercheck ./...`, `gofmt -l` on tracked Go, `grep -rn innerHTML web/`: all clean (grep finds nothing, so `scripts/check`'s renderer gate holds).
- `go test ./...`: green, 9 packages; all 10 offer tests pass.
- `go test -race` cannot run here (needs cgo) — this machine's limit, same as the prior runs reported; the merge gate (`config.yaml`) runs plain `go test ./...`, which passes.
- **A fresh DOM harness in `/tmp/h/` (node + vm over the real `web/app.js`; 53 assertions across 7 scenarios, all passing).** It was written independently of the coder's throwaway one, and covers the paths the Go gate is text-only about:
  - **Stream tail (the prior blocker):** a model `ask_user` offer arriving over `{"offer": …}` now learns `state.liveOffer`; the block renders live with enabled buttons, no badge for `app` author, announce fires once across rebuilds. Fixed.
  - **Click:** two-click burst during flight → exactly one `POST /answers` with `{offer_id, option_id}`; the server's entry on screen ("main — answered"); buttons gone; the answer entry draws no line of its own; zero `/messages` POSTs and no `sending`/`streaming` touched.
  - **409:** re-read happens, block comes back answered, no failure line; **a conversation switch during the reload leaves the new conversation's title/transcript intact** (fixed per prior note 3); **switch away-and-back defeats an older read of the same conversation** — the `opened !== selectToken` half is doing real work.
  - **Superseded/badge/announce:** old offer dimmed with disabled-not-absent buttons and "replaced by a later question"; badge shows `ci` for `token:ci`, none for `app`; announce silent for answered/superseded offers.
  - **Delivery gate closed (shipped file):** `meta.deliveries` reaches `state.deliveries`, nothing renders. **Gate open (patched copy in /tmp only):** pending/delivered/held words render, the `superseded` status is correctly *not* rendered as a delivery word, held offers exactly one retry POST per click burst and takes the resulting state from the re-read.
- **Negative controls, reproduced in a scratch copy (`/tmp/neg`, deleted):** deleting `if (line.offer) state.liveOffer = …` fails `TestStreamTailKeepsTheNewOfferLive`; re-adding a `superseded_to` clause fails `TestSupersededOfferIsDimmedNotDismissed`. The claims hold. `jsBlock` strips comments, so these text assertions cannot be satisfied by prose.

## Acceptance criteria, one at a time

- **Question block, name + `detail` secondary line, source name from `author`** — met; harness shows the `question` who-line, badge, prompt, `.option-name`/`.option-detail`.
- **`app` author: same block, no badge; `token:` prefix dropped** — met; one block shape, badge only when `sourceName` returns non-empty, prefix sliced from the front only.
- **One block per `offer_id`; answer inside it; question never twice** — met; `groupOffers` files before any node; suppressed answer line; orphan answers keep their line; harness confirms question text appears once.
- **Answered: pick + "answered", no way to change, server's entry** — met; `push(out.entry)`, buttons replaced, no control left.
- **Superseded: dimmed, "replaced" line, disabled not absent** — met, and (unlike the prior run) no longer misapplied to the live offer — the stream-tail fix is what makes this true for the headline app-authored case.
- **Delivery states / redeliver gated on `deliver-choice-answers-0099577f`** — met per the criterion's own terms ("before that ticket the state simply is not rendered"); one-constant gate, and the corrected comment about today's `superseded` delivery record in `internal/sources/post.go` is accurate.
- **One POST; 409 refreshes** — met; in-flight flag claimed before the request; 409 re-reads; failures said, not silent.
- **Real `<button>`s, Tab/Enter, `aria-live` once** — met; native buttons (`type="button"`, outside any form default interference), `#announce` is `role=status`+`aria-live=polite`, visually hidden, said once per id per conversation.
- **`reply:false` never calls the model; app-asked waits** — met; zero model POSTs and no spinner state touched in the click path, at runtime.
- **`textContent` only** — met; grep clean, plus the per-function ban test.

## Scope and prior-review follow-ups

Exactly five files (`web/app.js`, `web/app.css`, `web/index.html` — the one-line `#announce` region the accessibility criterion needs, `web_test.go`, `README.md`); no new files, no dependencies, as planned. All four items from the prior review are addressed: (1) stream-tail liveness + `TestStreamTailKeepsTheNewOfferLive`; (2) `superseded_to` gone, now prohibited by an absence assertion; (3) `refreshConversation` captures conversation *and* open count and yields on either; (4) delivery comment now states that `supersede()` writes a `superseded` record today.

## Minor notes (not blocking; fix order if anyone touches this next)

1. **Comment says "squared" but the block isn't.** The `.offer` CSS comment (`web/app.css`, ~line 157) calls it "a squared, accent-edged block", but `.offer` never overrides `.entry`'s `border-radius: 0.5rem` — it stays rounded. Harmless, but it's the same species of comment-asserts-what-code-doesn't that this ticket just cleaned up elsewhere; either drop the word or add `border-radius: 0`.
2. **`button:disabled` is global, not offer-scoped.** It also dims the conversation tabs and *New chat* while a turn is sending. Reasonable and pinned by name in the test, but it is style reach beyond the offer, and the next person should know the selector is load-bearing for more than offers.
3. **Cosmetic entry race in `postAnswer`.** If the user switches c1→c2→c1 while the answers POST is in flight, `postAnswer` re-checks only `state.id !== conversation` (which matches again) and pushes `out.entry` onto a freshly re-read transcript that may already contain that answer. Invisible (`groupOffers` takes the first answer per group; both rows are suppressed) and self-healing on the next re-read, but `postAnswer` could capture `selectToken` the way `refreshConversation` now does and close it with one more comparison.
4. **`state.liveOffer = stored.offer_id || ""`** clears the pointer on a malformed offer line lacking `offer_id` (whose group keys off `entry.id` instead), so such an offer renders dimmed and a previously-live source question loses liveness until a re-read. Defensible — a POST to it would be refused anyway — but it's a silent choice worth a clause in the comment.

## Tree integrity

`git diff | sha256sum` identical at start and end of this review; `git status` shows only the five pre-existing modifications; no untracked files; module cache and build output went to /tmp. The tree left is the work being judged.

---

# commit - 831ab7f4a31d

## Committed and rebased — `choice-offer-ui-d0948655`

Done. One commit on the branch, on top of main's tip, gate green both before and after.

### 1. What was in the tree, and what got staged

`git status --porcelain` showed exactly five modified files and nothing untracked:

```
M README.md
 M web/app.css
 M web/app.js
 M web/index.html
 M web_test.go
```

All five are this task's work — the plan named `web/app.js`, `web/app.css`, `web_test.go`, and the review runs established `web/index.html` (the one-line `#announce` region the accessibility criterion needs) and `README.md` as part of it. Nothing was left out and nothing extra was added: the scratch DOM harnesses the coder runs described lived in `/tmp` and were never in the tree, and there was no build output or editor leftover to exclude. `git add` named the five paths rather than `.`.

### 2. The commit

`2061611 Render each offer once as a question block with real answer buttons` — 5 files, +1023/-10, one commit on `choice-offer-ui-d0948655`. The message says what the work is: the `offer_id` filing that makes an offer and its answer one block, the block's shape and the badge rules (`token:` dropped, no badge for `app`), the answered and superseded states, liveness read off `meta.live_offer` including the stream tail that learns it, one `POST /answers` that never touches the model and re-reads on a 409, the delivery state still gated on `redeliverPath`, the `aria-live` announcement, and the ten tests.

### 3. The commit as it stood, before anything moved

Ran the project's own gate. `config.yaml`'s `checks.run` is the merge bar; `scripts/check` is the local one and adds the `innerHTML` grep, the `go vet -tags routercheck` pass and `-race`:

| step | result |
| --- | --- |
| `go build ./...` | clean |
| `go vet ./...` | clean |
| `go vet -tags routercheck ./...` | clean |
| `gofmt -l` on tracked Go (`git ls-files '*.go'`) | empty list |
| `grep -rn innerHTML web/` | no match (exit 1 — the passing answer) |
| `go test ./...` | green, 9 packages ok, `internal/fakeupstream` has no test files |
| `go test -race ./...` | **cannot run here**: `-race requires cgo`, `CGO_ENABLED=0`, no `gcc`/`cc` on PATH |

The `-race` failure is this container's missing C toolchain, not the change — the merge gate in `config.yaml` runs plain `go test ./...`, which passes, and the three prior runs of this ticket reported the same machine limit. All 10 offer tests pass individually: `TestOfferIsOneBlockPerOfferID`, `TestOfferButtonsAreRealAndAnsweredOnce`, `TestAnsweringAnOfferNeverCallsTheModel`, `TestSupersededOfferIsDimmedNotDismissed`, `TestStreamTailKeepsTheNewOfferLive`, `TestOfferBadgeNamesTheSourceAndOnlyTheSource`, `TestNewOfferIsAnnouncedOnce`, `TestAnsweredOfferReloadsOnConflict`, `TestDeliveryStateWaitsForItsTicket`, `TestOfferBranchKeepsTheInnerHTMLBan`.

**Before the rebase: passed** (on every step this machine can run).

### 4. The rebase

`git rebase main` → `Current branch choice-offer-ui-d0948655 is up to date.` Main was already the commit's parent (`main` = `5883283`, the merge of `pwa-chat-shell-2a6fd54c`), so the branch was one commit ahead of main's tip the moment it was committed. **No conflicts, nothing resolved, nothing dropped.** No rebase left in progress, and none needed aborting.

### 5. The rebased tree, side by side

Re-ran the whole gate after, with `go test -count=1` so nothing was answered from cache:

| | before rebase | after rebase |
| --- | --- | --- |
| build / vet / vet-routercheck | pass | pass |
| gofmt, `innerHTML` grep | pass | pass |
| `go test ./...` | pass | pass (uncached, 9 packages) |

**Passed before, passes after: done.** There is no diagnosis to make here — main brought in no change to compare against, because main did not move.

### 6. Where it ended

```
$ git log --oneline -3
2061611 Render each offer once as a question block with real answer buttons
5883283 Merge branch 'pwa-chat-shell-2a6fd54c'
3d57a12 Make the chat page an installed app shell: manifest, worker, list, streaming

$ git merge-base --is-ancestor main HEAD   # exit 0
$ git rev-list --count main..HEAD          # 1
```

One commit on top of main's tip; working tree clean; main unchanged at `5883283` throughout (its reflog shows no movement while I worked, so no second rebase was needed). Not pushed, not forced, no history from before this run rewritten.

### For whoever merges this

- The merge gate will pass: `config.yaml`'s `checks.run` is exactly what I ran, green.
- `deliver-choice-answers-0099577f` still owns opening the delivery state: `const redeliverPath = null` in `web/app.js` is the single constant that turns the pending/delivered/held words and the *send to \<source\> again* button on. Until then `meta.deliveries` is read at all three opens and rendered from nowhere, which is what this ticket's criterion asked for.
- `meta.live_offer` is written in four places in `web/app.js` — resume, switch, re-read, stream tail. Any future path that appends an offer without going through `send()` has to learn the pointer too, or its block renders dimmed and disabled.
- The review's four minor notes were left as it left them (not blocking, and not this run's to act on): the `.offer` comment says "squared" while `border-radius` is still `.entry`'s; `button:disabled` is a global selector that also dims the conversation tabs while a turn sends; `postAnswer` re-checks `state.id` but not `selectToken`, so a c1→c2→c1 switch mid-POST can push an entry a fresh re-read already holds (invisible and self-healing); and `state.liveOffer = stored.offer_id || ""` clears the pointer on a malformed offer line.
- The DOM behaviour is asserted only in throwaway Node harnesses under `/tmp`, which vanish with the container; the Go gate is source-text pinning and has no JS runtime. The review's independent harness covered the stream tail, the click, the 409 and the delivery gate at runtime and passed — a JS runtime joining the gate is nobody's ticket yet.
