# ATTIRE v1 — personal wardrobe web app

## Install on iPhone (GitHub Pages)
1. Create an empty public GitHub repository named `attire-web`. Do not put personal photos in the repository.
2. Extract this ZIP in Files. Upload `index.html`, `manifest.webmanifest`, `sw.js`, `icon-192.png`, and `icon-512.png` to the repository root (Add file → Upload files → Commit changes).
3. In repository Settings → Pages, choose Deploy from a branch → main → /(root) → Save.
4. Once GitHub shows the deployed site URL, open it in Safari, use Share → Add to Home Screen. Use that same installed app for your wardrobe.
5. Add a few photos: at least a top, bottoms and footwear. Confirm the labels, then generate a look.

## Data and costs
- IndexedDB stores compressed photos, labels, history and feedback locally. Export regular JSON backups through Settings; they include your photos. Restore replaces current app data after confirmation. Clearing website data or switching device/origin can remove access. No account or cloud sync.
- Transformers.js 3.8.1 loads CLIP from Hugging Face on first use. Inference is local. Model downloads may be large; use Wi-Fi. Category and colour predictions are approximate. Turn off recognition or edit manually if the device cannot run it.
- Open-Meteo provides current temperature and precipitation after you enter/select a city. Personal non-commercial API usage is free. Current conditions are not a full-day forecast. No GPS requested.
- Outfit recommendations use heuristic scoring of garment type, colour, style, occasion, weather and feedback. Not a generative LLM or virtual try-on. History stores garment references, so a removed garment's picture will no longer appear in old looks.
- Shopping suggestions are wardrobe gaps with optional external shopping-search links, not live prices or product feeds.
- The app shell has an offline service worker; weather and first-time model downloads need internet.

## Test status
JavaScript syntax and outfit scoring tested in Node. Full browser navigation was blocked by the test environment. iPhone storage, recognition downloads, external weather requests, and offline installation still require device testing. Do not rely on the app as the sole copy of valuable photos.