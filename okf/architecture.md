---
type: Architecture
description: Structure of url-cleaner.user.js and the separate site.
tags: [userscript, architecture, url]
generated: {by: claude-code, at: 2026-12-07}
---

# Architecture

One IIFE in `url-cleaner.user.js`. It runs at `document-start` on `*://*/*`.

- `BAD`: a lowercase `Set` of tracking parameter names. Matching is case-insensitive.
- `settings`: `cleanAddressBar` and `cleanClipboard`, read with `GM_getValue` (default `true`).
- Two `GM_registerMenuCommand` toggles. Each saves with `GM_setValue` and reloads the page.
- `cleanUrl(input)`: parses with `new URL`. Collects matching keys, then deletes them. Returns the new string, or `null` if nothing changed or input is not a URL.
- Address bar: if enabled, calls `history.replaceState` with the cleaned URL.
- Clipboard: if enabled, capture-phase `copy` and `cut` listeners. Only a selection starting with `http://` or `https://` is rewritten via `clipboardData.setData` and `preventDefault`.

`web-url-cleaner-userscript.user.js` is byte-identical to the canonical file (checked 2026-12-07).

## Site

`site/` is an Astro 5 page (`index.astro`, `install.astro`) fed by `site/src/data/script.json`. That JSON still points `installUrl` at the legacy filename.
