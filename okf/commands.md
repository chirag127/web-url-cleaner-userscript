---
type: Reference
description: Commands for checking the script.
tags: [commands, verification]
generated: {by: claude-code, at: 2026-12-10}
---

# Commands

## Syntax check (verified 2026-12-10)

```sh
node --check url-cleaner.user.js
node --check web-url-cleaner-userscript.user.js
```

Healthy output: nothing, exit code 0. This does not test browser behavior.

## Legacy copy check

```sh
cmp url-cleaner.user.js web-url-cleaner-userscript.user.js
```

Healthy output: nothing, exit code 0.

## Metadata check

Run `pnpm run validate` in the `chirag127/userscripts` collection. It checks that `@updateURL` and `@downloadURL` target `url-cleaner.user.js`.
