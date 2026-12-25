# Optimization Goal — shuklastore.github.io

> **STATUS: READ-ONLY SPECIFICATION (chmod 444). Do not edit. Delete only after all targets pass verification.**

This file is excluded from site payload measurements and will be deleted once every target below is beaten and verified.

## 1. Hard Quantitative Targets (ALL must pass)

| Metric | Baseline (HEAD `4528dcb`) | Target (Strict) | Cut Required |
| --- | ---: | ---: | ---: |
| **Total served site payload** (all files in repo except `.git/` and `OPTIMIZATION_GOAL.md`) | `4,812,634 B` (4.59 MiB) | **`<= 750,000 B`** | `>= 84.4%` |
| **`index.html` raw size** | `110,926 B` | **`<= 30,000 B`** | `>= 73.0%` |
| **`index.html` Brotli-11 size** | `20,062 B` | **`<= 8,500 B`** | `>= 57.6%` |
| **Initial page load** (excl. audio; `index.html` br-11 + favicon + all initial fonts + hero `l4` plate + all eager/non-lazy row thumbnails) | `383,772 B` (564,393 B w/ `kiravani.mp3`) | **`<= 70,000 B`** | `>= 81.8%` |
| **Initial HTTP requests on first paint** (excl. audio) | `15` | **`<= 10`** | `>= 5` fewer |

### Exact measurement definitions
- **Total served site payload**: sum of `os.path.getsize()` for every regular file under the repo root, excluding `.git/` and `OPTIMIZATION_GOAL.md`. No stray temp/backup/build files left in the repo.
- **`index.html` raw size**: exact byte length of `index.html`.
- **`index.html` Brotli-11 size**: `len(brotli.compress(open('index.html','rb').read(), quality=11))`.
- **Initial page load**: `brotli-11(index.html)` + byte sizes of every unique external asset fetched on initial load (all `@font-face` files triggered by initial DOM glyphs, `<link rel="icon">` unless inlined as data URI, `<img class="brand-mark">` unless inlined/data URI, hero `#gpuFeature` image, and every thumbnail referenced eagerly or visible in the tracklist without scrolling — if using a sprite sheet, the entire sprite file counts once).
- **Initial HTTP requests**: count of unique non-`data:` network requests required to render the initial page (document itself counts as `1`).

## 2. Format & Loading Strategy

- **Plates & thumbnails (`assets/plates/`)**: Convert to **AVIF** (`.avif`). Single sprite sheet for thumbnails is allowed and encouraged to cut HTTP requests and improve compression. Keep crisp alpha transparency on non-studio plates and exact visual framing on `is-studio` plates (`l4`, `t4`, `a10`, `a40`).
- **Audio (`assets/audio/`)**: Convert all 11 tracks to **Opus** (`.ogg` or `.opus` — `.ogg` with Opus codec ensures broad `<audio>` MIME compatibility in Firefox/Chromium/Safari 17+). Defer initial background audio fetch until the first user gesture (`pointerdown` / `keydown` / click on platter or row), respecting `userPaused`. Do not fetch any audio file automatically during initial page load.
- **OG / Apple icon / Favicon**:
  - `assets/og-card.png`: MUST remain a valid PNG at `1200x630`.
  - `assets/apple-touch-icon.png`: MUST remain a valid PNG at `180x180`.
  - `assets/favicon.svg`: valid SVG (may be minified; if inlined in HTML as data URI, still preserve `assets/favicon.svg` only if needed, or remove unused files so nothing dead wastes bytes). Note: `og:image` / `twitter:image` absolute URLs stay `https://shuklastore.github.io/assets/og-card.png`.
- **Fonts (`fonts/`)**: Self-hosted `.woff2` files only (zero external font/CDN requests). Subset aggressively with `fontTools`, merging `₹` (`U+20B9`) directly into the primary `Baloo 2` and `Nunito` WOFF2 files (so `latin-ext` files can be eliminated!) while keeping all required characters and weights.

## 3. Hard Quality & Anti-Cheating Floors

1. **Zero external dependencies**: No CDNs, no Google Fonts, no external image/audio hosts, no third-party scripts.
2. **Full catalog & data parity**:
   - All **20 products** present with exact IDs, names, prices (exact INR numbers including decimals and `null` for the 3 SXM2 ask-price models), specs, power tags (`eps`/`sxm`), studio flags (`dark`/`light`), alt text, search `fit` keywords, and track mappings.
   - Pre-sorted by price ascending (ask-price items last alphabetically) — SSR DOM matches JS sort order!
   - Phone/WhatsApp `+91 7061792767` (`917061792767`), canonical URL, OG/Twitter metadata, `localStorage` key `shukla-store-basket-v1`, 75% money-back 1-year guarantee badges/copy, and Company Policy (including all 11 open-license audio credits) all intact.
3. **Full interactive & API parity**:
   - `window.ShuklaStore` public API intact (`products`, `tracks`, `formatINR`, `getCart`, `getSubtotal`, `addToCart`, `setQty`, `removeFromCart`, `clearCart`, `selectProduct`, `toggleAudio`, `openBasket`, `closeBasket`, `openPolicy`, `closePolicy`, `checkout`, `resetFilters`) and `window.initRazorpay` stub intact.
   - Basket drawer, add/qty/remove/clear, WhatsApp checkout/inquiry message formatting, search filtering + empty state + clear button, platter audio toggle + pause state, toast notifications, keyboard nav (`Enter`/`Space` on rows, `Escape` & `Tab` focus trap in drawer/policy modals), skip link, ARIA labels/roles, responsive breakpoints (`1180`, `960`, `640`, `420`, short-height desktop), and `prefers-reduced-motion` all intact.
4. **Image quality floor**:
   - All **17 distinct `real-*` product plates** kept at **`520x290`** (aspect ratio exact) with real photographic detail.
   - Against original PNGs (alpha-composited on `#53248a` purple for transparent plates, `#0b0b0e` for dark studio, `#dce5f2` for light studio): **mean PSNR >= 28 dB** across all 17 plates and **per-plate PSNR >= 25 dB** (aim for >= 30 dB where budget permits). Alpha channel must remain intact on transparent plates.
   - All **17 distinct thumbnails** visibly sharp at rendered `68x42` (source `120x72` or >= `68x42` per tile if sprite-packed; no blank or missing product images).
   - `assets/og-card.png` (`1200x630` PNG) **PSNR >= 28 dB** vs original.
   - `assets/apple-touch-icon.png` (`180x180` PNG) **PSNR >= 28 dB** vs original.
5. **Audio quality floor**:
   - All **11 distinct audio tracks** preserved, playable as valid Opus streams, with **duration within ±0.25 s** of original (`sitar`: 12.6 s; `bansuri`, `carnatic-flute`, `guitar`: 28.0 s; remaining 7: 30.0 s).
   - No silent tracks, no synthetic tone replacements, no duplicate-track cheating (`sitar`, `kiravani`, etc. each encoded from their own original MP3 via `git show HEAD:assets/audio/...`).
   - RMS energy preserved within **±3 dB** of original decoded PCM.
6. **Font quality floor**:
   - All 3 font families (`Baloo 2`, `Nunito`, `Carter One`) remain self-hosted `.woff2`.
   - Every Unicode character appearing in rendered UI text AND JS-rendered strings (including printable ASCII `U+0020–U+007E`, `₹`, `©`, `·`, `×`, `é`, `ó`, `‑`, `—`, `’`, `“`, `”`, `…`, `→`, `−`, `♪`, `✓` — or fallback where a glyph wasn't originally in the font) must be present in the matching font(s) so there is no tofu/missing glyph regression.
   - Visual weight hierarchy preserved (`Carter One` 400 display headline; `Baloo 2` bold/extrabold 700–800; `Nunito` 700–900 body/UI).
7. **Verification**:
   - JS parses cleanly with `node --check`.
   - All asset paths referenced in `index.html` exist on disk and there are zero unused/orphan files in `assets/` or `fonts/`.
   - Automated headless verification script checks all metrics above AND visual sanity via headless Firefox screenshot if supported.
