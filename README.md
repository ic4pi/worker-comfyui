# CapiCapi

Static site. Everything lives in `public/`.

- Your photo: drop a transparent cut-out PNG at `public/assets/capi.png`. It replaces the mugshot placeholder automatically.
- Booking email: edit `CONFIG.bookingEmail` at the top of the script in `public/index.html`.
- Deploy: Cloudflare Workers (`npx wrangler deploy`) or Vercel (output dir `public`).
