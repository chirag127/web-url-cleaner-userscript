---
type: Reference
description: Design decisions evident in the code and AGENTS.md.
tags: [decisions]
generated: {by: claude-code, at: 2026-12-10}
---

# Decisions

- No dependencies, build step or network requests in the script.
- `history.replaceState` instead of navigation, so the page does not reload.
- Collect keys before deleting, because mutating `URLSearchParams` during iteration can skip entries.
- Capture-phase copy/cut listeners, so the script runs before page handlers.
- Non-URL selections are left unchanged.
- `ref` and `si` are stripped despite being ambiguous; users can turn cleaning off.
- `url-cleaner.user.js` is the canonical filename. The first release (2026-11-17) pointed `@updateURL` at `web-url-cleaner-userscript.user.js`, and the old landing page installed that file. Version 0.1.1 (2026-12-10) is published in both files, so those installs update once and then follow `url-cleaner.user.js`. The legacy copy can be deleted after that.
- No per-repo site (2026-12-10): one combined site per umbrella repo, so the Astro landing page and its Pages workflow were removed.
- The repository name stays `web-url-cleaner-userscript` for now. Renaming it would change the raw install URLs that installed copies use.
