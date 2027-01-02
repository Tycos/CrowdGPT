# CD-026: tests never import other tests; shared code lives in `tests/support/`

- **Status:** proposed
- **Grounding:** stated (commit message `439b733`; the PR description)
- **Open question:** Q038

## Decision

Helpers that several tests used moved to `tests/support/` (`stub_client`, `real_client`, `client_files`,
`fake_models`, `delta_models`, `web`, `release_signing`, `training_replay`, `fake_coordinator`). A test
file imports `support` and nothing from another test file.

## Why

- About twenty test modules imported helpers from other test modules, mostly the stubbed client
  loader of `test_coordinator_rejected.py` and the fake model of `test_crowd_solo.py` (commit
  `439b733`); tests that import each other cannot be moved or run alone (PR description).

## Alternatives considered

None written.

## Consequences

- The rule is stated in the architecture guide and enforced by `LayoutTest.test_tests_never_import_other_test_modules` in `tests/test_client/test_package.py` via an AST scan of `tests/`.

## Code

- [tests/support/](../../../tests/support/) (the shared modules).
- [tests/test_client/test_package.py](../../../tests/test_client/test_package.py) (`LayoutTest.test_tests_never_import_other_test_modules`).
- Guide: [docs/repo-architecture.md](../../repo-architecture.md), "Tests never import other tests".
