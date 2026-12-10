> Maintained in [chirag127/web-url-cleaner-userscript](https://github.com/chirag127/web-url-cleaner-userscript). [Install](https://raw.githubusercontent.com/chirag127/web-url-cleaner-userscript/main/url-cleaner.user.js) · [Catalog](https://chirag127.github.io/userscripts/)

# url-cleaner

[⭐ Star this Repo ⭐](https://github.com/chirag127/userscripts)

Strips tracking params (`utm_*`, `fbclid`, `gclid`, `mc_eid`, `msclkid`, `igshid`, `si`, …) from URLs on two fronts:

1. **Address bar** — on page load, cleaned via `history.replaceState` (no reload, no navigation).
2. **Clipboard** — when you copy/cut a URL from any page, the pasted text is the cleaned version.

## Install

[Click here to install in Tampermonkey / Violentmonkey / ScriptCat](https://raw.githubusercontent.com/chirag127/web-url-cleaner-userscript/main/url-cleaner.user.js)

Auto-updates via `@updateURL` when `@version` is bumped (a push without a version bump does not reach installed copies).

## Params stripped

`utm_source`, `utm_medium`, `utm_campaign`, `utm_term`, `utm_content`, `fbclid`, `gclid`, `mc_eid`, `mc_cid`, `mkt_tok`, `igshid`, `si`, `ref`, `ref_src`, `rss_source`, `_ga`, `ncid`, `cmpid`, `uid`, `affiliate`, `partner_id`, `vero_id`, `zenid`, `yclid`, `dclid`, `msclkid`, `twclid`, `li_fat_id`, `soc_src`, `soc_trk`, `__hstc`, `__hssc`, `__hsfp`, `hsCtaTracking`.

Path, anchor (`#…`), and every other query param are preserved.

## Settings

The userscript manager's menu (this script's entries). Both switches are saved globally with `GM_setValue`: they apply to every site and persist until toggled back. Clicking an entry reloads the page.

| Menu entry | Default |
|---|---|
| `Clean address bar: ON — click to toggle` (OFF when disabled) | ON |
| `Clean copied URLs: ON — click to toggle` (OFF when disabled) | ON |

## Known limitations

- `ref` and `si` are ambiguous — some sites use them as legit routing (YouTube share `?si=…`, forum `?ref=…`). They are stripped from both the address bar and copied URLs (so a copied YouTube `?si=` link changes too). If a site breaks, toggle `Clean address bar` and/or `Clean copied URLs` OFF; note the switch is global and persistent, not per-site or per-session.
- Only http/https URLs on the clipboard are rewritten — plain text like `check out example.com?utm_source=x` is left alone (not a full URL).
- Runs at `document-start`; SPAs that push tracking params in a later `pushState` won't be re-cleaned. Reload triggers a clean.

## Test

No test suite exists. Check syntax with:

```sh
node --check url-cleaner.user.js
```

No output and exit code 0 means the syntax is valid. Browser behavior needs a manual test in a userscript manager.

## Project page

The combined userscripts site has this script's page: https://chirag127.github.io/userscripts/s/url-cleaner.html. This repository has no site of its own.

## Project layout

| Path | Purpose |
|---|---|
| `url-cleaner.user.js` | Canonical userscript (install and update target) |
| `web-url-cleaner-userscript.user.js` | Legacy copy for installs made from the old landing page. Its `@updateURL` points at `url-cleaner.user.js`, so version 0.1.1 moves those installs to the canonical file. Remove it in a later release. |
| `okf/` | Knowledge bundle |

## License

MIT. See [LICENSE](LICENSE).
