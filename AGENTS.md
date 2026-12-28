# Agent Instructions

Instructions for AI coding agents and automated contributors working in
this repository.

## 1. Before making changes

- Read `AI_CONTEXT.md`.
- Read the relevant sections of `docs/REQUIREMENTS.md` and
  `docs/DECISIONS.md`.
- Read `docs/ARCHITECTURE.md` before proposing structural changes.
- Check `docs/PROGRESS.md` for the actual implementation status.
- Inspect the existing repository before assuming a framework, package
  manager, folder structure or command.

## 2. Project boundaries

This repository documents a proposed unified commerce management
platform.

The product direction is confirmed at a broad level. Detailed customer
scope, marketplace choice, integration strategy, inventory policy and
technology stack remain unresolved unless updated in the decision log.

Do not turn proposals into requirements without approval.

## 3. Requirements discipline

- Associate implementation work with a requirement ID where one exists.
- Do not invent acceptance criteria or business rules.
- Ask for clarification when a requirement is ambiguous and the
  ambiguity affects correctness or security.
- Keep out-of-scope functionality out of the implementation.
- Record new decisions in `docs/DECISIONS.md`.

## 4. Architecture discipline

- Prefer simple, understandable designs.
- The modular monolith is a proposal, not yet a confirmed
  stack-dependent implementation decision.
- Keep marketplace-specific mapping and API behaviour isolated from core
  business rules.
- Do not introduce distributed services or infrastructure without a
  concrete requirement.
- Treat inventory updates and order ingestion as correctness-sensitive
  workflows.
- Preserve external marketplace identifiers.
- Consider duplicate events, retries, timeouts and partial failures.
- Enforce business/workspace ownership on the server side.

## 5. Security and data handling

- Never commit secrets, access tokens, passwords, private keys or
  production customer data.
- Do not log credentials or sensitive personal information.
- Do not weaken authentication or authorisation to make a demo work.
- Do not assume frontend checks provide security.
- Use synthetic data for demos unless the project owner explicitly
  authorises another approach.
- Do not collect or store payment card credentials as part of an
  educational marketplace-management prototype.

## 6. Code quality expectations (when implementation is authorised)

- Keep modules cohesive and responsibilities explicit.
- Prefer readable code over clever abstractions.
- Validate untrusted input at system boundaries.
- Handle errors explicitly; do not silently discard failed operations.
- Add tests for business rules and failure cases.
- Avoid unnecessary dependencies.
- Explain non-obvious design choices.
- Update documentation when behaviour or decisions change.

## 7. Marketplace integration discipline

- Verify current official marketplace documentation before relying on an
  endpoint, permission, webhook or capability.
- Do not assume API access is available to every seller or developer.
- Do not fabricate API responses or claim a simulated connector is a
  live integration.
- Make test and simulated modes clearly distinguishable from production
  connections.
- Account for rate limits, token expiry, duplicate notifications and
  uncertain request outcomes.

## 8. Documentation discipline

- `README.md`: project introduction and repository orientation.
- `AI_CONTEXT.md`: compact project context and factual boundaries.
- `AGENTS.md`: contributor and coding-agent instructions.
- `docs/REQUIREMENTS.md`: what the product should do.
- `docs/ARCHITECTURE.md`: how the proposed system is structured.
- `docs/TECH_STACK.md`: technology alternatives and selected
  technologies, if any.
- `docs/BEST_PRACTICES.md`: engineering standards.
- `docs/DECISIONS.md`: decision records and status.
- `docs/ROADMAP.md`: planned stages.
- `docs/PROGRESS.md`: what has actually happened.

Do not duplicate large sections across files. Link to the source
document instead.

## 9. Completion claims

Never mark a feature complete because code was generated. Completion
requires implementation, appropriate verification and an updated
progress record.

When reporting work, distinguish: - Implemented - Tested - Partially
implemented - Simulated - Blocked - Not started

## 10. Scope control

The initial development target is one month for an individual developer
with a limited hosting budget. Flag scope that threatens this
constraint. Do not solve scope pressure by silently omitting security,
data integrity or required validation.
