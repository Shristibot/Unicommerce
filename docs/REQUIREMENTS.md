# Requirements

**Status:** Draft; product discovery incomplete  
**Version:** 0.1

## 1. Purpose

Record the current product problem hypothesis, intended users, candidate
requirements, priorities, acceptance criteria and unresolved questions
for the unified commerce management platform.

## 2. Problem statement

Businesses selling through multiple online marketplaces may need to
manage product information, listings, inventory, orders and operational
reporting across separate marketplace interfaces. This fragmentation may
create repetitive work, inconsistent information, stock discrepancies
and a fragmented view of operations.

The proposed product would provide a central workspace for selected
commerce-management workflows.

**Validation status:** This is a hypothesis. No customer interviews or
measured pain points have been recorded in this project context.

## 3. Target users

### Confirmed at a broad level

Businesses that sell through multiple online marketplaces.

### Candidate segments — not selected

- Individual sellers, artisans and home-based businesses
- Growing direct-to-consumer brands
- Small and medium manufacturers
- Established ecommerce businesses

The first segment must be selected after discovery.

## 4. User roles — proposed

- Business owner
- Workspace administrator
- Catalogue manager
- Inventory manager
- Order manager
- Finance/reporting user

A single person may hold several responsibilities. Separate permissions
and role-based access are not yet confirmed requirements.

## 5. Functional requirements

The following are candidate requirements derived from the proposed
product direction. They are not all confirmed for V1. Priorities are
provisional MoSCoW recommendations and must be revisited after customer
discovery and V1 scope approval.

### MoSCoW definitions

- **Must:** Required for the agreed release scope.
- **Should:** Important, but the release can function without it.
- **Could:** Useful enhancement if time and resources permit.
- **Won’t (this release):** Explicitly excluded from the current
  release.

### Identity and workspace

| ID     | Candidate requirement                                    | Provisional priority |
|--------|----------------------------------------------------------|----------------------|
| FR-001 | A user can register and authenticate.                    | Must                 |
| FR-002 | A user can create a business workspace.                  | Must                 |
| FR-003 | An administrator can invite team members.                | Should               |
| FR-004 | An administrator can assign permissions to team members. | Should               |

### Marketplace connections

| ID     | Candidate requirement                                    | Provisional priority               |
|--------|----------------------------------------------------------|------------------------------------|
| FR-005 | A business can connect a supported marketplace account.  | Must, if live integration is in V1 |
| FR-006 | A user can view marketplace connection status.           | Must                               |
| FR-007 | An authorised user can disconnect a marketplace account. | Should                             |
| FR-008 | Integration failures are visible to an authorised user.  | Must                               |

### Product catalogue and listings

| ID     | Candidate requirement                                                                   | Provisional priority                 |
|--------|-----------------------------------------------------------------------------------------|--------------------------------------|
| FR-009 | A user can create a central product record.                                             | Must                                 |
| FR-010 | A user can edit a central product record.                                               | Must                                 |
| FR-011 | A product can hold relevant attributes such as SKU, name, description, size and colour. | Must                                 |
| FR-012 | A user can associate images with a product.                                             | Must                                 |
| FR-013 | A user can prepare a marketplace-specific listing from central product information.     | Must, if listing workflow is in V1   |
| FR-014 | Marketplace-specific mandatory fields are validated before submission.                  | Must, if listing submission is in V1 |
| FR-015 | Listing publication status and rejection information are visible.                       | Should                               |
| FR-016 | A user can bulk-import products.                                                        | Could                                |

### Inventory

| ID     | Candidate requirement                                                                    | Provisional priority              |
|--------|------------------------------------------------------------------------------------------|-----------------------------------|
| FR-017 | A business can maintain inventory records for sellable product variants.                 | Must                              |
| FR-018 | A user can view available inventory.                                                     | Must                              |
| FR-019 | Eligible order events can cause inventory changes according to an approved stock policy. | Must, if order ingestion is in V1 |
| FR-020 | Inventory changes can be synchronised to supported marketplaces.                         | Must, if live stock sync is in V1 |
| FR-021 | A user can configure low-stock alerts.                                                   | Could                             |
| FR-022 | A user can view inventory movement history.                                              | Should                            |

### Orders

| ID     | Candidate requirement                                                  | Provisional priority                |
|--------|------------------------------------------------------------------------|-------------------------------------|
| FR-023 | A user can view orders from supported connected channels in one place. | Must, if order aggregation is in V1 |
| FR-024 | An order retains its originating channel and external identifier.      | Must                                |
| FR-025 | A user can filter orders by status and channel.                        | Should                              |
| FR-026 | A user can view order details and line items.                          | Must                                |
| FR-027 | The platform can represent cancellations and returns.                  | Should                              |
| FR-028 | Supported order status updates are recorded.                           | Must, if order ingestion is in V1   |

### Finance and reporting

| ID     | Candidate requirement                                                         | Provisional priority |
|--------|-------------------------------------------------------------------------------|----------------------|
| FR-029 | A user can view a consolidated sales summary.                                 | Should               |
| FR-030 | A user can view available marketplace settlement information.                 | Should               |
| FR-031 | A user can compare expected and actual settlements where source data permits. | Could                |
| FR-032 | A user can view refunds and deductions where source data permits.             | Could                |
| FR-033 | A user can view consolidated sales information.                               | Should               |
| FR-034 | A user can filter reports by date and marketplace.                            | Should               |
| FR-035 | A user can export reports.                                                    | Could                |
| FR-036 | A user can view product-level performance.                                    | Could                |

## 6. Non-functional requirements

Targets below are proposals, not measured guarantees or approved
service-level commitments.

| ID      | Requirement / proposed target                                                                                           |
|---------|-------------------------------------------------------------------------------------------------------------------------|
| NFR-001 | Protect secrets and sensitive credentials; prevent unauthorised access.                                                 |
| NFR-002 | Authenticate users and enforce access control on the server.                                                            |
| NFR-003 | Consider 99.5% monthly availability as a future initial-production target, subject to hosting and monitoring decisions. |
| NFR-004 | Consider a two-second 95th-percentile response target for ordinary dashboard requests under a defined test load.        |
| NFR-005 | Support growth in businesses, products and orders without requiring an immediate redesign.                              |
| NFR-006 | Prevent duplicate external events from creating duplicate business transactions.                                        |
| NFR-007 | Make failed or delayed synchronisation observable and recoverable where possible.                                       |
| NFR-008 | Isolate each business’s data from other businesses.                                                                     |
| NFR-009 | Record important business changes for audit and troubleshooting.                                                        |
| NFR-010 | Keep the primary workflows understandable to non-technical sellers.                                                     |
| NFR-011 | Keep marketplace-specific integration logic maintainable independently.                                                 |
| NFR-012 | Define backup and recovery procedures before production use.                                                            |

## 7. Business rules — proposed

- **BR-001:** Every internal product has a unique internal identifier.
- **BR-002:** Each sellable variant is distinguishable, normally through
  a SKU within the relevant business.
- **BR-003:** Marketplace-specific listing attributes may differ from
  central catalogue attributes.
- **BR-004:** Inventory must not become negative through concurrent
  processing unless an explicitly approved business policy permits it.
- **BR-005:** Reprocessing the same external order event must not create
  a duplicate order or repeat its stock effect.
- **BR-006:** Stock reservation, deduction and release must follow an
  explicitly defined order lifecycle policy.
- **BR-007:** A listing must satisfy the relevant marketplace’s
  mandatory requirements before submission.
- **BR-008:** Business-owned records must be scoped to the authorised
  business workspace.
- **BR-009:** Gross sales, deductions, refunds and net settlement must
  not be conflated.
- **BR-010:** Failed synchronisation attempts must be observable and
  have a defined recovery path.

## 8. Acceptance criteria examples

These examples are proposed. They become binding acceptance criteria
only after the associated workflow is approved for a release.

### AC-01 — Marketplace connection (FR-005, FR-006)

- Given an authorised user and a supported marketplace connection flow,
- when the user completes the flow successfully,
- then the connection status is visible in the workspace.
- If authentication fails, the user sees an understandable failure
  state.
- Credentials and tokens are not exposed to unauthorised users.

### AC-02 — Product creation (FR-009 to FR-012)

- Given an authorised catalogue user,
- when they submit a product with required fields,
- then the product is persisted and receives a unique internal
  identifier.
- The product can subsequently be retrieved by an authorised user.

### AC-03 — Listing validation (FR-013, FR-014)

- Given a central product and a selected supported marketplace,
- when the user prepares a listing,
- then marketplace-specific required fields are validated.
- Missing mandatory fields are identified before submission.
- A failed marketplace response is not represented as a successful
  publication.

### AC-04 — Inventory update (FR-017 to FR-020)

- Given a variant with ten available units and an eligible order for two
  units,
- when the order is accepted under the approved stock policy,
- then available inventory reflects the correct resulting quantity.
- Reprocessing the same event does not apply the stock change twice.
- A failed external stock update remains visible for recovery.

The precise meaning of “available” and the reservation policy remain
open.

### AC-05 — Consolidated order view (FR-023 to FR-026)

- Given orders from supported connected channels,
- when an authorised user opens the order list,
- then orders are displayed in one view.
- Each order retains its source channel and external identifier.
- The user can inspect its line items.

## 9. Constraints

- Individual developer.
- One-month target for the initial version.
- Limited hosting budget; exact ceiling unresolved.
- Marketplace APIs have distinct access, permission, rate-limit and
  data-model constraints.
- Marketplace onboarding and approval may affect delivery.
- External systems can fail or respond asynchronously.
- Sensitive business and account data require protection.

## 10. Out of scope for the proposed initial release

Subject to final V1 approval:

- Building a new consumer marketplace
- Becoming a payment aggregator or processing card credentials
- Manufacturing and full supply-chain management
- Warehouse robotics and physical automation
- International marketplace expansion
- AI demand forecasting
- Advertising campaign management
- Native mobile applications
- Automated tax filing and full accounting
- Integrating every marketplace at launch

## 11. Assumptions to validate

- Target sellers use at least two sales channels.
- Fragmented workflows create meaningful operational pain.
- Sellers will trust and adopt an external management platform.
- Relevant marketplace API access can be obtained.
- A central catalogue can represent the target sellers’ products.
- Sellers value consolidated inventory and order workflows.
- Sellers can authorise the required marketplace permissions.

## 12. Open questions

1.  Which customer segment is the first target?
2.  Which geography and product category should be prioritised?
3.  Which workflow is most painful and valuable?
4.  Which marketplace should be investigated first?
5.  Will V1 use simulated integrations, a live integration, or a hybrid?
6.  Is the primary V1 workflow catalogue-first, inventory-first,
    order-first or end-to-end?
7.  What inventory allocation and reservation policy is required?
8.  Are multiple users and role-based permissions required in V1?
9.  Will real businesses be onboarded during the initial release?
10. What is the exact hosting budget?
11. What measurable outcome will demonstrate that V1 solves the problem?

## 13. Requirement status convention

- **Confirmed:** Explicitly agreed by the project owner.
- **Proposed:** Suggested for consideration; not approved.
- **Assumption:** Believed to be true but not validated.
- **Open:** Requires a decision or further evidence.
- **Out of scope:** Excluded from the stated release.
