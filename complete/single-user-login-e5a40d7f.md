---
id: single-user-login-e5a40d7f
agent: commit
priority: 4
depends-on:
  - pwa-chat-shell-2a6fd54c
decisions: 2
history:
  - {run: 4902dbc7633d, agent: coder, start: "2026-12-25T07:34:36.894627867Z", end: "2026-12-25T08:16:34.167532139Z",
    exit: 0}
  - {run: 27404aa93bf8, agent: review, start: "2026-12-25T08:16:35.746518112Z", end: "2026-12-25T08:24:55.624468605Z",
    exit: 0}
  - {run: a227a6392371, agent: coder, start: "2026-12-25T08:24:58.832886339Z", end: "2026-12-25T08:33:50.446454908Z",
    exit: 0}
  - {run: 52c89ae293ad, agent: review, start: "2026-12-25T08:33:51.9862358Z", end: "2026-12-25T08:41:58.573980231Z",
    exit: 0}
  - {run: 8f38c10f632a, agent: commit, start: "2026-12-25T08:48:29.492868495Z", end: "2026-12-25T08:51:23.896531266Z",
    exit: 0}
---
# single-user login

## Description

One user, and the app has its own login. Sources keep using bearer tokens
(`source-tokens-and-ownership-3b6bbd75`), which this ticket does not touch. Web Push is
`web-push-offers-b93b4fed` and the deployment is `deploy-on-vps-e7121242`; both were lumped in here
originally and neither belongs.

This ticket also absorbs the proxy awareness the deployment needs — `trust_proxy_headers`, the
`Secure` cookie, the scheme in `/health` — because the app has to know it is public before anything
points a hostname at it. Behind a reverse proxy it binds loopback and is still reachable from
anywhere, so the bind address cannot be the test.

## Acceptance criteria

- the password is configured as a hash, never in the clear: `auth.password_hash` in the config
  file, or `auth.password_hash_file` naming a file that holds it. A config containing an
  `auth.password` key is refused at start, so the mistake cannot be made quietly.
- `orc.man passwd` reads a password and prints a hash to paste into the config.
- `GET /login` renders a plain form from the same `web/` embed; `POST /login` sets
  `orcman_session` — HttpOnly, SameSite=Strict, Path=/, and `Secure` when the request arrived over
  TLS or, with proxy trust enabled, `X-Forwarded-Proto: https` says it did — and redirects to `/`.
- `server.trust_proxy_headers` (default false, added to the config package from
  `config-and-data-dir-0ae6fb60`) decides whether `Forwarded` and `X-Forwarded-Proto` are read at
  all. Disabled, a client must not be able to claim `https` to a plain-http listener and get a
  `Secure` cookie or a redirected-scheme assumption; a test proves the header is ignored when off.
- `GET /health` reports the scheme it is serving and whether proxy trust is on, so a misconfigured
  start is obvious from one curl.
- a wrong password gives 403 after a constant-time comparison, with no indication of whether a user
  exists, and creates no session.
- unauthenticated `/` redirects to `/login`; unauthenticated `/v1/*` gives 401 with the JSON error
  shape the API already uses. `/health` and `/login` stay open, and `/v1/sources/*` is token-only
  and unaffected by the session check.
- sessions survive a restart: `data_dir/sessions.json` at 0600, one entry per browser, 30-day
  expiry, `POST /logout` drops the calling one. A second browser logging in does not disturb the
  first — still one user, several devices.
- five failed attempts per minute from one address, then a plain 429, with the window kept in memory
  only.
- state-changing `/v1` calls require an `X-Requested-With: fetch` header that `web/app.js` sets, so
  a cross-site form cannot answer an offer; both the header check and SameSite=Strict are tested.
- a server that is reachable by others cannot start without a password. "reachable" means
  `server.listen` outside loopback **or** `server.trust_proxy_headers` true — the proxy case is the
  VPS deployment, where the bind address is `127.0.0.1` and the app is on the public internet. Either
  way it is an error naming the keys involved, and it replaces the warning that
  `config-and-data-dir-0ae6fb60` logs today.
- README's auth paragraph says what exists: one user, hashed password, cookie sessions, bearer
  tokens for sources.

## Plan

`internal/auth`: `Verify`, a file-backed `Sessions`, and a `RequireUser` middleware applied to the
routes that need it rather than to the whole mux. `bcrypt` from `golang.org/x/crypto` is the second
non-stdlib module after yaml — say so in the commit message so the dependency count is not a
surprise. Keep the login form in `web/login.html` served by a handler, not stitched together with
`fmt.Sprintf`.

_Agents append their results here as they work._

---

# coder - 4902dbc7633d

## Single-user login — done

All work left uncommitted in `/work` (tree touched, nothing committed).

### What was built

**`internal/auth` (new package)**
- `auth.go` — bcrypt password verification (`Verify` uses bcrypt's constant-time comparison; `ValidHash` checks bcrypt shape `$2[aby]$NN$…`).
- `sessions.go` — file-backed session table at `data_dir/sessions.json`, mode **0600**, atomic writes (temp+rename+fsync). Entries store only the **SHA-256 hash** of each session id beside its expiry; ids are 32 crypto/rand bytes, base64url. One entry per browser (`Create` adds, never replaces), **30-day expiry** (`DefaultExpiry`), survives restart, `Drop(id)` removes only the calling session. Corrupt file warns and fails closed.
- `require.go` — `RequireUser(sessions, reject)` middleware: proceeds only on a live `orcman_session` cookie.
- `limit.go` — in-memory login throttle: **5 fails / minute / address**, memory-only by design (restart clears it).

**Config (`internal/config`)**
- `auth.password_hash` and `auth.password_hash_file`; `server.trust_proxy_headers` (default false).
- A clear `auth.password` key is refused at load **in any shape** — value, `password:`, `password: null`, empty — in every YAML document of every config source; the refusal names `auth.password`, both hash keys and `orc.man passwd`.

**Server (`internal/server/login.go` + wiring)**
- `GET /login` serves `web/login.html` from the same embed as the app; `POST /login` checks the password with bcrypt and on success mints a session and sets `orcman_session` — `HttpOnly; SameSite=Strict; Path=/; Max-Age=2592000`, plus `Secure` iff the request arrived over TLS (directly, or via proxy headers when trusted), then redirects 303 to `/`. Wrong password: constant-time, one JSON 403 (`login failed: incorrect password`), identical whether or not a username field is present, no session file written. Throttle first: blocked address gets plain **429** before bcrypt runs.
- Proxy: with `trust_proxy_headers` false, `X-Forwarded-Proto`/`Forwarded`/`X-Forwarded-For` are ignored for scheme, cookie and throttle-address; with true, the first forwarded proto decides and the first forwarded for-address is the throttle key (RemoteAddr otherwise).
- `POST /logout` clears the calling browser's cookie (`Max-Age=0`) and drops only its table entry.
- Gating: state-changing `/v1` routes wrapped in `guard(h, true)` → **`X-Requested-With: fetch` required** (403 JSON in the existing error shape, checked before session), all person `/v1` behind session check (401 `{"error":"unauthorized: a login session is required"}`); `/v1/sources/*` remain token-only and never consult a session; `/health` and `/login` stay open; the site behind login redirects `/` → `/login`.
- `/health` now reports the served scheme and proxy trust: `ok data_dir=… model=… scheme=http proxy_trust=false`.

**`orc.man passwd`** — reads one password from stdin (never argv), refuses empty/args, warns when stdin is a tty and suggests `read -rs PASSWORD | orc.man passwd`, prints exactly one bcrypt hash line.

**Startup refusal** — `refuseReachableWithoutAuth` replaces the old warning: listening beyond loopback **or** `trust_proxy_headers: true` with no resolved hash is refused before bind/openDataDir, naming `auth.password_hash`, `auth.password_hash_file` and `orc.man passwd`. Hash resolution validates the hash shape, refuses both keys set, missing/empty/unreadable file. Loopback with no password still serves (unchanged dev flow).

**`web/`** — `login.html` added (self-contained form, inline styles); `app.js` sends `X-Requested-With: fetch` on every call including the streamed message fetch.

### Tests
- `internal/auth` unit tests (verify/hash, sessions per-device, restart, expiry, corrupt file, throttle window, concurrency).
- Config tests: `auth.password` refused in every shape; hash keys + `trust_proxy_headers` round-trip.
- `auth_login_test.go` (root, ~25 cases): form served; cookie `HttpOnly`/`SameSite=Strict`/`Path=/`/`Max-Age=2592000`; wrong password 403 + no session written + identical reply with a username field; five failures → 429 (other addresses unaffected); `Secure` on TLS, on trusted `X-Forwarded-Proto: https`, on trusted `Forwarded proto=https`; **not** `Secure` when headers are forged but trust is off, nor when trusted proxy says http; `/` redirect, `/health` + `/login` open with login on; `/v1` 401 JSON shape; sources create works with token + no cookie and still gets the unchanged source 401 without one; XRW guard 403 (missing/wrong header) vs 201 with it; `app.js` embed contains the header; sessions survive restart through the handlers; logout drops only the calling browser (the other device still works); `sessions.json` 0600; no-password mux registers no login routes; `resolvePasswordHash`, `passwdCommand`, `refuseReachableWithoutAuth`, and `serve` refusing a `0.0.0.0` start without a password (no lock created).
- Existing tests adapted minimally: request helpers send `X-Requested-With: fetch` for non-GET; `newMux` takes the password hash; embed list includes `web/login.html`.

### Verification
- `go vet ./...` clean; `gofmt` clean; `go test -count=1 ./...` — **all 11 packages ok** (race detector unavailable here: `-race` needs cgo; `./scripts/check` runs the race tests in an environment that has it).
- Real-binary smoke test on loopback: passwd CLI → config → `/health` line, `/` → 302 `/login`, form, correct login 303 + full cookie attributes, wrong password 403, `/v1` 401 without cookie / 403 without `X-Requested-With` / works with both, forged `X-Forwarded-Proto` ignored with trust off, `sessions.json` mode 0600 with hashed ids, cookie still works after killing and restarting the server, logout clears only that browser (other session untouched).

### README
Auth sections rewritten: hash-only config (both keys + `passwd`), login/session cookie semantics, throttle behavior, proxy trust, sessions file, `X-Requested-With` + SameSite rationale, sources-untouched guarantee, reachable-needs-a-password refusal replacing the warning, `/health` scheme/proxy_trust output, config sample, container guidance, `orc.man passwd` in Commands; binary/image size claims re-measured from the Dockerfile's own build line (8,470,688 bytes / ~8.1 MiB / ~3.4 MiB gzipped) as the size test demands.

### Files
New: `internal/auth/{auth,sessions,require,limit,auth_test}.go`, `internal/server/login.go`, `web/login.html`, `auth_login_test.go`.
Modified: `main.go`, `internal/server/{server,static}.go`, `internal/config/config.go`, `web/app.js`, `README.md`, `go.mod`/`go.sum` (`golang.org/x/crypto` now a direct dep), plus test adaptations in `main_test.go`, `web_test.go`, `internal/server/{helpers,delivery,stream,model}_test.go`, `internal/config/config_test.go`.

---

# review - 27404aa93bf8

## Review of single-user-login-e5a40d7f

**Verdict: not quite acceptable as it stands.** Everything the ticket's twelve acceptance criteria ask for is present, wired, and tested, and the tree builds clean — but there is one real bug in the login throttle's forwarded-address normalization, two doc comments that now state the opposite of the truth, and the shipped container config's comment describes the warning this ticket deleted while the ticket's own plan item about the commit message is moot because nothing was committed. In the order someone should fix them:

### 1. Bug: `firstForwardedValue` mangles IPv6-with-port values (`internal/server/login.go`)

`firstForwardedValue` strips a leading `[` and a trailing `]` **before** calling `net.SplitHostPort`, so a value of the RFC 7239 form `[2001:db8::1]:51203` becomes `2001:db8::1]:51203` — SplitHostPort then fails on the stray `]` and the value is returned whole. Verified against the actual code in a scratch copy:

```
"[2001:db8::1]:51203" -> "2001:db8::1]:51203"   (expected "2001:db8::1")
"[::1]"               -> "::1"                   ok
"203.0.113.9:41234"   -> "203.0.113.9"          ok
```

The doc comment directly above it promises the opposite ("quotes off, port off, brackets off… An address spelled two ways still lands on one throttle entry"). Impact: with `trust_proxy_headers: true`, a proxy writing the standard bracketed-with-port form (`For="[2001:db8:cafe::1]:4711"` is the RFC's own example; Traefik emits it) makes every ephemeral port its own throttle bucket — **the five-fails-a-minute limit is bypassable for such clients**. Scope is narrow: it only keys the throttle (`clientAddr`), not the Secure-cookie path, and only with trust on; that is why it is one bug and not a structural problem. Right shape: call `net.SplitHostPort` on the value **before** stripping brackets (it handles `[v6]:port` correctly), or only strip brackets when the string starts `[` *and* ends `]`. No test covers the address path for bracketed input — the one test using `for="[2001:db8::1]:51203"` only exercises the `proto=https` half; add a throttle-key case.

### 2. Stale comments that now say the opposite of the code

- `internal/server/answers.go:5` — "the same unauthenticated surface as the rest of `/v1/conversations/*` until single-user-login-e5a40d7f".
- `internal/server/redeliver.go:9` — "no token, the same unauthenticated surface until single-user-login-e5a40d7f".

Both routes are now session-gated and XRW-guarded. The run updated the equivalent headers in `server.go` and `static.go` for exactly this reason and missed these two.

### 3. `deploy/container-config.yaml` describes behavior that no longer exists

Its header comment still says the 0.0.0.0 listen "still carries the server's own warning - orc.man has no login yet (ticket single-user-login-e5a40d7f)". The warning is gone, replaced by a start refusal — which means **the stock image config (`listen: 0.0.0.0:8090`, no auth keys) now refuses to start the shipped image outright**. That is the ticket's intended rule, but this file — the one the image bakes to `/etc/orc.man/config.yaml` — says nothing about the password requirement or the `auth.*` keys, while the README's container paragraph was updated. The comment needs rewriting to name the refusal and the keys (the `deploy-on-vps-e7121242` run is the one that will care).

### 4. Nothing is committed, so the plan's commit-message requirement is unmet

All work sits uncommitted (branch tip = `553ac84`, same as `main`). The plan explicitly says the bcrypt dependency — the second non-stdlib module after yaml — must be *named in the commit message*; whoever commits must do that. Files are also still untracked, and note `scripts/check`'s gofmt gate only covers `git ls-files`, so the new files escape it until added (they are gofmt-clean today).

### Acceptance criteria, one at a time — all twelve met

1. **Hash-only config** — `auth.password_hash`/`auth.password_hash_file` in `internal/config/config.go`; `clearPasswordKeyError` scans the YAML node tree per document before decoding, so `password:` with a value, empty, null, or bare is refused whatever else the file holds (test covers all four shapes; alias-expansion is covered by node decoding; env/flag sources carry no password key).
2. **`orc.man passwd`** — stdin-only, refuses args/empty, tty warning with the `read -rs` spelling, exactly one output line, verified against bcrypt in `TestPasswdCommand`.
3. **GET/POST /login** — form served from the embed (no `Sprintf` stitching, per the plan), cookie `HttpOnly; SameSite=Strict; Path=/; Max-Age=2592000`, `Secure` on TLS or trusted `X-Forwarded-Proto`/`Forwarded proto=`, 303 to `/`. Tested, incl. raw `Set-Cookie` line assertions.
4. **`trust_proxy_headers`** — default false; off means the forwarded headers are not read at all; `untrusted_forwarded_https_is_not_https` is the proof the ticket demanded.
5. **`/health`** — `ok data_dir=… model=… scheme=… proxy_trust=…`, open without a session, both states tested.
6. **Wrong password** — 403 via bcrypt's constant-time compare, one sentence, byte-identical with a username field present, `sessions.json` never created (asserted by `os.Stat`).
7. **Gating** — `/` → 302 `/login`, `/v1` → 401 in the existing `replyError` JSON shape, `/health`+`/login` open, `/v1/sources/*` token-only and proven unaffected (201 with token and no cookie, unchanged 401 without). No password configured → no login routes at all, surface as before.
8. **Sessions** — `data_dir/sessions.json` at 0600 (atomic temp+rename+fsync, only SHA-256 of the id stored), per-browser entries, 30-day `DefaultExpiry`, restart-survival and logout-drops-only-caller tested end to end through two real logins.
9. **Throttle** — 5/min/address sliding window, plain-text 429 before bcrypt runs (even for the right password), other addresses unaffected, memory-only (`internal/auth/limit.go`), unit-tested incl. window expiry.
10. **`X-Requested-With: fetch`** — all four state-changing person routes wrapped, missing/wrong value → 403 JSON, 201 with it; `web/app.js` sends it on `api()` and on the streamed post (test counts occurrences in the embedded file); SameSite=Strict asserted on every cookie test.
11. **Reachable-needs-a-password** — `refuseReachableWithoutAuth` replaces `listenWarning`, refuses non-loopback bind **or** trust-on with no resolved hash, names `server.listen`/`server.trust_proxy_headers`/`auth.password_hash(_file)`/`orc.man passwd`, runs before bind and before the lock file (tested); loopback-without-password still starts.
12. **README** — one user, hashed password, cookie sessions, sources' bearer tokens untouched, proxy trust, throttle, sessions file, `/health` line, config sample, container guidance, `passwd` in Commands. The size-claim rewrite is **not** scope creep: the existing `TestReadMeStatesTheSizeOfWhatTheImageShips` holds the figure within 1% of the Dockerfile's own build line, and adding bcrypt moves the number from 8,286,368 past that bound; I ran it and it passes at 8,470,688.

### Verification run

`go build -o <tmp>/ ./...`, `go vet ./...`, `go vet -tags routercheck ./...` — clean. `gofmt -l` on tracked Go — clean. `go test -count=1 ./...` — all 11 packages ok (the root suite includes the login file; targeted `-v` run of the ~25 login cases all pass). `go mod verify` ok; `go mod tidy -diff` empty — go.mod/go.sum are exactly tidy. `-race` genuinely unavailable here (CGO_ENABLED=0, no cc), as the coder said; the sessions/limit locking is mutex-guarded but its race claim rests on the image builder's run.

### Minor observations (not blocking)

- Ordering: `guard` checks XRW *before* the session, so an unauthenticated state-changing call without the header gets 403, not 401. The ticket's criteria overlap here and the code comments the choice; every authenticated-with-header call does get 401. Fine as a reading, worth one sentence in the commit message.
- `passwd`/bcrypt silently truncates passwords past 72 bytes; standard caveat, not asked for, could warn.
- `Sessions.Valid` re-reads the file per request — fine at this scale and consistent with `authz`'s style.

### What the tree looks like

Untouched by this review: `git status` shows the same 15 modified + 4 untracked paths as on arrival, `git diff --stat` identical to the submission. Nothing was formatted, fixed, or written in /work; my scratch work lived in /tmp.

---

# coder - a227a6392371

## Single-user login — review findings fixed

All work left uncommitted in `/work`. This run took the review of the previous coder run and fixed its numbered findings, plus the same defect class where it appeared beyond the two files the review named.

### 1. Bug fixed — forwarded throttle address kept the ephemeral port (`internal/server/login.go`)

The review's diagnosis was right, and the real scope was one step wider than `firstForwardedValue` alone: bracket-stripping ran **before** `net.SplitHostPort`, so `[2001:db8::1]:51203` became `2001:db8::1]:51203`, SplitHostPort refused it, and the port survived into the throttle key — and separately, the `Forwarded: for="…"` parameter path never ran through that normalisation **at all**, so even a well-formed IPv4 `for=203.0.113.9:41234` keyed per-port. With `trust_proxy_headers: true` the five-fails-a-minute limit was bypassable by any proxy emitting RFC 7239's own `For="[2001:db8:cafe::1]:4711"` form.

Shape of the fix: `firstForwardedValue` is now purely "first comma element, lowered, trimmed, quotes gone" (its doc comment no longer promises address work), and a new `normalizeForwardedAddr` does the address step — **SplitHostPort first, brackets off after** — applied on both the `X-Forwarded-For` and the `Forwarded` `for=` path. `unknown` normalises to absent on both, so the caller falls back to `RemoteAddr` instead of merging such clients into one entry. Scheme/`Secure`-cookie behaviour is unchanged; only the throttle key path changed.

**Tests added** (both verified to *fail* against the old logic in a scratch copy and pass against the fix):
- `TestLoginThrottleKeysOnTheClientNotThePort` (`auth_login_test.go`, root): one IPv6 client behind one proxy RemoteAddr, five failures spelled five ways (`X-Forwarded-For` bracketed-at-two-different-ports and bare, `Forwarded: For="[…]:33333"`, and `for="[…]:44444";by=…;proto=https`) → the sixth attempt on yet another ephemeral port is 429; a *different* client behind the same proxy still gets 403/303, so the test also pins that the key is not the shared RemoteAddr.
- `internal/server/login_test.go` (new file): table tests for `normalizeForwardedAddr` (bracket-with-port quoted and bare, bracketed-no-port, bare v6, IPv4 ±port, case/whitespace, `unknown`/empty) and `firstForwardedValue` (first element only, `unknown` absent, parameter lists left intact for the proto/for parsers).

### 2. Stale comments corrected — the two named, plus six more in the same class

Named by the review, now describing the gated reality (session cookie + `X-Requested-With: fetch`, pointing at `login.go`): `internal/server/answers.go`, `internal/server/redeliver.go`.

The same sweep found more comments that still asserted the pre-login world as present; since the review's defect was precisely "comments that state the opposite of the truth", I fixed these too — comment-only, no behavior touched:
- `internal/config/config.go` — `DefaultListen`'s "loopback because there is no login yet" → loopback is the only address a no-password server may answer on, naming the `main.go` refusal.
- `web/app.js` header — "sound while the default listen address is loopback, revisit via single-user-login" → identity is the session cookie and the `X-Requested-With` header; a page on another origin cannot forge them. (The `TestAppJSRequestsFetch` count pattern is the quoted JSON form, so the comment's unquoted mention cannot affect it; suite confirms.)
- `internal/server/events_test.go` ×2 — "takes no token until single-user-login-e5a40d7f" → no *source* token, cookie or not.
- `internal/server/sources_test.go` ×2 — "person's surface stays unauthenticated because login is that ticket's job" / "until … lands" → the two-surfaces-each-to-itself promise that is now true (conversations take no source token; sources never consult a session), noting these test servers run passwordless. `helpers_test.go:297` and `delivery_test.go:410` were already updated by the previous run and left alone.

### 3. `deploy/container-config.yaml` rewritten where it described the deleted warning

The `listen:` bullet no longer promises a warning; it names the start refusal — a listen outside loopback needs `auth.password_hash` (or `auth.password_hash_file`) resolved to a bcrypt hash, `orc.man passwd` for making one, or the container exits at start naming the keys — and says the stock file is a starting point, not a running server. Added a `server.trust_proxy_headers: false` entry to the "left at defaults" list (what the flag gates, and that trust-on is itself reachable under the refusal whatever the bind), and the closing "no secrets" paragraph now says the hash belongs in the mounted file, not the image. Values unchanged (`listen`, `data_dir`), which the dockerfile tests assert.

### 4. Commit (deliberately not mine)

Left uncommitted as instructed: 20 modified paths + 5 untracked (`auth_login_test.go`, `internal/auth/`, `internal/server/login.go`, `internal/server/login_test.go`, `web/login.html`). The next agent's commit message must: name **`golang.org/x/crypto` (bcrypt) as the second non-stdlib module after yaml** (the plan's explicit requirement); note the guard ordering choice (XRW checked before the session, so an unauthenticated state-changing call without the header gets 403 rather than 401); and — since this run's fix is security-relevant — say the forwarded-address normalisation drops the port before bracket-trimming so the login throttle keys per client, not per port. Note `scripts/check`'s gofmt gate only sees `git ls-files`, so the untracked files escape it until `git add`; all of them are gofmt-clean now.

### Verification

- `go build ./...`, `go vet ./...`, `go vet -tags routercheck ./...` — clean. `gofmt -l .` — silent. `go mod tidy -diff` — empty; `go mod verify` fine.
- `go test -count=1 ./...` — all 11 packages ok (root includes the new throttle case; `internal/server` includes the new unit file). `-race` remains unavailable here (no cgo/cc), same as the previous run; `./scripts/check` covers it where a toolchain exists.
- Regression validity: reverted only the normalisation order in a `/tmp` copy — both new tests failed there (`… = "2001:db8:cafe::1]:4711", want "2001:db8:cafe::1"`, and no 429), pass against the fix; scratch deleted.

Nothing else from the review was actionable: its minor observations (bcrypt 72-byte truncation, per-request file re-read) were explicitly not asked for and were left out.

---

# review - 52c89ae293ad

## Review of single-user-login-e5a40d7f (second review, of the fix run)

**Verdict: I would take this as it stands.** All twelve acceptance criteria are met, the previous review's four numbered findings are all addressed, and the one security bug among them (the forwarded-throttle-address normalization) is fixed with regression tests I independently confirmed actually fail against the old broken logic. What remains is process, not code: nothing is committed yet, so whoever commits must carry the commit-message content the plan demands — listed at the end.

### 1. Acceptance criteria, one at a time

1. **Hash-only config** — `auth.password_hash` / `auth.password_hash_file` in `internal/config/config.go`; `clearPasswordKeyError` scans each YAML document's node tree before decoding, so `auth.password` is refused with a value, empty, bare-key, and even alongside a valid hash; the refusal names both hash keys and `orc.man passwd`. `TestAuthPasswordKeyIsRefusedInAnyShape` covers all four shapes. Met.
2. **`orc.man passwd`** — stdin-only, refuses args and empty input, warns on a tty with the `read -rs` spelling, prints exactly one line; `TestPasswdCommand` verifies the printed line against bcrypt itself. Met.
3. **GET/POST /login** — form served from the embed (`web/login.html`, no Sprintf stitching, per the plan); cookie `HttpOnly; SameSite=Strict; Path=/; Max-Age=2592000`, `Secure` on TLS or trusted `X-Forwarded-Proto`/`Forwarded proto=https`, 303 to `/`. Raw `Set-Cookie` line assertions in `TestLoginIssuesTheSessionCookie`. Met.
4. **`trust_proxy_headers`** — default false; off means the forwarded headers are not read for scheme, cookie or throttle key; `untrusted_forwarded_https_is not_https` is exactly the proof the ticket demanded. Met.
5. **`/health`** — `ok data_dir=… model=… scheme=… proxy_trust=…`, open without a session, both states tested. Met.
6. **Wrong password** — 403 via bcrypt's constant-time compare, byte-identical with a username field present, `sessions.json` never created (asserted by `os.Stat`). Met.
7. **Gating** — `/` → 302 `/login` (whole site behind the check), `/v1` → 401 in the existing `replyError` JSON shape, `/health`+`/login` open, `/v1/sources/*` proven token-only (201 with token and no cookie, unchanged 401 without). No password → no login routes at all. Met.
8. **Sessions** — `sessions.json` at 0600 (atomic temp+rename+fsync, only SHA-256 of the id stored, corrupt file fails closed), per-browser entries, 30-day expiry, restart survival and logout-drops-only-caller tested through two real logins. Met.
9. **Throttle** — 5 fails/min/address sliding window, plain-text 429 before bcrypt runs (even for the right password), other addresses unaffected, memory-only (`internal/auth/limit.go`). Met.
10. **`X-Requested-With: fetch`** — all four state-changing person routes guarded; missing/wrong value 403, 201 with it; `web/app.js` sends it on `api()` and the streamed post (counted in the embedded file). SameSite=Strict asserted on every cookie test. Met.
11. **Reachable-needs-a-password** — `refuseReachableWithoutAuth` replaces `listenWarning` (both gone from the tree), refuses non-loopback bind **or** trust-on with no auth keys, names `server.listen`/`server.trust_proxy_headers`/`auth.password_hash(_file)`/`orc.man passwd`, and runs before bind and before the lock file (`TestServeRefusesReachableWithoutPassword` asserts no lock created). Met.
12. **README** — one user, hashed password, cookie sessions, sources' bearer tokens untouched, plus proxy trust, throttle, sessions file, `/health` line, config sample and `passwd` in Commands. Met.

Plan items also hold: `internal/auth` with `Verify`, file-backed `Sessions`, `RequireUser` applied per-route rather than to the mux; bcrypt as second non-stdlib module (go.mod has exactly two, `go mod tidy -diff` empty — I ran it).

### 2. The previous review's findings

- **Finding 1 (throttle-address bug)**: fixed in `internal/server/login.go` — `normalizeForwardedAddr` now runs `net.SplitHostPort` **before** trimming brackets, and it is applied on both the `X-Forwarded-For` and the `Forwarded for=` path (the review had missed that the `Forwarded` path never normalized at all; this run caught that wider scope itself). I verified this is not just claimed coverage: in a scratch copy at /tmp I reverted the order to brackets-first and both new tests failed exactly where they should (`normalizeForwardedAddr("[2001:db8:cafe::1]:4711") = "2001:db8:cafe::1]:4711"`, and the five-spellings throttle test got 403 instead of 429); against the submitted code they pass. `TestLoginThrottleKeysOnTheClientNotThePort` also pins the other failure mode — a different client behind the same proxy is not locked out, so the key is neither the shared RemoteAddr nor address-plus-port.
- **Finding 2 (stale comments)**: `answers.go` and `redeliver.go` corrected, and the same sweep caught six more (`config.go` `DefaultListen`, `web/app.js` header, `events_test.go`×2, `sources_test.go`×2). I grepped the whole tree: every remaining "single-user-login" reference describes the gated present, none the pre-login world.
- **Finding 3 (`deploy/container-config.yaml`)**: the comment now names the start refusal and the keys instead of the deleted warning, adds `trust_proxy_headers` to the left-at-defaults list with why trust-on-is-reachable, and says the stock image config is a starting point, not a running server. Values unchanged, dockerfile tests pass.
- **Finding 4 (nothing committed)**: still open, deliberately — see handoff below.

### 3. Verification I ran (nothing that writes)

`go build ./...`, `go vet ./...`, `go vet -tags routercheck ./...` — clean. `gofmt -l .` — silent (whole tree, including the untracked new files). innerHTML gate clause from `scripts/check` run by hand — passes. `go test -count=1 ./...` — all 11 packages ok, run twice, stable. `go mod tidy -diff` empty, `go mod verify` fine. `-race` genuinely unavailable here (CGO_ENABLED=0, no cc); the concurrency claim rests on `scripts/check`'s race run where a toolchain exists, same as the last two runs said. The revert experiment lived only in /tmp and is deleted. **/work is byte for byte what I was handed**: same 20 modified + 5 untracked paths, `git diff | sha256sum` = `003ac946…` identical before and after my runs, no stray binaries.

### 4. Is it written like this codebase

Yes, and closely: the package-comment-as-spec style (`internal/auth`'s header reads like `authz`'s), errors that name files and keys rather than secrets, atomic-write-and-fsync copied in the `tokens.json` idiom, tests named as assertions with the reasoning inline, and the deliberate "one answer for all failure kinds" symmetry. Test adaptation of the existing suites is minimal and honest (request helpers send the header as the page does; the header's own tests build requests by hand). No scope creep: the README size re-measurement is held in by the existing size test, and the container-config touch is this ticket's own deleted warning.

### 5. Handoff / minor notes (none blocking)

- **The commit is the one open item.** Message must: name **`golang.org/x/crypto` (bcrypt) as the second non-stdlib module after yaml** (plan requirement); note the guard ordering (XRW checked before the session, so an unauthenticated state-changing call without the header gets 403 not 401 — the criteria overlap, this is a documented reading); and say the forwarded-address normalization drops the port before trimming brackets, so the throttle keys per client, not per ephemeral port. Untracked files also escape `scripts/check`'s `git ls-files` gofmt gate until `git add` — they are gofmt-clean today.
- The prior review's "bcrypt silently truncates past 72 bytes" note is moot with x/crypto: `GenerateFromPassword` and `CompareHashAndPassword` both return `ErrPasswordTooLong` rather than truncating, so `passwd` refuses long passwords loudly. Nobody should go "fix" a silent truncation that isn't there.
- `handleLoginPage` would panic if a `Server` were assembled programmatically with a password but `Web == nil` (`loginEnabled` doesn't check `Web`); unreachable through `newMux`, which always sets `Web`. A `loginEnabled()` that also required `s.Web != nil` would close the theoretical hole.
- Cosmetic: `orc.man passwd` loads config before dispatching, so a config already carrying `auth.password` blocks `passwd` too — the refusal message names `orc.man passwd`, which the broken config can't run until the key is removed. The fix order happens to work (delete the line, then hash, then paste), but one sentence in the refusal about that order would spare a loop.

Neither of the last two is asked for by the ticket; both are notes, not work items.

---

# commit - 8f38c10f632a

## Commit + rebase: done

**Commit `2e90f73` — "Add single-user login: hashed password, cookie sessions, proxy trust"** carries the whole task's work: 20 modified paths + 5 added (`internal/auth/` ×5, `internal/server/login.go`, `internal/server/login_test.go`, `auth_login_test.go`, `web/login.html`). Nothing else was in the tree — the porcelain list matched the review's verified 20+5 exactly, with no build output or scratch files to exclude; everything listed was staged, nothing was left behind.

The commit message carries all three items the plan and the review handoff required:
- **`golang.org/x/crypto` (bcrypt) named as the second non-stdlib module after yaml** (the plan's explicit requirement).
- The **guard-ordering choice**: `X-Requested-With` checked before the session, so an unauthenticated state-changing call without the header gets 403 rather than 401 — documented as the deliberate reading where the criteria overlap.
- The **forwarded-address normalization**: `net.SplitHostPort` before bracket-trimming, on both the `X-Forwarded-For` and `Forwarded for=` paths, so the login throttle keys per client, not per ephemeral port.

### Checks before the rebase (commit `2e90f73`, tree as committed)

The project's gate is `./scripts/check` (README: `devenv shell check`): build, `go vet ./...`, `go vet -tags routercheck ./...`, innerHTML grep of `web/`, gofmt over tracked Go, `go test -race ./...`. Run per step:

- build — **OK**; `go vet ./...` — **OK**; `go vet -tags routercheck ./...` — **OK**; innerHTML gate — **OK**; `git ls-files '*.go' | xargs gofmt -l` — **clean** (first time over the new files, which were untracked before this run).
- `go test -race ./...` — **cannot execute here**: `-race requires cgo` and the container has no C toolchain (`CGO_ENABLED=0`, no `cc`/`gcc`). Same limitation every prior coder/review run reported; `scripts/check` runs the race suite in the image builder, which carries gcc.
- Plain `go test -count=1 ./...` (the merge gate's form) — **all 11 packages ok, exit 0**.

**Answer for the task's own code at its own tip: green** (everything runnable here).

### Rebase onto main

`git rebase main` → "Current branch is up to date." main was already the commit's parent (`merge-base main HEAD` = `553ac84` = main's tip), so nothing replayed and **no conflicts arose**. No remote is configured, so main could not move; verified at the end that it hadn't.

### Checks after the rebase

Same commands again: vet OK, build OK, `go test -count=1 ./...` exit 0 — **all 11 packages ok, the identical set as before** (the before/after diff differs only in timing lines).

**Diagnosis: passed before, passed after — done.** (The un-runnable `-race` step was un-runnable on both sides.)

### Final state

- `git log --oneline -3`: `2e90f73` on top of `553ac84` ("Merge branch 'deliver-choice-answers-0099577f'"), exactly **one commit above main's tip**; `git merge-base --is-ancestor main HEAD` confirms.
- Worktree clean; no rebase in progress; nothing pushed, no force, no history before this run rewritten.

### For the next agent

- The race-detector claim still rests on `scripts/check` inside the Docker builder; nothing here could exercise it either way.
- The two non-blocking review notes (`handleLoginPage` panic if assembled with `Web == nil`; `passwd` loading config before dispatch so an `auth.password`-bearing config blocks it) were left as notes, untouched — they are not this ticket's asks and nothing in the rebase touched them.
