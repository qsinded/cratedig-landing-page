# Cratedig landing page

Static site for [Cratedig](https://github.com/qsinded/cratedig) — find the sound you're thinking of.
Plain HTML/CSS/JS, no build step: Vercel serves `index.html` as is.

- `index.html` — the page (the search demo runs in the browser on an example library)
- `favicon.svg` — the crate icon
- `og.png` — the 1200×630 image shown when the link is shared

When the itch.io page is live, set `ITCH_URL` near the top of the script in `index.html`;
the download buttons switch from "Coming soon" to the itch.io link. After the first Vercel
deploy, change `og:image` to the full URL (e.g. `https://<domain>/og.png`) so every site shows the preview.
