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

## Rule 2: never inline wasm into a Worker as base64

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
