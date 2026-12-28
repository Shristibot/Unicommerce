# AI Context

This file gives AI assistants a concise, reliable understanding of the
project. Read it before proposing changes.

## Project identity

The project is a proposed unified commerce management platform for
businesses that sell through multiple online marketplaces. It is
inspired by the category of products represented by Unicommerce, but it
is not intended to be a clone.

## Product problem

The working hypothesis is that multi-marketplace sellers face fragmented
workflows for product listings, inventory, orders and related
operations. The initial customer segment and most painful problem have
not been validated.

Do not present this hypothesis as established customer research.

## Confirmed facts

- The broad product direction is a unified commerce management platform.
- The intended users are businesses selling through multiple online
  marketplaces.
- The project is being planned by an individual developer.
- The initial version has a one-month target and a limited hosting
  budget.
- The developer wants to understand and explain the system rather than
  copy opaque implementation.
- No application functionality has been confirmed as implemented.

## Proposals, not confirmed decisions

- Modular monolith architecture.
- One frontend application, one backend application and one primary
  relational database.
- Marketplace adapter boundaries.
- Persistent background synchronisation jobs.
- Product, product variant, marketplace listing, inventory, stock
  movement, order and order-item entities.
- Starting with simulated marketplace data or one accessible real
  integration.

These proposals must not be described as approved decisions until
explicitly confirmed.

## Unresolved decisions

- Initial customer segment
- Initial geography and product categories
- First marketplace
- V1 integration approach: simulated, live, or hybrid
- Primary V1 workflow
- Technology stack
- Inventory model: shared stock, marketplace-specific stock, or central
  stock with allocations
- Hosting provider and exact budget
- Real-user onboarding timeline

## Product vocabulary

- **Business/workspace:** A seller organisation using the platform.
- **Marketplace account:** A connection between a business workspace and
  an external marketplace seller account.
- **Product:** The central catalogue record.
- **Product variant:** A sellable variation, such as a size or colour,
  usually associated with a SKU.
- **Marketplace listing:** A marketplace-specific representation of a
  central product or variant.
- **Inventory:** The platform’s record of stock availability.
- **Stock movement:** A recorded change to inventory.
- **Order:** An order imported from or associated with a sales channel.
- **Sync job:** A tracked unit of work that exchanges or reconciles
  information with an external system.

## Instructions to AI assistants

1.  Do not invent requirements, user research, API access, credentials,
    integrations, completed features, metrics or deployment details.
2.  Clearly label suggestions as suggestions and assumptions as
    assumptions.
3.  Preserve unresolved questions; ask before making consequential
    decisions.
4.  Do not select technologies unless the user explicitly asks for
    technology investigation or confirms a stack.
5.  Do not introduce microservices, Kubernetes, event streaming
    platforms or other infrastructure without a demonstrated
    requirement.
6.  Treat inventory correctness, duplicate event handling, tenant
    isolation and credential security as important design concerns.
7.  Do not assume every marketplace exposes the same APIs, fields,
    events or permissions.
8.  Do not claim a marketplace integration is possible until its current
    official API documentation and access requirements have been
    checked.
9.  Do not claim features are implemented unless the repository and
    tests demonstrate that they are.
10. Keep documentation files focused on their stated purpose. Avoid
    copying entire sections between documents.
11. Do not generate or modify application functionality when the task is
    documentation-only.
12. When implementation is later authorised, explain design decisions in
    terms the project owner can understand.

## Source of truth

- Product requirements: `docs/REQUIREMENTS.md`
- Architecture: `docs/ARCHITECTURE.md`
- Technology investigation: `docs/TECH_STACK.md`
- Engineering practices: `docs/BEST_PRACTICES.md`
- Decision status: `docs/DECISIONS.md`
- Delivery plan: `docs/ROADMAP.md`
- Current status: `docs/PROGRESS.md`

If documents conflict, flag the conflict rather than silently choosing
one.
