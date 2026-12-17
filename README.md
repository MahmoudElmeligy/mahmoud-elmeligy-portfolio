# Portfolio - Mahmoud Elmeligy

Live site: https://mahmoud-elmeligy.awel-shoghlana.workers.dev

Personal portfolio of Mahmoud Elmeligy, junior full-stack developer (React, Node.js). Arabic RTL with an English toggle and a light/dark theme.

The site is one self-contained HTML file: styles, script and project images all live in `index.html`, and the CV is a separate PDF under `cv/`. There is no build step. `robots.txt` sets the content signals.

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

The downloadable CV is a real PDF in the repo at `cv/Mahmoud-Elmeligy-CV.pdf`, served from the same
origin. The hero button, the nav button and the contact section all link to it with
`download="Mahmoud Elmeligy CV.pdf"`, so it saves under that name. To replace the CV, drop a new PDF
at the same path (keep the filename) and redeploy.
