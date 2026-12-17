# Architecture Decision Records

Architecture Decision Records (ADRs) capture decisions that guide Cacti's
long-term architecture. They are concise, reviewable documents rather than
implementation plans.

## Status values

- **Proposed**: under review and not yet binding.
- **Accepted**: approved for new work.
- **Superseded**: replaced by a later ADR.

## Decisions

These records are separate from the series in the `docs/adr` directory of
the Cacti repository. The numbers overlap, so cite the title or the file
name together with the number.

1. [ADR-0001: Establish bounded contexts and framework-independent domain code](Architecture/0001-bounded-contexts.md) (Proposed)
2. [ADR-0002: Model installation as durable, resumable install runs](Architecture/0002-durable-install-runs.md) (Proposed)
3. [ADR-0003: Provide a versioned plugin extension boundary](Architecture/0003-plugin-extension-boundary.md) (Proposed)
4. [ADR-0004: Persist workflow state separately from diagnostic artifacts](Architecture/0004-workflow-storage-and-observability.md) (Proposed)

## Contributing

New ADRs should describe the context, decision, consequences, and links to
the implementation work. An ADR does not replace user, operator, or API
documentation.
