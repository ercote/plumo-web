# plumo.club

The website for Plumo, served by GitHub Pages.

- `/.well-known/apple-app-site-association`: lets iOS open `https://plumo.club/join/<token>`
  invite links directly in the app (app ID `QJQKX982W8.com.ercote.badminton`).
- `404.html`: GitHub Pages serves it for every unknown address, so it doubles as the
  invite page for people who don't have the app yet.
- `.nojekyll`: without it, Jekyll would skip the `.well-known` folder.
- `assets/LilitaOne-Regular.ttf`: the wordmark font (SIL Open Font License, `assets/LilitaOne-OFL.txt`).
