# Cybespoke — Studio Website

A static website for **Cybespoke**, a Belfast studio selling AI custom software (local model setup and harnesses), security (AI security, pen tests,
hardening, compliance) — with development & SEO as a side service.
Plain HTML, CSS and a little JavaScript. No build step, no server code. Hosted on **Cloudflare Pages**.

## Pages

| URL | File |
| --- | --- |
| `/` | `index.html` |
| `/start` (contact form) | `start.html` |
| `/services/custom-ai`, `/services/security`, `/services/build-grow` | `services/*.html` (3 service pages) |
| `/about` | `about.html` |
| `/privacy`, `/cookies`, `/terms`, `/accessibility` | legal pages |
| `/pamphlet` | `pamphlet.html` — A4 flyer used for `cybespoke-pamphlet.pdf` (not linked from the site) |
| any unknown URL | `404.html` |

Cloudflare Pages serves `about.html` at `/about` (clean URLs) automatically.

## Design

- The first static design (May 2026, "magpie" teal → blue → violet), dark only, with the ring logo
  (drawn in CSS; icons in `assets/favicon.svg`, `favicon-32.png`, `apple-touch-icon.png`).
- `assets/css/global.css` on every page, plus `assets/css/style.css` for the home and about pages.
  Space Grotesk for headings, Inter for text, JetBrains Mono for labels.
- Scripts: `assets/js/global.js` on every page (fade-in on scroll, cursor glow, nav on scroll, phone menu,
  card tilt, footer year, WhatsApp button).
- Each service page has its own look in a `<style>` block at the top of the file:
  - `custom-ai.html` — pink/violet, moving "neural" dots and a typing answer card.
  - `security.html` — cyan code look with a terminal window.
  - `build-grow.html` — purple app phones, then a lime Google section with an example search result.
- The terminal, phones and search result are example pictures, not real data.
- The contact form on `/start` sends email with EmailJS straight from the browser.

## Editing

The header and footer are copied into every page. To change a menu or footer link, change it in **every** `.html`
file (search and replace across the project works well).

## Run locally

```bash
npx wrangler pages dev .
```

This copies Cloudflare's behaviour (clean URLs, `_redirects`, `_headers`, `404.html`).
A plain `python3 -m http.server 8000` also works, but then use the full file names (e.g. `/about.html`).

## Deploy to Cloudflare Pages

1. Cloudflare dashboard → **Workers & Pages** → **Create** → **Pages** → **Connect to Git** → pick this repo.
2. Build settings: **Framework preset:** None · **Build command:** *(leave empty)* · **Build output directory:** `/`
3. Save and deploy. Every push to the production branch publishes the site.
4. **Custom domains** → add `cybespoke.co.uk` (and `www`).

Cloudflare config files in this repo:

- `_redirects` — sends old links (e.g. `/index.php`, or the old 10 service pages like `/services/crm`) to the current pages with a 301.
- `_headers` — security headers and cache rules.
