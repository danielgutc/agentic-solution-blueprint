# Tests

For a single unit, keep developer tests here, for example in `tests/unit/`. For multiple units, keep them in each `code/<unit>/tests/` instead. In both layouts, reserve `tests/integration/` and `tests/e2e/` for assembled verification.

Each assembled suite owns its toolchain files, commands, dependencies, and generated output; it must not inherit a service SDK or package policy accidentally. The implementation-readiness pipeline must run the initial unit-local tests before full development begins.

Follow `.blueprint/instructions/process/integrated-verification.md` for test-level boundaries and record execution stages in `design/foundation/delivery.md`.
