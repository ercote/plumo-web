# plumo.club

The website for Plumo, an iPhone app: what it is, support and privacy, in English and French. The App Store
links to it. Plain HTML served by GitHub Pages, behind Cloudflare; no scripts, no build step.

| Page | English | French |
|---|---|---|
| Home and support | `/` | `/fr/` |
| Privacy | `/privacy/` | `/fr/confidentialite/` |

Change both languages together, and the date on the privacy pages when they change. After changing
`assets/site.css`, raise the `?v=` number in every page so Cloudflare serves the new one.

`hello@plumo.club` is forwarded by Cloudflare Email Routing. The wordmark font is Lilita One (SIL Open Font
License, `assets/LilitaOne-OFL.txt`).
