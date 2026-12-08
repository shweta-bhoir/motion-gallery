# Prism — Motion Image Gallery

A filterable, animated gallery with a lightbox. Single file, no dependencies — the "images" are generated SVG gradients, so nothing to download.

## ✨ Highlights
- Masonry-style responsive grid (CSS columns)
- Staggered entrance animation for tiles
- Category filters with re-animated layout
- Hover zoom + caption reveal
- Lightbox with animated open/zoom, prev/next, and keyboard nav (← → Esc)
- Respects `prefers-reduced-motion`

**Tech:** HTML · CSS Grid/columns · Vanilla JS

## 🚀 Run locally
Open `index.html` in a browser, or `npx serve .`

## 🖼️ Using real photos
Swap the generated gradients for real images: replace each item's `svg(p)` source with an image URL (e.g. your own files in an `images/` folder), and set `data-cat` for filtering.

## ☁️ Deploy to Vercel
Static site — no config. Push to GitHub, import on Vercel, preset **Other**, deploy.

---
Demo by Shweta Bhoir.
