---
name: httpc-dev-loop
description: "Use when building, testing, linting, or verifying a change in the httpc repository -- before running any Go or scafctl command here. Covers the actions.yaml workflow, which action to reach for at which point, what CI actually gates on, and the commit requirements that block a merge. Not for understanding what the code does (AGENTS.md covers that)."
---

# Working in httpc

Root `actions.yaml` is the source of truth for development and CI commands.
Run actions via `scafctl run action <name>`.

## Toolchain and actions

Go **1.27.5** or newer is required (`go.mod`), and CI runs `golangci-lint`
**v2.15.0** via the shared `oakwood-commons/.github/.github/workflows/go-ci.yml@v1`
workflow. `actions.yaml` sets `CGO_ENABLED=0` by default and enables
`CGO_ENABLED=1` on race-detector test runs (`test` and `test-cover`).

## The loop

While iterating, run the narrowest check that answers your question:

~~~bash
scafctl run action build     # go build ./...
scafctl run action test      # go test -race -shuffle=on -count=1 -timeout 10m ./...
go test -run TestName .      # a single test, fastest signal
~~~

Tests run with `-shuffle=on`, so **order-dependent tests fail randomly rather
than consistently**. A test that passes alone and fails in the suite is a real
bug in the test, not flakiness to retry past.

Before proposing a change as finished:

~~~bash
scafctl run action ci
~~~

That runs `format-check`, `lint`, `test`, and `build`. Also verify
vulnerability scanning and `actions.yaml` validity when dependencies or
workflow files change:

~~~bash
scafctl validate -f actions.yaml
scafctl run action vulncheck
~~~

Run `gofmt -s -w .` and `scafctl run action lint-fix` (which runs configured
`goimports` and `gofumpt` formatters) rather than hand-correcting formatting
issues.

## What actually gates a merge

`.github/workflows/ci.yaml` calls `oakwood-commons/.github/.github/workflows/go-ci.yml@v1`
and produces three required status checks on pull requests:

- **CI / DCO** -- every commit must carry a `Signed-off-by:` trailer. The check
  scans every commit in the branch, so one missing trailer fails the whole
  pull request.
- **CI / Lint** -- `gofmt -s -l .`, `golangci-lint` (`v2.15.0`), and a
  `go mod tidy` diff check.
- **CI / Test** -- `go build ./...`, cross-OS compile checks (`windows/amd64`,
  `darwin/arm64`, `linux/arm64`), `go test -race -shuffle=on -count=1` with
  atomic coverage (uploaded to Codecov on `main` pushes), and `govulncheck`.

`.github/workflows/benchmark.yml` also runs when Go or module files change and
posts a `benchstat` comparison against `main` as a pull request comment.

The `go mod tidy` diff check means an untidy `go.mod` or `go.sum` fails CI even
when the code compiles cleanly.

## Coverage: the real numbers

Codecov enforces **70% project** coverage (1% threshold) and **50% patch**
coverage (5% threshold) -- see `codecov.yml`. `scafctl run action coverage-check`
applies the same 70% project figure locally against `cover/cover.out`.

Those are floors, not targets. The security-critical code (`ssrf.go`,
`circuitbreaker.go`) is held far higher in practice, and a new file arriving
with no tests will not survive review regardless of what the percentage says.
Write tests in the same change as the code.

## Tests

Table-driven, with `testify`: `require` for a failure that makes the rest of
the test meaningless, `assert` for one that does not. Test files are in
`package httpc` (white-box), so unexported helpers are fair game.

~~~go
tests := []struct {
    name    string
    wantErr bool
}{...}

for _, tt := range tests {
    t.Run(tt.name, func(t *testing.T) { ... })
}
~~~

**A test earns its place by failing.** Before considering one done, break the
code it covers and confirm it goes red. Assertions that hold equally against
the bug and the fix are the main way regressions slip through here -- several
have, in review.

Add a benchmark for performance-sensitive code, using `b.Loop()` and
`b.ReportAllocs()`; the benchmark workflow compares it against `main`
automatically.

## Commits

Conventional commits, and **every commit must be both signed and signed off**:

~~~bash
git commit -s -S -m "fix(ssrf): reject scoped IPv6 literals"
~~~

`-s` adds the DCO trailer the DCO check requires. `-S` signs the commit.
Recognized types: `feat`, `fix`, `docs`, `test`, `refactor`, `perf`, `chore`,
`ci`.

The changelog is generated from these commits by `git-cliff` at release time
(`cliff.toml`), so the message is the permanent public record of the change.
Two consequences:

- A breaking change needs a `BREAKING CHANGE:` trailer in the body, or it
  disappears from the release notes. This library is pre-1.0, so breaking
  changes are permitted -- silent ones are not.
- Commits whose body mentions security are grouped into a Security section.
