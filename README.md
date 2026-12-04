# A&M Clothing – ThriftStyle (MVP)

Online secondhand clothing shop for students. Three files, no build step: `index.html`, `style.css`, `script.js`.

## Features
- Shop with search and filters (category, size, condition, new arrivals), condition notes, item photos
- Cart, 10% bundle discount for 3+ items, pickup or delivery checkout
- GCash payment with QR code and payment screenshot upload
- Accounts: sign up, log in, Gmail demo sign-in, profile with photo and address
- Order tracking with progress steps, history and rider note
- Seller area (shop code required): inspect and list stock, mark damaged items, supplier defect warning, capital and expenses, order status updates
- Settings: light/dark theme, accent color, banner style, GCash details
- Mobile-friendly layout

## Run
Keep all three files in the same folder, then open `index.html` in a browser, or publish with GitHub Pages
(Settings > Pages > Deploy from a branch > `main` / root).

## Notes
- Data is saved in the browser (localStorage) only. This is a prototype; a real launch needs a backend.
- Gmail sign-in is a demo: it checks the address format and does not contact Google.
- Demo seller shop code: `AM2026` (change `SELLER_CODE` in `script.js`).

## Team
Manager/Coordinator · Marketing & Sales · Inventory & Delivery
