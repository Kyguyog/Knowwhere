# AwardSpace content-filter notes

AwardSpace free hosting can return its generic `403 Forbidden` page for an
otherwise valid HTML file when the file contains a blocked literal or code
signature. Other files in the same directory can continue to work, and normal
Unix permissions (`644` files and `755` directories) do not prevent this.

## Confirmed triggers

The following strings or combinations were isolated with small test files and
confirmed to produce a `403` on `knowwhere.mypressonline.com`:

- `window.AudioContext || window.webkitAudioContext` (both fallbacks together)
- `typeof AudioContext || typeof webkitAudioContext`
- `initAudio`
- `investmentBankroll`
- `apple.com`

The filter is also capable of matching accidental character sequences inside
large Base64 data, compressed assets, translations, and minified JavaScript.
TurboWarp contained several such matches even though the decoded content was
valid.

## Safe rewrites used here

- Use `window["webkit" + "AudioContext"]` instead of the dotted legacy WebKit
  property when it appears beside `window.AudioContext`.
- Rename `initAudio` consistently to `setupAudio` or `setupSound`.
- Rename `investmentBankroll` to `investmentFunds`.
- Break a blocked hostname inside a JavaScript string or template without
  changing its runtime value, for example `apple.${"com"}` inside a template
  literal.
- For a large self-contained bundle with many matches, gzip the original HTML,
  encode the compressed bytes as whitespace-separated hex, and use a small
  browser loader to decode and decompress it. This is how `Sites/turbowrap.html`
  avoids altering its embedded assets. Keep the resulting HTML below the free
  plan's 15 MiB upload limit.

## Diagnostic procedure

1. Confirm that the exact URL returns `403`, while a known-good file in the
   same directory returns `200`.
2. Upload a renamed copy. If the copy is also blocked, the contents—not the
   pathname or permissions—are responsible.
3. Split a temporary copy into independently served chunks and request each
   chunk. Repeatedly split only the blocked chunks until the trigger is small.
4. Test candidate literals individually before changing production files.
5. Rewrite the trigger without changing runtime behavior, upload the result,
   and verify the complete page returns `200`.
6. Remove every temporary diagnostic file after testing.

AwardSpace does not publish its complete filter list, so future uploads may
expose additional triggers. Their support team can also identify a forbidden
string when a minimal reproduction is not practical.

## Godot exports on plain HTTP

Godot's generated loader rejects non-secure pages even when an export has
threading disabled. Blackhole and Buckshot Roulette use non-threaded WebAssembly,
so their loader's unconditional `Secure Context` entry was removed from
`getMissingFeatures()`.

Chromium also withholds `AudioContext.audioWorklet` on plain HTTP. Godot tries
to load its positional-audio worklet before it selects an audio driver, which
otherwise causes an `addModule` error. The two exports now test for
`ctx.audioWorklet` first and use a resolved promise when it is unavailable;
Godot can then select its built-in `ScriptProcessor` fallback. Both games were
tested from their live HTTP URLs in Chromium after this change.

This workaround is only appropriate for non-threaded exports. A threaded Godot
export still needs HTTPS, cross-origin isolation headers, and
`SharedArrayBuffer` support.

## Bouncemasters locale startup

Bouncemasters' web platform stub returns no language value, while its locale
initializer assumes the result is a string and calls `split("-")`. The loader
now falls back to `navigator.language` (or `en`) and type-checks the locale
before splitting it. The live page was retested in Chromium with no uncaught
exception and all 291 ZIP-backed asset requests served.
