# Roadmap

**Status:** Proposed sequence; dates and scope are not commitments  
**Planning constraint:** Individual developer; one-month initial-version
target; limited hosting budget.

## Guiding approach

The roadmap is gated by discovery and validation. A feature should not
enter implementation solely because it appeared in an early candidate
requirements list.

## Stage 0 — Product discovery

**Status:** In progress

Goals: - Select the initial customer segment. - Interview representative
sellers. - Understand current workflows and workarounds. - Identify the
most painful and valuable problem. - Examine existing products and
alternatives. - Select the primary V1 workflow.

Exit criteria: - A specific initial user segment is documented. - The
problem is supported by user evidence. - The V1 outcome is defined. -
Major assumptions and risks are recorded.

## Stage 1 — Requirements and architecture baseline

**Status:** Drafting

Goals: - Approve V1 functional scope. - Finalise acceptance criteria. -
Resolve marketplace integration scope. - Decide inventory allocation and
order lifecycle rules. - Select the technology stack after
investigation. - Review security, data and hosting constraints.

Exit criteria: - Requirements are prioritised and approved. -
Architecture is consistent with approved requirements. - Technology
choices have documented trade-offs. - Critical external API access
assumptions have been checked.

## Stage 2 — Initial V1 development

**Status:** Not started

Candidate scope, subject to approval: - Business workspace and
authentication. - Central product catalogue. - Product variants and
SKUs. - Inventory management. - A focused order workflow. - Simulated
marketplace data or one live integration if access is available. - Basic
synchronisation status and failure visibility.

Exit criteria: - One agreed end-to-end workflow works. - Business data
is access-controlled. - Core business rules have tests. - Failure states
are visible. - Setup and operating instructions are documented.

## Stage 3 — Validation

**Status:** Not started

Goals: - Test with representative sellers. - Observe whether the
workflow solves the selected problem. - Record usability issues and
missing capabilities. - Measure the agreed outcome. - Prioritise fixes
based on evidence.

Exit criteria: - Feedback is documented. - Critical defects are
addressed or explicitly accepted. - The next release is based on
observed needs.

## Stage 4 — Incremental expansion

**Status:** Future / not committed

Potential areas: - Additional live marketplace integrations. - Listing
publication and update workflows. - More complete inventory
synchronisation. - Cancellations and returns. - Settlement
reconciliation. - Reporting and exports. - Team permissions. - More
robust operational monitoring.

Each capability requires separate validation and prioritisation.

## Scope guardrails

- Do not attempt all marketplace integrations in the first month.
- Do not promise live integrations before verifying API access and
  approval requirements.
- Do not add microservices or complex infrastructure without a
  demonstrated need.
- Do not treat simulated data as production integration.
- Do not sacrifice tenant isolation or inventory correctness to meet a
  date.
