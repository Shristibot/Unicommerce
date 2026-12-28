# Technology Stack Investigation

**Status:** Not selected  
**Version:** 0.1

## 1. Purpose

Track technology choices for the unified commerce management platform.
No technology is currently confirmed as the project’s selected stack.

## 2. Selection constraints

- Individual developer
- One-month initial-version target
- Limited hosting budget
- Long-term continued development
- Code must remain understandable to its owner
- Marketplace API integrations and background synchronisation may be
  required

## 3. Candidate layers and alternatives

The alternatives below are investigation candidates, not endorsements or
confirmed decisions.

| Layer                 | Candidate alternatives                                     | Investigation criteria                                                      |
|-----------------------|------------------------------------------------------------|-----------------------------------------------------------------------------|
| Frontend              | React with a separate app; Next.js                         | Learning curve, dashboard needs, deployment and rendering requirements      |
| Backend               | Node.js with Express; NestJS; Python with FastAPI          | Familiarity, API structure, validation, maintainability and background work |
| Database              | PostgreSQL; MySQL; MongoDB                                 | Relational integrity, transactions, reporting and data relationships        |
| Authentication        | Managed authentication; application-managed authentication | Cost, security responsibility, integration and vendor dependence            |
| Background processing | Database-backed jobs; managed queue; Redis-backed queue    | Durability, retries, operational burden and hosting cost                    |
| File storage          | Managed object storage; provider storage service           | Cost, access control, image delivery and portability                        |
| Hosting               | Managed application platform; VPS                          | Price, deployment simplicity, worker support, backups and monitoring        |
| Monitoring            | Host-provided logs; external error monitoring              | Cost, visibility and data sensitivity                                       |

## 4. Decision criteria

Evaluate each candidate against:

1.  Requirement fit
2.  Developer familiarity
3.  Development time
4.  Operational complexity
5.  Hosting and ongoing cost
6.  Documentation quality
7.  Security model
8.  Portability and lock-in
9.  Compatibility with other selected components
10. Ability to explain and maintain the solution

## 5. Current technology status

| Layer                            | Selected technology | Status |
|----------------------------------|---------------------|--------|
| Frontend                         | None                | Open   |
| Backend                          | None                | Open   |
| Database                         | None                | Open   |
| Authentication                   | None                | Open   |
| Marketplace integration approach | None                | Open   |
| Background processing            | None                | Open   |
| File storage                     | None                | Open   |
| Hosting                          | None                | Open   |
| Monitoring                       | None                | Open   |

## 6. Investigation requirements

Before a technology is selected:

- Check official documentation for supported versions and compatibility.
- Check current pricing and free-tier restrictions on official pricing
  pages.
- Confirm whether the platform supports background workers and
  persistent storage where required.
- Check regional availability and relevant data-handling terms.
- Check marketplace API requirements independently; a technology choice
  does not guarantee marketplace access.
- Record the reason for the choice and the conditions under which it
  should be revisited.

## 7. Decisions still required

- Does the developer prefer JavaScript/Node.js or Python for backend
  work?
- Is a separate frontend and backend application preferable?
- Which relational database best fits the data model and developer
  familiarity?
- Is managed authentication worth the recurring cost and vendor
  dependency?
- What persistent job mechanism fits the hosting budget?
- Which hosting provider supports the required application and worker
  processes?
- What is the maximum monthly hosting budget?

## 8. Decision record

No stack decision has been approved. Once selected, record the
alternatives, evidence, trade-offs and date in `DECISIONS.md`.
