# Portfolio - Mahmoud Elmeligy

Live site: https://mahmoud-elmeligy.awel-shoghlana.workers.dev

Personal portfolio of Mahmoud Elmeligy, junior full-stack developer (React, Node.js). Arabic RTL with an English toggle and a light/dark theme.

The site is one self-contained HTML file: styles, script, images and the CV (as a base64 PDF behind the download button) all live in `index.html`. There is no build step. `robots.txt` sets the content signals.

## Six live projects linked from the page

- Quran Reader - https://quran.awel-shoghlana.workers.dev
- Cairo Metro Planner - https://metro-cairo.awel-shoghlana.workers.dev
- Arabeytak (car marketplace) - https://arabeytak.awel-shoghlana.workers.dev
- Masareef (expense tracker) - https://masareef.awel-shoghlana.workers.dev
- Dukkan (shop catalogue) - https://dukkan.awel-shoghlana.workers.dev
- First Job (jobs board) - https://jobs.awel-shoghlana.workers.dev

## Deploy

The site runs as a Cloudflare Worker with static assets:

    npx wrangler deploy

`wrangler.toml` points the Worker at the repository root, so `index.html` is served at `/`.

## CV

The downloadable CV is embedded in `index.html` as a base64 PDF, so it is served from the same origin with no extra file. To replace it, swap the base64 string in the `cvPdfBase64` constant.
