# capdeck-site

Landing page for [CapDeck](https://github.com/jesdx/CapDeck) — a fast,
local-first macOS menu-bar screenshot app.

Live at **https://capdeck.jesdx.com**.

## What it is

A single self-contained `index.html` (no build step, no dependencies). It pulls
the latest version, download link, and star count **live** from the public
GitHub API at page load, so it stays current without edits after each release.

## Local preview

```sh
open index.html
```

## Deploy (Cloudflare Pages)

1. Push this repo to GitHub.
2. Cloudflare dashboard → **Workers & Pages → Create → Pages → Connect to Git**,
   select this repo.
3. Build settings: **Framework preset: None**, **Build command: (empty)**,
   **Output directory: `/`**.
4. After the first deploy, **Custom domains → Set up a domain →
   `capdeck.jesdx.com`**. Since the domain is on Cloudflare, the DNS record and
   TLS certificate are created automatically.

Every push to `main` redeploys automatically.

## License

MIT
