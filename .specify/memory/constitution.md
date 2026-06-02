<!--
SYNC IMPACT REPORT
==================
Version change: (unversioned template) → 1.0.0
Modified principles: N/A (initial ratification)
Added sections:
  - Core Principles (3 principles)
  - Technology Constraints
  - Development Workflow
  - Governance
Removed sections: N/A (initial)
Templates requiring updates:
  - .specify/templates/plan-template.md ✅ no structural changes required (Constitution Check gate preserved)
  - .specify/templates/spec-template.md ✅ no structural changes required
  - .specify/templates/tasks-template.md ✅ no structural changes required
Follow-up TODOs: none — all placeholders resolved
-->

# ExpChannels Constitution

## Core Principles

### I. Vertical Slice Architecture

Each feature MUST be implemented as a self-contained vertical slice. A slice owns its
endpoint, request/response model, validation logic, and handler in a single cohesive
unit — typically one folder per feature (e.g., `Features/CreateOrder/`).

Horizontal layers (e.g., a global `Services/` or `Repositories/` folder shared across
features) are PROHIBITED unless a piece of infrastructure is truly cross-cutting and
has no feature-specific behavior. In that case, place it in `Infrastructure/` and
document the justification.

MediatR (or any equivalent mediator/dispatcher library) MUST NOT be introduced. The
purpose of this experiment is precisely to validate that vertical slices remain clean
and maintainable without a mediator.

### II. Channel-First Messaging

Asynchronous, decoupled communication between slices MUST use
`System.Threading.Channels`. Direct method calls across slice boundaries are
acceptable only for synchronous, request-scoped operations.

`Channel<T>` instances MUST be registered in the DI container and injected by
type — no service-locator lookups. Each channel's producer and consumer contracts
MUST be documented at the point of registration (a brief inline comment stating
what writes to it and what reads from it is sufficient).

External messaging infrastructure (e.g., RabbitMQ, Azure Service Bus) is out of scope
for this experiment. Introduce it only after the channel-based design is validated.

### III. Minimal Abstraction

Start with the simplest thing that works. YAGNI applies strictly: no repository
pattern, no generic base classes, no abstract factories unless a concrete, current
problem demands them.

Every abstraction introduced MUST be justified with a specific problem it solves
today. Hypothetical future extensibility is NOT a valid justification. Prefer
duplication over a wrong abstraction — three similar handlers are better than a
premature base handler that couples unrelated slices.

## Technology Constraints

- **Runtime**: .NET 8+ (LTS)
- **Language**: C# 12+
- **Channels**: `System.Threading.Channels` (BCL — no third-party wrappers)
- **Web framework**: ASP.NET Core minimal APIs or controller-based — either is
  acceptable; choose one per project and do not mix
- **Forbidden packages**: MediatR, any mediator/dispatcher that hides the call graph
- **Permitted cross-cutting packages**: FluentValidation (validation), Serilog
  (logging), and standard BCL/ASP.NET Core features
- **Testing**: xUnit; integration tests MUST use `WebApplicationFactory<T>`;
  unit tests target slice handlers directly without spinning up the host

## Development Workflow

- Each experiment or feature lives in a dedicated feature branch named
  `NNN-short-description` (sequential numbering per `init-options.json`).
- A slice is considered complete only when:
  1. The endpoint is reachable and returns the expected response.
  2. At least one happy-path integration test passes.
  3. No MediatR or cross-layer references exist in the slice folder.
- Code review MUST verify that no horizontal layer was introduced or widened without
  a documented justification in the PR description.
- Commits SHOULD be atomic per task; use conventional commit messages
  (`feat:`, `fix:`, `test:`, `refactor:`, `docs:`).

## Governance

This constitution governs all development decisions within the ExpChannels experiment.
It supersedes any implicit conventions or framework defaults where they conflict.

**Amendment procedure**: Any change to a principle requires (1) a PR that updates
this file, (2) a brief rationale comment in the PR description, and (3) approval
before merging. Governance-section-only changes (dates, wording) require no approval
beyond the author.

**Versioning policy** (semantic):
- MAJOR — a principle is removed or its non-negotiable rule is redefined incompatibly.
- MINOR — a new principle or mandatory section is added.
- PATCH — clarifications, wording, typo fixes.

**Compliance review**: Every PR description MUST include a one-line "Constitution
Check" noting which principles were verified (e.g., "✅ I, II, III — no mediator,
channels used for async, no new abstractions").

**Version**: 1.0.0 | **Ratified**: 2026-06-02 | **Last Amended**: 2026-06-02
