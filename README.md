> Maintained in [chirag127/web-url-cleaner-userscript](https://github.com/chirag127/web-url-cleaner-userscript). [Install](https://raw.githubusercontent.com/chirag127/web-url-cleaner-userscript/main/url-cleaner.user.js) · [Catalog](https://chirag127.github.io/userscripts/)

# url-cleaner

[⭐ Star this Repo ⭐](https://github.com/chirag127/userscripts)

Strips tracking params (`utm_*`, `fbclid`, `gclid`, `mc_eid`, `msclkid`, `igshid`, `si`, …) from URLs on two fronts:

1. **Address bar** — on page load, cleaned via `history.replaceState` (no reload, no navigation).
2. **Clipboard** — when you copy/cut a URL from any page, the pasted text is the cleaned version.

## Install

[Click here to install in Tampermonkey / Violentmonkey / ScriptCat](https://raw.githubusercontent.com/chirag127/web-url-cleaner-userscript/main/url-cleaner.user.js)

Auto-updates on every push via `@updateURL`.

## Params stripped

`utm_source`, `utm_medium`, `utm_campaign`, `utm_term`, `utm_content`, `fbclid`, `gclid`, `mc_eid`, `mc_cid`, `mkt_tok`, `igshid`, `si`, `ref`, `ref_src`, `rss_source`, `_ga`, `ncid`, `cmpid`, `uid`, `affiliate`, `partner_id`, `vero_id`, `zenid`, `yclid`, `dclid`, `msclkid`, `twclid`, `li_fat_id`, `soc_src`, `soc_trk`, `__hstc`, `__hssc`, `__hsfp`, `hsCtaTracking`.

Path, anchor (`#…`), and every other query param are preserved.

## Settings

Tampermonkey menu (puzzle-piece icon → this script's name):

| Menu entry | Default |
|---|---|
| `Clean address bar: ON/OFF` | ON |
| `Clean copied URLs: ON/OFF` | ON |

## Known limitations

- `ref` and `si` are ambiguous — some sites use them as legit routing (YouTube share `?si=…`, forum `?ref=…`). Strip anyway; if a site breaks, toggle `Clean address bar` OFF for that session.
- Only http/https URLs on the clipboard are rewritten — plain text like `check out example.com?utm_source=x` is left alone (not a full URL).
- Runs at `document-start`; SPAs that push tracking params in a later `pushState` won't be re-cleaned. Reload triggers a clean.

## Test

No test suite exists. Check syntax with:

```sh
node --check url-cleaner.user.js
```

No output and exit code 0 means the syntax is valid. Browser behavior needs a manual test in a userscript manager.

## Landing page

`site/` is a separate Astro site deployed to GitHub Pages by `.github/workflows/pages.yml` on pushes to `main` that touch `site/`.

```sh
cd site && npm install && npm run dev    # or: npm run build, npm run preview
```

Page content comes from `site/src/data/script.json`.

## Project layout

| Path | Purpose |
|---|---|
| `url-cleaner.user.js` | Canonical userscript (install and update target) |
| `web-url-cleaner-userscript.user.js` | Legacy copy, kept for older installs |
| `site/` | Astro landing page |
| `.github/workflows/pages.yml` | Pages deploy |
| `okf/` | Knowledge bundle |

## License

MIT. See [LICENSE](LICENSE).
