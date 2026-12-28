# Decision Log

**Status:** Initial baseline  
**Purpose:** Record confirmed decisions separately from proposals and
open questions.

## 1. Status definitions

- **Confirmed:** Explicitly agreed by the project owner.
- **Proposed:** Recommended but not approved.
- **Open:** No decision has been made.
- **Superseded:** Replaced by a later decision.

## 2. Confirmed decisions

### D-001 — Product direction

- **Status:** Confirmed
- **Decision:** Explore and build a unified commerce management platform
  for businesses selling across multiple online marketplaces.
- **Context:** The project owner selected the unified commerce platform
  direction inspired by Unicommerce.
- **Implication:** Product discovery and requirements should focus on
  multi-channel commerce operations.
- **Date:** 2026-12-28

### D-002 — Project working constraints

- **Status:** Confirmed
- **Decision:** Plan for an individual developer, a one-month initial
  version target, limited hosting budget and continued development after
  the initial version.
- **Implication:** Prefer a manageable initial scope and avoid
  unnecessary operational complexity.
- **Date:** 2026-12-28

## 3. Proposals — not approved

### P-001 — Modular monolith

- **Status:** Proposed
- **Proposal:** Use a modular monolith with clear business boundaries.
- **Reason:** Lower operational burden than microservices for an
  individual developer.
- **Revisit when:** Validated scale, team size or independent deployment
  needs justify service separation.

### P-002 — Relational data model

- **Status:** Proposed
- **Proposal:** Use a primary relational database for business, product,
  listing, inventory and order records.
- **Reason:** The domain contains relationships and transactional
  integrity requirements.
- **Revisit when:** Data access patterns and selected stack are
  investigated.

### P-003 — Marketplace adapter boundary

- **Status:** Proposed
- **Proposal:** Isolate provider-specific API communication and mapping
  behind adapters.
- **Reason:** Marketplace APIs and data models differ.
- **Revisit when:** The first marketplace and its official API
  capabilities are known.

### P-004 — Background synchronisation jobs

- **Status:** Proposed
- **Proposal:** Use persistent, observable background jobs for external
  synchronisation and retries.
- **Reason:** External operations may be slow, fail or need retry.
- **Revisit when:** Integration approach and hosting capabilities are
  known.

## 4. Open decisions

| ID    | Decision needed                            | Why it matters                                         |
|-------|--------------------------------------------|--------------------------------------------------------|
| O-001 | Initial customer segment                   | Determines workflows, usability and product scope      |
| O-002 | Initial geography and product category     | Narrows research and integration needs                 |
| O-003 | Primary V1 problem/workflow                | Determines the minimum useful product                  |
| O-004 | First marketplace                          | Determines API research and integration scope          |
| O-005 | Simulated, live or hybrid V1 integrations  | Changes implementation and delivery risk               |
| O-006 | Technology stack                           | Determines implementation and deployment approach      |
| O-007 | Inventory allocation model                 | Affects data model and stock correctness               |
| O-008 | Stock reservation/deduction/release policy | Affects order lifecycle and concurrency                |
| O-009 | User roles and permissions for V1          | Affects identity and authorisation scope               |
| O-010 | Hosting provider and monthly ceiling       | Affects deployment and worker options                  |
| O-011 | Real-user onboarding timing                | Affects security, support and reliability requirements |

## 5. Decision record template

For future decisions, add:

- **ID:**
- **Title:**
- **Status:**
- **Date:**
- **Context:**
- **Decision:**
- **Alternatives considered:**
- **Consequences and trade-offs:**
- **Evidence/source:**
- **Revisit conditions:**
