---
description: "httpc: Run Go tests with race detection, check coverage, and diagnose failures."
agent: "go-fixer"
---
Run the Go test suite and report results:

1. Run `scafctl run action test` -- report any failures
2. Run `scafctl run action coverage-report` -- check function and total coverage from `cover/cover.out`
3. Run `scafctl run action coverage-check` -- confirm total coverage meets the 70% floor
4. If failures exist, diagnose root cause and suggest fixes
5. Identify functions with coverage below 70%

Focus on recently changed files first. Use `git diff --name-only -- '*.go'` to identify them.
