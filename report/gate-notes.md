# AMIR TV gate worker - how to change it safely

Script: Cloudflare Worker `amirtv-gate`, account from /tmp/acct.txt, token from the vault
entry `cloudflare-api-token-677521`. Deploy = PUT multipart to
`/accounts/<acct>/workers/scripts/amirtv-gate` with metadata (main_module worker.js,
kv binding GATE = c9c21c4a73cd4f1eb74f445c1c8847ca).

## Rule 1: insert before an anchor, never replace a range

The worker source fetched with GET is a **multipart** body; strip the part headers before
editing (find the part with name="worker.js", take everything after the blank line).

To add a route, insert text immediately before a stable anchor line and assert the anchor
exists first:

    anchor = '    if (u.pathname.startsWith("/i/img/")) return artwork(request, u, ctx);'
    assert anchor in src
    src = src.replace(anchor, new_route + anchor, 1)

**Never** splice with `src[:i] + block + src[j:]` between two route markers. On 2026-12-13
that deleted the /tmdb/ route (inserted earlier between the same two markers) and every
TMDB call started returning the 13-byte "AMIR TV gate" body. The app showed cast names with
no photos and the person screen was empty.

## Rule 2: verify the routes you did not touch

After every deploy, re-check, in this order:
- `/tmdb/movie/550/credits` -> 200 application/json, ~71,472 bytes
- `/i/x/image.tmdb.org/t/p/w185/<path>.jpg` -> 200 image/jpeg
- `/p/BEIN_SPORTS_1.m3u8` -> live segment
- `/share/share-film.html` -> 200 text/html

## Routes and their cache policy

- `/i/x/<host>/<path>` - image proxy. Allowed hosts only: image.tmdb.org, smart-demo.cyou,
  103.205.17.76. TMDB sends `public, max-age=31536000, immutable`; poster hosts send
  `public, max-age=86400` because we repaint artwork at the same path. Edge cache
  (`caches.default`) follows the same header. Bump the cache key namespace (currently
  `i/x2/`) if a policy change must take effect immediately.
- `/tmdb/<path>?<query>` - TMDB API proxy, forwards the query string, injects the app key
  when `api_key` is absent, passes TMDB's status and content type through.
- `/share/<name>.html` - serves `report/<name>.html` from the repo as text/html (preview).
- `/p/<file>.m3u8`, `/a/`, `/s/`, `/r/`, `/marks/` - unchanged stream and artwork routes.

## KV

Writes are capped daily (error 10048). New mappings go in the in-worker `FALLBACK` map and
need a redeploy. Merge into the map read from the live source; never rebuild it from an old
copy, or the previously deployed entries are lost.

## Rule 3: never inline wasm into a Worker as base64

Cloudflare Workers refuse to compile wasm from bytes. `WebAssembly.instantiate(bytes)` throws
"Wasm code generation disallowed by embedder", so a base64 blob in the source fails at runtime
(2026-12-13: the OG card renderer deployed fine and then answered 500 on every request).
Upload the `.wasm` as its own module part in the multipart deploy
(`Content-Type: application/wasm`) and `import wasmModule from "./resvg.wasm"`, then pass that
module to `initWasm(wasmModule)`. Live example: worker `amirtv-og`, source in /tmp/ogwork,
deploy script /tmp/ogwork/deploy2.py.

## Known dependency: channel logos still come from surge.sh

The three static share pages resolve all their artwork through the gate (film poster via /i/x/,
channel logo via /og/, match card from the amirtv-og worker). The dynamic per-channel page
`/w/channel/<name>` still takes its logo from the library entry's `img` field, and most of those
point at amirtv.surge.sh/img/v7/channels/*.png. Not a live risk while the site stays put; if the
site ever moves or its public dir is rebuilt without those files, channel previews lose their
picture. The fix is to mirror the logos into the repo and serve them from /og/.

## Share cards: one renderer, two workers

`amirtv-og` draws every share image. Two routes:

- `/m?home=&away=&comp=&time=&hs=&as=&minute=&homeCrest=&awayCrest=` - the match card.
  Home sits on the right (RTL), score prints `as : hs` so the numbers line up under the
  crests, crests ride on a plate of #2f2f36 -> #1c1c21 with a gold ring at 0.55.
- `/c?k=film|series|channel|player|generic&t=<title>&m=<meta line>&b=<badge>&i=<image url>` -
  every other card. `k` only chooses the artwork box: square for a channel logo, 2:3 for a
  poster or a person's photo, centred brand card for `generic`.

The gate builds those URLs and puts them in `og:image`; it never renders an image itself.
`amirtv-gate` routes: `/i?t=<vod|series|live|channel|player|match>&id=&n=` for every link the
app emits, and `/m?id=&hn=&an=&hs=&as=&st=&dt=&lg=` for matches, using the app's own
parameter names. Any t the gate does not recognise, or a known t with no id, returns a
branded `generic` card with a 200 - never a 404, never a blank.

### Fonts inside the renderer

resvg-wasm 2.6 has no per-glyph fallback and drops a whole text element when it meets two
`<tspan>`s in some orders. So every string is split into script runs (`richText` in
/tmp/ogwork/cards.mjs): an Arabic run rendered with Noto Sans Arabic, a Latin run with
Ubuntu, each with `textLength` set from a width estimate so the runs cannot overlap. Keep
Arabic lines to characters the Arabic font actually has - `·`, `(` and `)` come out as
boxes; use `،` instead.

### Team names on a match card

Resolution order, and it must stay this order:

1. `TEAMS` - the app's own map, 792 entries, lifted from the APK's `assets/assets/teams_ar.json`.
   The app is the authority; do not override an entry it already has.
2. `SUPP` - our supplementary map, 85 entries, for teams the app's map misses. Built on
   2026-12-13 by pulling every team playing that day across ESPN's soccer scoreboards and
   checking which ones the app's map could not resolve. Covers Wellington Phoenix, the
   A-League, the Scandinavian, Dutch, Belgian, Turkish, Portuguese, Greek and South American
   clubs, plus Atlético Madrid and Wolves. Written by hand, in Arabic; extend it the same way
   when a team turns up English on a card.
3. The raw ESPN name, in English. Should be rare. Never machine-transliterate.

Both maps are embedded in the worker source (`const TEAMS`, `const SUPP`), so a change is a
redeploy. Keys are lowercased, punctuation stripped, accents folded and club suffixes
(fc, afc, cf, sc, ac, club, cd, ud, sv, bk, if, ff, fk, nk, kk, sk, ii, b) dropped, then the
longest prefix is tried - `Western Sydney Wanderers FC` finds `western sydney wanderers`.

The accent bug worth remembering: `arTeam` used to compare without folding accents, so
`Atlético Madrid` and `Vitória de Guimarães` missed entries that were already in the app's
map. Fold with `s.normalize("NFD").replace(/[\u0300-\u036f]/g, "")` before comparing.

### League line on a match card

`lg` from the link wins. Otherwise the fixtures feed
(`https://amirtv.surge.sh/bc/fixtures.json`) is matched on the two team names for its Arabic
league name. Failing both, ESPN's English league name is used. A hand-typed `/m` link with no
`lg` can therefore read English; links from the app always carry it.

### Player cards (t=player)

The id in the link is a TMDB person id, and the badge is always `لاعب` - t=player is only
emitted by the app's footballer bio screen.

Resolution, in this order:

1. `/person/<id>?language=ar`. If it answers with an id, that is the identity, photo or no photo.
2. Only when that 404s (2026-12-13: Haaland's link carried 253989, which TMDB no longer has;
   the real id is 2910734) - one `/search/person?query=<n>` and accept a hit only if its
   `name` or `original_name` matches the link's `n` exactly after folding. No fuzzy hits.
3. Otherwise the initials of the name, in gold, on the crest plate. Never an empty frame and
   never a same-named stranger's photo: an id that resolves is the identity, so the search is
   not allowed to fill in a missing photo for a live id (Salah's TMDB entry has none).

### Player names: where the Arabic comes from

There is no player list in the app's assets, in the library (the `players`, `player_names`
and `players_ar` nodes are all null) or in the fixtures feed. What the app does, in
`PlayerBioActivity`, is search en.wikipedia for the player, take that page's Arabic
langlink, fetch ar.wikipedia for the extract and store the Arabic page title as `nameAr`.
Its last resort is Google Translate (`Tr.t`).

So the authoritative source is the Arabic Wikipedia article title, and `PLAYERS` in the
worker is built from exactly that: 100 players, each name taken from the en.wikipedia page's
`lllang=ar` langlink, with a trailing parenthetical (توضيح, "لاعب كرة قدم") stripped. Two
entries are hand-corrected: Ahmed Sayed Zizo and Mahmoud Hassan (Trezeguet).

Resolution order for a player card:

1. `PLAYERS[norm(name from the link)]`
2. TMDB's Arabic name for the person (`/person/<id>?language=ar`, then `/translations`)
3. the `n` parameter, when it is already Arabic
4. the English name

The badge is always `لاعب`.

Photo order: TMDB's `profile_path` first. When TMDB has no photo for the person, the worker
asks en.wikipedia for the lead image of the article with that exact name
(`action=query&titles=<name>&prop=pageimages`, `redirects=1`, 640px). Only the article that
matches the name exactly is used, never a search hit; a missing page or a disambiguation page
is ignored. That image is served straight from Wikimedia (the OG worker allows
`upload.wikimedia.org` and `thumb.wikimedia.org`).

Initials on the crest plate are the last resort, for a player with neither a TMDB nor a
Wikipedia image. Arabic initials are joined with a space so the letters do not connect into
one word.

### Admin panel: the المكتبة tab

The panel worker (`amirtv-admin`) now has a library tab that edits the file the app reads,
`amirTv/content/channels/groups.json`, in place. Its client script is served from `/lib.js`
and adds the tab at runtime, so the panel's own page string stays untouched apart from one
script tag.

What it does: search across all folders, filter by folder, rename a channel, edit its link,
add or remove a server entry, add a channel to a folder, delete a channel. Every write is
one read-modify-write of the whole array, guarded by Firebase's ETag: the panel loads the
file with `X-Firebase-ETag: true`, remembers the ETag, and sends it back as `if-match` on the
PUT. If anything else changed the file in between, Firebase answers 412 and the panel refuses
the save and tells him to reload. A save only rewrites the channel it touched; every other
field and every other channel keeps its exact value and key order.

Rules the tab enforces: a channel link and every server link must end in `.m3u8`; a new
channel copies the key shape of the folder's first channel so the app sees the same fields
it expects (`epgId`, `tvgId`, `group`, `img`, `pin`, `servers`); delete needs two taps.

Also fixed: the logo tab was reading `amirTv/groups.json`, an old copy with 54 folders, while
the app reads `content/channels` with 56. It now reads the same file the app does.

The database itself still accepts anonymous writes. That was left alone on purpose; the ETag
check is what protects the panel from clobbering a change made elsewhere.

#### How fast a panel change reaches the app

The app treats `content/channels` as gated: `Api.fetch` builds no disk cache file for it, and the
request sets `Cache-Control: no-cache` with `setUseCaches(false)`. The only cache is the in-process
`Api.MEM` map, and `Api.get(path, force, cb)` returns the memory copy only when `force` is false.

Pull-to-refresh calls `doRefresh`, which clears `Api.MEM` and recreates the activity, so every screen
re-fetches from Firebase. A cold start does the same because the map is empty. Switching tabs without
a pull can still serve the memory copy, so a change may not appear until he pulls or restarts.

The fetch itself is one GET of the 348 KB file straight from Firebase, measured at 0.20-0.22 s, and the
app waits 350 ms before it recreates the screen. In practice the new channel is on screen one to three
seconds after the pull.

### Admin panel: writing to the library as its owner

The panel used to write to Firebase with no credential. It now signs in as the owner and sends the
resulting ID token on every read and write.

- Secrets: `FB_EMAIL`, `FB_PASS`, `FB_KEY` (the project's web API key). Missing any of them and a save
  is refused with a plain message; the panel never falls back to an anonymous write.
- Sign-in is `accounts:signInWithPassword`, the token is cached in the PANEL KV namespace with its
  expiry, and a cached token with more than five minutes left is reused without a call.
- Inside the last five minutes the worker refreshes with `securetoken.googleapis.com` using the stored
  refresh token, and only signs in again if that fails.
- If Firebase answers 401 or 403 to a read or a write, the worker forces a fresh token and retries the
  same request once. A second refusal is reported as a permissions error, not a success.
- The token goes on the URL as `?auth=<idToken>`; the ETag/if-match check still runs, so a concurrent
  change is still refused with 412.

Tested against the Realtime Database emulator with a ruleset of this shape:

```json
{"rules":{"amirTv":{"content":{"channels":{
  ".read":"auth != null",
  ".write":"auth != null && auth.uid === 'owner-uid'"}}}}}
```

Results: owner token 200; no credential 401; a different uid 401; a plain uid string 401. Through the
panel code: load and rename succeed and land in the emulator, a second call reuses the cached token, a
missing secret and a wrong password both come back as clear errors with nothing written, an expired
token refreshes, and a token the server rejects is replaced and the request retried once.

Two things to remember:
- An upload replaces every binding on the script, so secrets disappear unless they are re-applied.
  `deploy_admin.py` now checks for them and re-applies from `/tmp/adm/secrets.json` when it can, and
  warns loudly when it cannot.
- The logo tab reads the same file with the same token, and falls back to an anonymous read only when
  there is no credential at all, so it keeps working before the rules are published.

### Link storage moved off KV onto Firebase

Workers KV has a daily write cap and we hit it, which left the panel's upload tab dead for the rest of
the day. Link records now live in the user's own database:

- `amirTv/gate/links/<id>` holds one gate record per link: `u` upstream, `ua` user agent, `k` channel
  key, plus the optional `h`, `m`, `d`, `cy`, `hr` and an `exp` in milliseconds.
- `amirTv/gate/panel.json` holds the panel's own link list, the same array it used to keep in KV.
- The panel writes both. The gate reads `gate/links/<id>` when a KV row is missing.

Resolution order inside the gate's `chan()`: in-memory cache, then KV `c:<id>` (the legacy rows, kept so
every link already shared keeps working), then Firebase, then the script's FALLBACK table. Records from
Firebase are cached in memory for 60 seconds, KV rows for 10. `exp` is honoured, so a link with a past
expiry answers 404.

The public URL shapes are unchanged: `/s/<id>/<slug>.m3u8` for a protected link and `/p/<name>.m3u8` for
the plain redirects. Existing KV rows still resolve and are never rewritten.

Tested on the emulator with the reviewed ruleset: a link that exists only in Firebase resolves and gets
rewritten to gate tokens, a legacy KV link resolves the same way, an expired record answers 404, an
unknown id answers 404, and the user agent from the record reaches the upstream in both cases.

The ruleset needs one addition before it is published, or panel saves to the new nodes are refused:

```json
"amirTv": {
  "gate": {
    "links": { "$id": { ".write": "auth != null && auth.uid === 'AMIR_UID'" } },
    "panel": { ".write": "auth != null && auth.uid === 'AMIR_UID'" }
  }
}
```

If Firebase is unreachable, links that still have a KV row keep resolving and anything already cached
keeps playing for up to a minute; links created after this change answer 404 until it is back.

### The reviewed database ruleset (`report/database.rules.json`)

This file is the reviewed Realtime Database ruleset. It was checked against the emulator (110 checks in
review, and the two suites in this repo run against it too) and it has **not** been deployed. His decision
on 13 Dec was "not now", so nothing about it is live: the database still accepts anonymous writes.

What it does when it is applied: every write in the database needs a signed-in user whose uid matches the
one named at the top, with narrow exceptions for the counters, comments and stats the app itself writes.
Reads stay public under `amirTv`, which is what the app needs, and the `gate` node gives the panel write
access to the link records.

Order it must be applied in, because the panel starts refusing saves the moment the rules land:

1. Create his Firebase Auth user in the console (email and password), and note its uid.
2. Replace `AMIR_UID` in the file with that uid, in all three places.
3. Set `FB_EMAIL`, `FB_PASS` and `FB_KEY` as secrets on the `amirtv-admin` worker and confirm a save
   works (the library tab shows "الحفظ ببيانات الدخول" when the credential is being used).
4. Only then paste the ruleset into the database rules editor and publish.

Doing 4 before 3 leaves the panel unable to save and, if the uid is wrong, unable to save even with a
token. Doing 1 to 3 first costs nothing: the panel simply keeps using the credential once it exists.

## Where a link's upstream lives, and why a swap keeps the same URL

A protected link has three possible homes for its record, and the gate reads them in this order:

1. **Firebase** `amirTv/gate/links/<id>`, the sealed record. This is the source of truth, because it is
   what the panel writes every time a link is created or edited.
2. **KV** `c:<id>`, the older seed rows. Kept as a fallback for links whose record predates the panel
   store or has never been edited since.
3. **The script-carried `FALLBACK` table**, for the one link that could not be put anywhere else while
   the KV write cap was exhausted.

The order matters. The public URL is `/s/<id>/<slug>.m3u8`, and the gate looks a link up by the `<id>`
alone; the slug in the middle is ignored, so renaming a channel never breaks a URL that has already
been handed out. Because the record is keyed by that id and the panel's edit form rewrites it in place
(same id, same channel key, new upstream), pointing a channel at a different server keeps the exact
same public link and the same segment tokens. Nothing has to be redistributed.

That only holds while Firebase is read first. With KV read first, a link that had a KV row kept serving
the old upstream after an edit: the panel wrote the new record, the gate never looked at it, and the
change looked like it had been ignored. Firebase is therefore read first, and KV only when there is no
record. Verified on a live link whose KV row still pointed at its original server: the swap was visible
through the unchanged `/s/` URL within one cache window, and reverting it put the link back.

The record cache inside the worker holds a resolved link for up to 60 seconds, so an edit can take up to
a minute to appear, and the same minute to disappear when it is reverted.

An edit is refused, with the panel's own error message, when the new upstream cannot be read from
Cloudflare at all. The existing link is left untouched in that case, which is the safe way round: a
channel can be re-pointed only at a server the gate can actually reach.

## Sealing the records

`amirTv` is a world-readable tree, so every record the panel and the gate keep there is sealed with
AES-GCM under `GATE_KEY` before it is written, and stored as `{"e": "<base64>"}`. That covers the link
records, the panel index, the gate's settings row and the playlist mirror. The key is a 32-byte secret
set on both workers; it never appears in the repository, in a page, or in a log.

Why it exists: without it, anyone who knows the database URL could read every upstream address the app
is built on, and the panel would be handing out its own inventory. It is not a substitute for the
database rules, and it does not make the tree private: it means the parked ruleset is no longer the only
thing standing between a stranger and his upstreams. A sealed record is still world-readable as
ciphertext, so anyone holding the key can open it; rotating the key means rewriting every record.

### Editing a live link

The edit form on a link exposes the source itself: the field takes either a channel number plus a
server, or a full upstream URL, and the User-Agent field beside it overrides whatever the panel would
have detected. Saving rewrites the same record: same id, same channel key, so the `/s/` URL and every
segment token a player already holds keep working. The panel keeps the slug it had, so even the cosmetic
middle of the URL stays put when only the source changes.

A typed User-Agent wins over the one detected during the check, and is stored with the link, so the gate
sends it upstream on every playlist and segment request. Clearing the field goes back to the detected
one rather than sending nothing.

Checked end to end on a live link, through the panel itself: its source was pointed at a different
working stream, the unchanged `/s/` URL served the new stream within ten seconds, the record and the
panel entry both showed the new source and the typed User-Agent, and pointing it back restored the
original playlist byte for byte.
