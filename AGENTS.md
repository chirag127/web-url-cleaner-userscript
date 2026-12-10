# url-cleaner

`url-cleaner.user.js` is the canonical install/update artifact. Preserve its filename and this repository's raw-main update/download URLs; legacy artifact names may still exist for compatibility. One product belongs in this repository; do not add an unrelated second script.

## Contracts

- Keep the userscript dependency-free, with no build step or network requests. This repository has no site; the project page lives on the combined userscripts site.
- Keep the two manager-menu toggles for address-bar cleaning and copied-URL cleaning, backed by `GM_getValue` / `GM_setValue`. Do not replace working controls with an unsolicited panel.
- Preserve URL paths, fragments and nontracking parameters. Collect removable parameter names before deleting them; mutating `URLSearchParams` during iteration can skip entries.
- Leave non-URL selections unchanged. Address-bar cleaning uses `history.replaceState`, not a navigation.
- Guard any new key handler against input, textarea, select and contenteditable targets.
- Increase `@version` for behavior changes. Update `README.md` when behavior changes. Keep `web-url-cleaner-userscript.user.js` byte-identical to `url-cleaner.user.js` until it is removed.

## Verification

Run `node --check url-cleaner.user.js` from this repository. With separately authorized installation, test both toggles, copied URLs, non-URL selections and preservation of paths/fragments on a live page. Syntax checks alone do not verify browser behavior. Publication requires its own authorization; verify installed source/version when installation is requested.

## Why this file remains

Stable update paths, independent cleaning toggles and URL-preservation rules protect installed copies and avoid changing navigation or copied non-URL text.
