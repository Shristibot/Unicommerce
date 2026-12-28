# Architecture

**Status:** Conceptual proposal; not implementation-approved  
**Version:** 0.1

## 1. Purpose

Describe a simple system structure capable of supporting a future V1 of
the unified commerce management platform. This document is
technology-independent. The technology stack has not been selected.

## 2. Architectural goals

- Support a manageable initial release for one developer.
- Keep business capabilities separated into understandable modules.
- Isolate marketplace-specific behaviour.
- Protect business/workspace data.
- Preserve order and inventory correctness.
- Allow additional marketplace adapters to be introduced later.
- Avoid infrastructure that is not justified by V1 requirements.

## 3. Proposed architectural style

**Modular monolith.**

Proposed deployment units:

- One frontend application.
- One backend application containing cohesive business modules.
- One primary relational database.
- A background worker or worker process for longer-running
  synchronisation tasks, using the same application code where
  practical.

This is a proposal. It does not require microservices.

## 4. High-level components

``` text
Business users
      |
      v
Frontend application
      |
      v
Backend application
  |-- Identity and workspace
  |-- Catalogue
  |-- Marketplace integration
  |-- Inventory
  |-- Orders
  |-- Synchronisation
  |-- Reporting
  |-- Shared validation, permissions and audit services
      |
      +------ Primary database
      |
      +------ Background worker
                    |
                    v
             Marketplace APIs
```

## 5. Component responsibilities

| Component               | Responsibility                                                           |
|-------------------------|--------------------------------------------------------------------------|
| Frontend                | Present workflows and collect user actions                               |
| Identity/workspace      | User identity, business membership and access checks                     |
| Catalogue               | Central products, variants and SKUs                                      |
| Marketplace integration | Account connections, external identifiers, mapping and API communication |
| Inventory               | Available stock, reservation policy and stock movements                  |
| Orders                  | Order ingestion, order details and lifecycle                             |
| Synchronisation         | Persistent jobs, retries, status and reconciliation                      |
| Reporting               | Read-oriented business summaries                                         |
| Shared services         | Validation, authorisation, audit and error handling                      |

The frontend must not be trusted to enforce access control. Backend
operations must verify the authenticated user’s business membership and
permissions.

## 6. Proposed module boundaries

- Orders request stock changes through the inventory module’s defined
  operations.
- Marketplace adapters translate external formats; they do not own core
  inventory or order business rules.
- Catalogue owns central product and variant information.
- Marketplace listing data is distinct from the central product record.
- Reporting reads business data but does not modify transactional
  records.
- Synchronisation owns job state and retry tracking.

These are logical modules, not separate network services.

## 7. Conceptual data model

### Entities

| Entity             | Purpose                                      |
|--------------------|----------------------------------------------|
| User               | Authentication identity                      |
| Business           | Seller workspace                             |
| BusinessUser       | Membership and role                          |
| MarketplaceAccount | External seller account connection           |
| Product            | Central catalogue record                     |
| ProductVariant     | Sellable size/colour/etc. variation          |
| MarketplaceListing | Marketplace-specific representation          |
| Inventory          | Current stock record                         |
| StockMovement      | Historical stock change                      |
| CustomerOrder      | Imported or associated order                 |
| OrderItem          | Product/variant and quantity within an order |
| SyncJob            | Trackable synchronisation operation          |
| AuditLog           | Important actor/action history               |

### Relationships

``` text
Business 1---many BusinessUser many---1 User
Business 1---many MarketplaceAccount
Business 1---many Product
Product 1---many ProductVariant
Product 1---many MarketplaceListing
MarketplaceAccount 1---many MarketplaceListing
ProductVariant 1---many Inventory
ProductVariant 1---many StockMovement
Business 1---many CustomerOrder
MarketplaceAccount 1---many CustomerOrder
CustomerOrder 1---many OrderItem
ProductVariant 1---many OrderItem
MarketplaceAccount 1---many SyncJob
Business 1---many AuditLog
```

This is a conceptual model. Exact cardinalities, deletion rules,
uniqueness constraints and inventory granularity require validation.

### Important modelling considerations

- Product and product variant should be distinct concepts.
- Marketplace listing data should not be forced into the central product
  record.
- Preserve external marketplace identifiers.
- Scope business-owned data to its business.
- Use stock movements to explain inventory changes.
- Define order and inventory transactions so duplicate events cannot
  repeat their effects.

## 8. Request lifecycles

### Product creation

1.  User submits product information.
2.  Backend authenticates the user.
3.  Backend checks workspace access.
4.  Catalogue validates product information.
5.  Product and variants are persisted.
6.  Backend returns the result.
7.  Frontend displays the saved product.

### Marketplace listing submission

1.  User selects a product and marketplace account.
2.  Backend checks account and workspace permissions.
3.  Integration module maps central data to marketplace-specific fields.
4.  Marketplace-specific validation runs.
5.  External submission is attempted.
6.  External response or uncertain outcome is recorded.
7.  Listing status is displayed.

A local product record must not be treated as proof of external
publication.

### Order ingestion

1.  An external order is received through an available webhook or
    polling mechanism.
2.  Source account and payload are validated.
3.  The external order identifier is checked for duplication.
4.  Order data is mapped to the internal model.
5.  Order and applicable inventory effects are handled consistently.
6.  A stock movement and processing record are retained.
7.  Any required external stock update is queued.
8.  Failures remain visible for retry or reconciliation.

The exact lifecycle depends on marketplace capabilities and the approved
stock policy.

## 9. Failure scenarios and expected handling

| Scenario                      | Expected architectural behaviour                                    |
|-------------------------------|---------------------------------------------------------------------|
| Marketplace unavailable       | Record failure and retry safely where appropriate                   |
| Duplicate webhook/event       | Idempotent processing; no duplicate order or stock effect           |
| Expired token                 | Mark connection as requiring reauthorisation                        |
| Rate limit                    | Respect provider guidance and retry policy                          |
| Worker interruption           | Persist job state so work can resume or be reconciled               |
| External timeout              | Treat outcome as potentially unknown; reconcile before unsafe retry |
| Listing rejection             | Store status and useful provider error details                      |
| Concurrent orders             | Apply an atomic stock policy and prevent unintended overselling     |
| Database outage               | Fail safely; restore using documented backup/recovery procedures    |
| Cross-business access attempt | Reject at the backend authorisation boundary                        |

## 10. Architectural risks

1.  Marketplace API access may be unavailable or restricted.
2.  Marketplace product schemas and order lifecycles differ.
3.  Inventory semantics may differ between channels.
4.  Multi-tenant data leakage would be critical.
5.  External request timeouts can create uncertain outcomes.
6.  A broad end-to-end scope may exceed one developer’s one-month
    capacity.
7.  Marketplace API changes create ongoing maintenance work.

## 11. Complexity to avoid in V1

Unless a validated requirement justifies them, avoid:

- Microservices
- Kubernetes
- Multiple primary databases
- Distributed event-streaming infrastructure
- Dedicated analytics warehouse
- Complex distributed caching
- AI categorisation and forecasting
- Multiple live marketplace integrations at once

A persistent, observable background-job mechanism may still be
appropriate because external synchronisation is not a simple synchronous
request.

## 12. Unresolved architecture decisions

- Final frontend/backend deployment arrangement
- Technology stack and database choice
- First marketplace and supported API capabilities
- Webhook versus polling availability
- Inventory reservation, deduction and release policy
- Inventory allocation across marketplaces
- Order status mapping
- Credential storage and rotation approach
- Background job execution and recovery mechanism
- Data retention, backup and recovery objectives
- Expected initial scale and performance targets

## 13. Approval status

This document is a conceptual architecture proposal. It must be updated
after the project owner confirms V1 scope, marketplace integration
strategy, inventory policy and technology stack.
