# CLC Nails: demo site

Demo website concept for **CLC Nails**, 4861 Williams Dr, Georgetown, TX 78633 · (512) 284-3593 · 4.4★ (50) · Mon–Fri 9–6, Sat 9–5.

Plain HTML, CSS and JS, no build step. Preview with `python3 -m http.server` and open http://localhost:8000.

## Built in
- **Motion:** staggered scroll reveals and count-up numbers, all off under `prefers-reduced-motion`.
- **Accessibility:** semantic landmarks, skip link, keyboard menu (Escape closes), labelled forms with inline errors, AA contrast. axe-core scan: 0 violations.
- **Security:** strict Content-Security-Policy (no inline script/style, no third-party hosts), self-hosted fonts, headers in `_headers` (Netlify/Cloudflare) and `vercel.json`. Forms have a honeypot and client-side checks and send nothing (demo). Wire to a real endpoint and validate on the server before launch.

## Pain points it answers
- Booking only through a Fresha marketplace page that lists rival salons beside them: their own **booking request** form.
- Reviews keep saying 'calm', 'clean', 'quiet': the whole look and copy lean on that.
- Some 1-star reviews come from walk-ins being turned away: the site sets expectations (appointments first, walk-ins when a tech is free).
- No price list anywhere: a menu layout ready for prices.

## Look
Gloock + Albert Sans. Blush, deep teal and plum chrome, arched photo frames, spinning badge.

## To confirm (marked * on the site)
- All prices (shown as 'call').
- Kayla as owner/manager (reviews call her the manager and 'her new shop').
- Address: Google says 4861 Williams Dr but the storefront photo shows 4841 (suites 101/103).
