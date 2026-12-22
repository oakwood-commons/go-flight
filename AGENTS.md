# AGENTS.md

Agent guide for `oakwood-commons/go-flight`, a generic singleflight Go library with a leader/follower execution model and a multi-tier cache manager.

## Commands

Repository tasks live in root `actions.yaml`. Run them with `scafctl run action <name>`:

~~~bash
scafctl run action build         # Compile all packages (go build ./...)
scafctl run action test          # Run tests with -race and -shuffle=on
scafctl run action test-cover    # Run tests with atomic coverage into cover/cover.out
scafctl run action integration   # Run cross-package integration tests with -race
scafctl run action format-check  # Fail if any Go file needs gofmt -s
scafctl run action lint          # Run golangci-lint run ./...
scafctl run action lint-fix      # Run golangci-lint run --fix ./...
scafctl run action vulncheck     # Run govulncheck ./...
scafctl run action bench         # Run benchmarks with memory allocation stats
scafctl run action clean         # Remove dist/, cover/, coverage.out
scafctl run action ci            # Full local gate: format-check, lint, test, build
~~~

Validate the root solution definition after editing `actions.yaml`:

~~~bash
scafctl validate -f actions.yaml
~~~

## Package Layout

- `flightgroup/flightgroup.go`: Generic singleflight deduplication (`Group`, `Coordinator`, `ExecutionOrder`, `Result`) with non-blocking result channels and caller tagging.
- `flightgroup/panic.go`: `PanicErr` recovery wrapper preserving value and stack trace when a flight callback panics.
- `flightgroup/*_test.go`: Unit, benchmark, and fuzz tests for `flightgroup`.
- `cache/manager.go`: Multi-tier `Manager` (`Do`, `Get`, `Set`) built on `flightgroup.Coordinator` with slow-follower bailout, follower error retry, expiry thresholds, request-ID co-ownership, and observability `Hooks`.
- `cache/store.go`: Generic `Store[K, V]` interface and `TTLIndefinite` constant.
- `cache/*_test.go`: Unit, benchmark, and fuzz tests for `cache`.
- `tests/integration/integration_test.go`: Cross-package integration tests exercising `cache` and `flightgroup` together.
- `actions.yaml`: Root scafctl Solution defining local and CI tasks.
- `.github/workflows/ci.yaml`: Calls `oakwood-commons/.github/.github/workflows/go-ci.yml@v1` (`CI / DCO`, `CI / Lint`, `CI / Test`).
- `.github/workflows/benchmark.yml`: Pull-request benchmark comparison workflow.
- `.github/workflows/release.yml`: Tag-triggered test, changelog (`git-cliff`), and GitHub release workflow.

## Key Invariants

- **Concurrency safety and lock discipline**: `flightgroup.Group` and `cache.Manager` must remain safe for concurrent use without holding locks across user `Func`/`FetchFunc` callbacks or `Store` operations. In `flightgroup.Group.execute`, only delete `g.flights[key]` when `g.flights[key] == f` so an intervening `Forget(key)` and fresh flight are never clobbered.
- **Panic containment, never library panics**: Library code must never panic. Panics inside user callbacks passed to `flightgroup.Group.Do` must be recovered into `PanicErr` and delivered to every waiter channel so followers never hang.
- **Context detachment and timer cleanup**: `cache.Manager.Do` detaches shared fetches with `context.WithoutCancel(ctx)` so one caller's cancellation does not abort a flight shared with other callers, while still honoring caller `ctx.Done()` while awaiting results. Always stop slow-threshold `time.Timer` instances with `defer timer.Stop()`.
- **Generic type safety and API stability**: Preserve compile-time generic constraints (`K comparable, V any`) without `any` type assertions on caller values, and avoid breaking exported signatures or backward-compatible aliases (`CachePolicy`) without explicit major-version intent.
- **Formatting, lint, and vulnerability hygiene**: Keep all Go code `gofmt -s`, `gofumpt`, and `goimports` clean, pass `golangci-lint` (`.golangci.yml`), `go mod tidy` with zero diff, and `govulncheck ./...` with zero reachable vulnerabilities.
- **Testing**: Write table-driven tests using `testify`, keep tests `-race`-clean, and maintain 70%+ coverage on new or changed code.

## Commits and PRs

- Use [Conventional Commits](https://www.conventionalcommits.org/en/v1.0.0/).
- Every commit must include both DCO sign-off (`-s`) and a cryptographic signature (`-S`): `git commit -s -S`.
- Keep all code, comments, docs, and examples strictly public open-source content.
- Required pull request checks are `CI / DCO`, `CI / Lint`, and `CI / Test`.
- Follow `REVIEW.md` for code review criteria.
