---
description: "go-flight: Run integration tests and verify cross-package behavior works correctly."
---

Run integration tests to verify changes work across package boundaries.

## Steps

1. Identify what changed -- use `git diff --name-only` to find modified packages.
2. Run the full test suite (includes `-race` and `-shuffle=on`):
   ~~~bash
   scafctl run action test
   ~~~
3. Run integration tests specifically:
   ~~~bash
   scafctl run action integration
   ~~~
4. Run benchmarks to check for performance regressions when `flightgroup` or `cache` changed:
   ~~~bash
   scafctl run action bench
   ~~~
5. For changes to `cache`, verify the `Store` interface contract is maintained.
6. Report results as a table: package, result (pass/fail), and any issues found.
7. If a test reveals a bug, fix the code and re-test.

## Key things to watch for

- Race conditions (always run with `-race`)
- Deadlocks in singleflight paths
- Panic propagation from leader to followers
- Cache store implementations not being concurrent-safe
- Channel operations that could block forever
