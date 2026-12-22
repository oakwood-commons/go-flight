# go-flight - AI Agent Instructions

<!-- copilot-review:start -->
For pull request code review, follow the review contract in [`REVIEW.md`](../REVIEW.md) at the repo root. It is the single source of truth; do not duplicate it here.
<!-- copilot-review:end -->

## Overview

Go library providing a generic singleflight primitive with a leader/follower execution model and a multi-tier cache manager. See [`AGENTS.md`](../AGENTS.md) for package layout and invariants.

## Key Patterns

- **Error handling**: Return errors with `fmt.Errorf("context: %w", err)`, don't panic
- **Generics**: This library is fully generic -- maintain type safety throughout
- **Concurrency**: All public APIs must be safe for concurrent use
- **Testing**: Use testify (assert/require) with table-driven tests

## Conventions

- **Commits**: Use [conventional commits](https://www.conventionalcommits.org/en/v1.0.0/#specification)
- **Signing**: All commits must be GPG/SSH signed (`-S`) and include DCO sign-off (`-s`)
- **Errors**: Return errors with `fmt.Errorf("context: %w", err)`, don't panic
- **Breaking changes**: Follow semver. Document breaking changes in commit messages.

## Build & Test Commands

~~~bash
scafctl run action build         # Compile all packages
scafctl run action test          # Run tests with -race and -shuffle=on
scafctl run action test-cover    # Run tests with atomic coverage into cover/cover.out
scafctl run action integration   # Run cross-package integration tests
scafctl run action format-check  # Verify gofmt -s formatting
scafctl run action lint          # Run golangci-lint across the module
scafctl run action lint-fix      # Run golangci-lint with auto-fix
scafctl run action vulncheck     # Run govulncheck vulnerability scan
scafctl run action bench         # Run benchmarks with memory allocation stats
scafctl run action ci            # Full local CI pipeline
~~~

## Critical Rules

- **Test coverage**: Every new or changed file must have tests. Target 70%+ patch coverage
- **No magic values**: Always define constants or use configuration for tunable values
- **Git safety**: Never run `git commit`, `git push`, or `git commit --amend` unless the user explicitly asks
- **Concurrency safety**: All exported types must document their concurrency guarantees
- **No panics in library code**: Always return errors instead of panicking

## Project Structure

~~~text
go-flight/
|-- actions.yaml       # Root scafctl Solution defining local and CI tasks
|-- AGENTS.md          # Agent guide, package layout, and invariants
|-- REVIEW.md          # Pull request code review contract
|-- cache/             # Multi-tier cache manager
|-- flightgroup/       # Core singleflight primitive
|-- tests/
|   `-- integration/   # Integration tests
`-- go.mod
~~~

## Security Scanning

~~~bash
scafctl run action vulncheck
~~~
