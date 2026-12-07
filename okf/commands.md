---
type: Reference
description: Commands for checking the script and running the site.
tags: [commands, verification]
generated: {by: claude-code, at: 2026-12-07}
---

# Commands

## Syntax check (verified 2026-12-07)

```sh
node --check url-cleaner.user.js
```

Healthy output: nothing, exit code 0. This does not test browser behavior.

## Site (not run; needs network for npm install)

```sh
cd site
npm install
npm run dev      # astro dev
npm run build    # astro build, writes site/dist [GUESS: default Astro outDir]
npm run preview  # astro preview
```

Healthy `npm run dev` output prints a local URL. [GUESS: Astro default port 4321]

## Deploy

GitHub Actions `Deploy site` runs on push to `main` touching `site/**` or the workflow file, or manually.
