# Jack of Spades site

The website for **Jack of Spades**: a home page and the privacy policy the game links to, in English (the root) and
Russian (`ru/`). Plain HTML and CSS in the game's Mono look, with no scripts and no cookies.

- `index.html`, `privacy.html`: English. `ru/index.html`, `ru/privacy.html`: Russian. Each page links to its twin.
- `fonts/`: Unbounded (titles) and Manrope (text), both SIL OFL 1.1, licences beside them. They are cut from the
  variable fonts in the game repo's `tools/art/fonts/` with fontTools: Latin, Latin-1, Cyrillic and common
  punctuation only, Unbounded at weights 600–700 and Manrope at 400–700, saved as WOFF. The pages load nothing from
  other sites.
- `images/feature.png`: the game's Google Play feature graphic (`store/feature_graphic.png` in the game repo).

Published with GitHub Pages from `main`, root folder: `https://jackofspades-dev.github.io/JackOfSpades_Landing/`.
When the game is on Google Play, replace "Coming soon to Google Play" (and «Скоро в Google Play») with the store link.
Keep the privacy policy's partner list, in both languages, in step with the CAS setup (`docs/ASSETS.md` in the game
repo), and change both languages together.
