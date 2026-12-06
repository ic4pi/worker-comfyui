# CapiCapi

Static site. Everything lives in `public/`.

- Your photo: drop a transparent cut-out PNG at `public/assets/capi.png`. It replaces the mugshot placeholder automatically.
- Booking email: `CONFIG.bookingEmail` in `public/index.html` (Therealcapicapi@gmail.com).
- Deploy: Cloudflare Workers (`npx wrangler deploy`) or Vercel (output dir `public`).
