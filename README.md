# Liam Montgomery — Portfolio (self-contained)

Single-page portfolio site with all images, PDFs, and the resume bundled locally under `assets/`. The only external dependency is Google Fonts (Lora + Inter) loaded via CDN link — swap to woff2 downloads if you want it air-gapped.

## Deploy to Render (Static Site)

1. Push this folder to a new GitHub repo, or upload it directly via Render's drag-and-drop.
2. In Render: **New → Static Site**.
3. Point it at the repo (or the uploaded folder).
4. Fill in:
   - **Build Command:** *(leave blank)*
   - **Publish Directory:** `.`
5. Click **Create Static Site**. Render gives you a free `*.onrender.com` subdomain. Add a custom domain from the site's Settings tab if you want.

## Updating

Edit `index.html` locally (or any file in `assets/`), push to the repo or re-upload, and Render redeploys automatically.

## What's included

- `index.html` — the portfolio (36 KB)
- `assets/` — 28 files (~108 MB total)
  - 13 map images (hero + Portland series + crops for project cards)
  - 7 writing sample PDFs
  - 1 Las Colinas case document PDF
  - 1 Indian Creek compiled portfolio PDF (~37 MB — the largest asset)
  - 9 Indian Creek book-spread JPGs (cover + 8 spreads)
  - 1 Liam_Montgomery_Resume.pdf

## Notes

- Google Fonts: the HTML still loads `fonts.googleapis.com/css2?family=Lora:...&family=Inter:...`. This is a reliable public CDN; no action needed unless you want fully offline-capable fonts.
- External links to arcg.is (Medellín Story Map), sites.google.com (Denver project), and linkedin.com (Liam's profile) stay as-is — those are destinations, not assets.
