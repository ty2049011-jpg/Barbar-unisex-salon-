# BARBER UNISEX SALON – Website

Static front-end website (HTML, CSS, JS). No build step needed.

## Run locally
Open `index.html` in a browser, or run `python3 -m http.server` in this folder.

## Structure
- `index.html` – the whole site (sections, styles, scripts)
- `assets/images/` – salon photos (interior, haircut, styling, bridal, team)

## Edit content
- Services: edit the `S` object near the bottom of `index.html`.
- Photos: replace files in `assets/images/` (keep the same names).
- Contact details: search for `9680952469` and the address text.

## Booking
The form validates inputs and opens a pre-filled WhatsApp message to +91 9680952469, marked "pending approval". Bookings are not saved to a database.

## Not included
Admin dashboard, database (Supabase), admin login and appointment approval. These need a backend and are not part of this repo yet.

## Deploy
Upload the folder to any static host (Netlify, Vercel, GitHub Pages, Cloudflare Pages).
