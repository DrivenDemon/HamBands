# US Ham Radio Band Plans (PWA)

A mobile-friendly, offline-capable US Amateur Radio Band Plans reference (FCC Part 97 & ARRL, including the Feb 13, 2026 60m WRC-15 update).

## Quick Deploy to GitHub Pages

1. Create a new **public** GitHub repository (e.g., `ham-band-plans`).
2. Upload `index.html`, `manifest.json`, `sw.js`, `.nojekyll`, `icon.svg`, `icon-192.png`, and `icon-512.png` to the **root** of the repository.
3. Go to **Settings → Pages**.
4. Under **Build and deployment**, set **Source** to **Deploy from a branch**, pick `main` and `/ (root)`, then click **Save**.
5. Wait ~1 minute and open `https://<your-username>.github.io/<repo-name>/` in Firefox for Android.
6. Tap **⋮ → Install** (or **Add to Home screen**). Open the app once while online so `sw.js` caches everything for offline use.
