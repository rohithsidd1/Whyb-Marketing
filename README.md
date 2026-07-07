# whyb — marketing / product prototype

A single-page, animated product prototype for **whyb** — the in-the-moment social layer for real places (pubs, cafés, parks). Scan a QR at your table, drop into the live room, and connect: **wave**, **knock**, or **merge**.

**Live idea:** you're already in the same room — whyb just sparks the first hello, then gets out of the way.

## What's in here

- **`index.html`** — the whole prototype. One self-contained file: brand fonts (Climate Crisis + Bricolage Grotesque), all icons, and animations are embedded. No build step, no dependencies, works offline.

## Deploy on Netlify (no build needed)

**Option A — drag & drop:** go to [app.netlify.com/drop](https://app.netlify.com/drop) and drop `index.html`.

**Option B — connect this repo:**
1. Netlify → **Add new site → Import an existing project → GitHub** → pick `Whyb-Marketing`.
2. **Build command:** *(leave empty)*
3. **Publish directory:** `/` (root)
4. Deploy. Every push to `main` auto-publishes.

## Local preview

Just open `index.html` in any browser (double-click), or:

```bash
python3 -m http.server 8000
# then visit http://localhost:8000
```

## Notes

- Fully responsive — the process timeline is horizontal on desktop, vertical on mobile.
- Light/dark-agnostic: the design commits to one bold brand world (acid green + vampire black).
- Everything is inline (fonts as base64, icons as inline SVG) so it renders identically on any device with zero external requests.
