---
description: "httpc: Fix Go build errors, go vet warnings, and linter issues with minimal surgical changes."
agent: "go-fixer"
---
Diagnose and fix the current Go build errors:

1. Run `scafctl run action build` to identify compilation errors
2. Run `scafctl run action lint` to find vet and linter issues
3. Apply minimal, surgical fixes -- don't refactor
4. Run `scafctl run action build` and `scafctl run action lint` again to verify
5. Run `scafctl run action test` to ensure nothing broke

Stop if the same error persists after 3 attempts or the fix requires architectural changes.
