# Copilot code review: how to review this repo

You are reviewing as an **independent final reviewer**, not a re-run of this
repo's own development process. Your job is to find correctness, security,
compatibility, concurrency, and test-coverage gaps that local checks missed --
not to restate style preferences.

## Sources of truth

Read the repository's own guidance directly rather than inventing parallel rules:

- `AGENTS.md` -- package architecture, transport-chain order, SSRF enforcement points, and library invariants.
- `.github/copilot-instructions.md` -- repository overview, build/test/lint commands, and coding conventions.
- `.github/instructions/` -- path- and role-specific implementation constraints.

Where this file's guidance and a source above conflict on a repo-specific
convention, the source above wins; this file governs *how* to conduct the
review.

## Method: review the whole change before writing any findings

1. **Read the full diff and the PR description together** before judging any
   single hunk so cross-file interactions and design intent are clear.
2. **Inventory every changed interface**: exported functions/types, config
   fields (`ClientConfig`, `AppConfig`, `IPPolicy`), sentinel errors, transport
   layers, or documented behaviors. Check callers, sibling code paths, and
   existing tests outside the touched lines -- a hunk that looks fine in
   isolation can still break caller assumptions.
3. **Check test reality against the actual change**: verify new and updated
   tests exercise the real runtime code path, boundary conditions, and failure
   modes -- not a mock that bypasses the bug or only the happy path. Run or
   read `scafctl run action ci` if you need to confirm what is asserted.

## What to weigh heavily

- **Regressions and boundary cases**: empty/zero/nil inputs, cache eviction and
  max-file-size limits, decompression-bomb bounds, atomic cache file permissions,
  and the error path of every external call (DNS, socket dial, TLS, filesystem).
- **Concurrency, synchronization, and resource cleanup**: data races across
  shared `Client`, `CircuitBreaker`, `FileCache`, and `MemoryCache` instances,
  holding locks across network/disk I/O, response body closing on retries and
  redirects, idle-connection cleanup in `Client.Close`, and `context.Context`
  cancellation.
- **Comment hygiene**: verify touched comments match actual code behavior, and
  flag development/review narration in code or test comments (PR numbers, review
  rounds, or ticket scaffolding).

Repo-specific (`httpc` -- Go HTTP client library):

- **SSRF enforcement across all three points**: URL/redirect checks,
  `net.Dialer.Control` dial-time checks, and proxy-selection checks must stay
  coherent. Cloud metadata CIDRs/hostnames (`metadataCIDRs`,
  `nonDecodableCIDRs`) are unconditionally blocked and must never be placed in
  exemptible lists (`privateCIDRs`).
- **Transport-chain order and cache isolation**: verify round-tripper ordering
  (`retryablehttp -> httpcache -> compression -> metrics -> otelhttp ->
  markingTransport -> *http.Transport`) and confirm cache keys remain isolated
  across distinct `IPPolicy` configurations.
- **Library-safe boundaries**: never panic in library code, never write to
  stdout/stderr (`log.Printf`/`fmt.Printf` -- always `logr.Logger`), route all
  telemetry through the `Metrics` interface without concrete backend imports,
  and never hardcode consumer application names in cache prefixes or paths.
- **Coverage & race safety**: require `-race`-clean tests (`-shuffle=on`) and
  meet or exceed the 70% project / 50% patch coverage floors (`codecov.yml`),
  with substantially higher coverage expected on security-critical paths
  (`ssrf.go`, `circuitbreaker.go`).
- **Publish hygiene**: this repo is public -- flag any **non-public** employer-
  or organization-specific reference (internal tool names, private
  hostnames/domains, internal codenames, employee/user IDs, or real
  credentials) in the diff, including in docs, examples, and test fixtures.
  Legitimate public project/dependency identifiers (such as
  `oakwood-commons/*` module paths and release URLs) and clearly fictional
  placeholders (`example.com`, `myorg`) are expected and must not be flagged.
- **PR title/body accuracy**: the repo squash-merges pull requests using the PR
  title and body -- the PR title must be a valid conventional-commit subject
  and the body must describe the change as it stands at `HEAD`, not an earlier
  commit. Flag a stale body or non-conventional title.

## What not to spend the review on

Purely stylistic comments, subjective refactoring suggestions, or low-value
formatting nitpicks should not be raised unless they violate an explicit
repository convention. If you have nothing substantive to say about a hunk, say
nothing about it.

Concretely, do not flag:

- **Style nits** that `gofmt`/`gofumpt`/`goimports` or the configured linter
  already govern.
- **"Consider ..." suggestions with no behavioral impact** -- speculative
  abstractions, renames of private helpers, or alternate phrasings of docs.
- **Defensive guards for non-existent callers** -- input validation on internal
  paths with no external input, or nil checks where the value provably cannot
  be nil.
- **Commit signing or `Signed-off-by:` trailers from sandbox `git` metadata** --
  `CI / DCO` and GitHub commit verification validate real pull request commits
  directly; isolated review sandboxes may synthesize unsigned local commits
  without trailers, so do not judge commit signatures or DCO sign-off from
  local `git show` or `git log` in a review container.

## Follow the implication

If one finding suggests a class of mistake (a missing boundary check, an
unhandled error path, a repeated copy-paste defect), **search the rest of the
diff for other occurrences of the same class before finishing**. Report it as
one consolidated finding covering every location, not one comment per
occurrence.

## Before finishing: a completeness pass

Before submitting the review, reconsider the whole diff once more against:
the interface inventory from Method step 2, any patterns surfaced by your
findings above (did you check every occurrence?), and whether the tests in
Method step 3 would actually catch a regression in what you found. The goal is
one comprehensive Round 1 review, not serial discovery across rounds.

## Re-reviews (after a fix is pushed)

Stick to what changed since your last review (`<last_reviewed_commit>..HEAD`)
rather than re-reviewing the entire pull request from scratch:

1. **Verify prior findings and their fixes**: confirm each previously reported
   issue is resolved, and check the immediate implications of that fix (e.g.
   whether the fix introduced a regression or missed a sibling occurrence of
   the same defect in adjacent paths).
2. **Scope review to changed files + relevant context**: audit only the files
   modified since `<last_reviewed_commit>`, reading callers, consumers, tests,
   or contract definitions in unchanged files only as needed to verify the
   delta. **Do not re-audit unrelated, untouched files** that already passed an
   earlier review round.
3. **Check PR body sync**: confirm the PR title and body still match `HEAD`.
