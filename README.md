# Kona & Cane — Cafe Ordering Website

A single-page cafe site built with React (UMD) + Babel Standalone + Tailwind CDN + Framer Motion + jsPDF — no build step required.

## Pages
- `/` — Landing page: hero, auto-advancing bestseller carousel, scroll-animated menu grid
- `/categories` — Category picker (Drinks, Desserts, Fries, Nuggets, Momos, Snacks)
- `/categories/:slug` — Varieties within a category, with +/− quantity steppers
- `/cart` — Cart with quantities, removal, and bill summary
- `/checkout` — Customer details form (name, phone, address, email)
- `/order-confirmed` — Confirmation + receipt + **Download Bill (PDF)** button

## Run locally

No build step — just serve the folder over HTTP (don't open `index.html` directly as a `file://` URL).

```bash
# Option A: Python
python3 -m http.server 8000
# then open http://localhost:8000

# Option B: Node
npx serve .
```

## Tech
- React 18 + React Router 6 (UMD builds, via unpkg)
- Babel Standalone (in-browser JSX transform)
- Tailwind CSS (CDN, configured inline in `index.html`)
- Framer Motion (UMD)
- jsPDF (CDN) for the downloadable receipt

## Notes
- All cart/order state is in-memory (`React Context`) — it resets on a full page reload.
- Images are placeholder photos from Unsplash; swap the URLs in the `PRODUCTS`/`CATEGORIES` arrays in `index.html` with your own photography.
- Update business name, address, and contact details in the `Navbar`, `Footer`, and `generatePdf()` sections of `index.html`.
