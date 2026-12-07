---
type: Reference
description: Design decisions evident in the code and AGENTS.md.
tags: [decisions]
generated: {by: claude-code, at: 2026-12-07}
---

# Decisions

- No dependencies, build step or network requests in the script.
- `history.replaceState` instead of navigation, so the page does not reload.
- Collect keys before deleting, because mutating `URLSearchParams` during iteration can skip entries.
- Capture-phase copy/cut listeners, so the script runs before page handlers.
- Non-URL selections are left unchanged.
- `ref` and `si` are stripped despite being ambiguous; users can turn cleaning off.
- `url-cleaner.user.js` is the canonical filename; the legacy copy stays for older installs.
