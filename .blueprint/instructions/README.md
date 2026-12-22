# Blueprint Instructions

Use this directory for reusable project policy that agents load only when it applies to the current phase or artifact.

## Precedence

1. `AGENTS.md` defines always-on behavior and routing.
2. `process/` defines lifecycle sequence, gates, handoffs, implementation flow, and verification.
3. `artifacts/` defines artifact purpose, ownership, and quality criteria.
4. `standards/` defines cross-cutting conventions.
5. `file-types/` defines language and file-specific rules.
6. `.blueprint/templates/` defines canonical document shapes.

When instructions conflict, follow the higher-precedence source and remove the lower-level drift.

## Progressive loading

- Product, MVP, or requirements work: read `process/lifecycle.md`, `artifacts/foundation.md`, `standards/mvp-quality.md`, and `standards/navigation.md`.
- Architecture work: also read `process/approval-gates.md`, `artifacts/c4.md`, `standards/design-by-contract.md`, `standards/navigation.md`, `standards/diagram-tooling.md`, and `file-types/drawio.md` when drawing diagrams.
- Multi-agent delegation or handoff: read `process/multi-agent-coordination.md` and `artifacts/task-tracker.md`.
- Defining or reviewing MVP product, solution, or technical rationale: also read `standards/mvp-quality.md`; record decisions and evidence in the owning project artifacts. Downstream delivery, implementation, and verification consume the approved contracts and acceptance criteria.
- Technical design or walking-skeleton work: read `process/technical-design.md`, `standards/implementation-layout.md`, and the relevant file-type rules.
- Delivery work: read `process/delivery-foundation.md`, `artifacts/delivery.md`, `standards/implementation-layout.md`, and `file-types/ci-cd.md`.
- Full implementation: read `process/full-development.md`, `standards/design-by-contract.md`, `standards/implementation-layout.md`, and the relevant language rules.
- Integration, acceptance, or end-to-end work: read `process/integrated-verification.md` and `standards/implementation-layout.md`.
- Recording or handing off verification results: read [verification evidence](standards/verification-evidence.md).
- Read templates only when creating or repairing the corresponding artifact.

## Authoring rule

Keep policy in instructions, reusable shapes in templates, project decisions in `design/`, and executable behavior in [implementation workspaces](standards/implementation-layout.md), `tests/`, or `tools/`. Do not duplicate a detailed rule in `AGENTS.md`.

Ship reusable repository tools referenced by instructions or templates under `tools/`, with their tests, fixtures, usage, and limitations. Register the portable files in `.blueprint/tooling.toml`. When adopting a pinned `.blueprint/` revision, also copy the manifest's tool files from that same source revision. Preserve project-specific adapters, configuration, pins, and tests rather than replacing them with example configuration. Declare external executables as prerequisites; do not imply that they are bundled.

The reusable engineering toolkit supplies role-specific methods through agents and skills when installed. Blueprint instructions remain usable without that toolkit and state only this repository's additional paths, approval gates, and evidence obligations.
