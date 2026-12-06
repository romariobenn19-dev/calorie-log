# Island Calorie Log

Calorie, fasting, portion and calisthenics tracker (Bajan + Guyanese foods). One static page, no backend. Your data stays on your phone.

## Put it on GitHub Pages
1. On github.com, create a public repo named `calorie-log`.
2. **Add file → Upload files**, then drop in every file in this folder: index.html, sw.js, manifest.webmanifest, icon-192.png and icon-512.png. Commit.
3. **Settings → Pages**: Source = *Deploy from a branch*, branch `main`, folder `/ (root)`. Save.
4. After a minute or two, open `https://<your-username>.github.io/calorie-log/` in Chrome on your phone, then tap **⋮ → Install app** (on iPhone in Safari: **Share → Add to Home Screen**).

## Move your existing data
Old version: Progress → **Copy backup**. New version: Progress → **Restore backup**, then paste.

## After changing anything
Bump `CACHE` in `sw.js` (`icl-v2` → `icl-v3`) so phones pick up the new version.

## Third-party code in `lib/`
Loaded only when you scan a food, and served from this site (no outside CDN):
- Tesseract.js 5 and its English data: reads nutrition labels on the phone (Apache-2.0).
- barcode-detector and zxing-wasm: reads barcodes where the phone has no built-in reader (MIT / Apache-2.0).

Barcode lookups go to Open Food Facts (world.openfoodfacts.org); only the barcode number is sent.
