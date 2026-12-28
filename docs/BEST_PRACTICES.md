# Engineering Best Practices

**Status:** Proposed project standards  
**Applies when:** Implementation is authorised

## 1. General principles

- Prefer readable, understandable code.
- Keep each module responsible for a cohesive business capability.
- Avoid abstractions without a demonstrated need.
- Keep business rules separate from marketplace-specific API details.
- Make important behaviour observable and testable.
- Explain non-obvious trade-offs in documentation.

## 2. Requirements traceability

- Link significant implementation work to requirement IDs.
- Keep acceptance criteria testable.
- Do not silently change business rules.
- Update requirements and decision records when approved scope changes.
- Mark simulated functionality clearly.

## 3. Data integrity

- Define uniqueness rules for internal and external identifiers.
- Use database constraints for invariants that must always hold.
- Treat order ingestion as potentially duplicated.
- Make inventory changes atomic and auditable.
- Keep stock movement history.
- Define transaction boundaries for order and inventory operations.
- Do not assume external API calls participate in local database
  transactions.

## 4. Multi-tenant security

- Scope every business-owned operation to an authorised workspace.
- Enforce permissions on the backend.
- Do not rely on frontend visibility controls.
- Test attempts to access another business’s records.
- Avoid leaking sensitive information in errors and logs.

## 5. Marketplace integrations

- Verify API behaviour against current official provider documentation.
- Isolate provider-specific request/response mapping.
- Handle authentication expiry and permission revocation.
- Respect rate limits and provider retry guidance.
- Expect duplicate events and out-of-order updates.
- Treat network timeouts as potentially uncertain outcomes.
- Preserve provider identifiers and useful error details.
- Do not represent simulated data as a live integration.

## 6. Background work

- Persist job status where losing the job would lose business work.
- Make retries bounded and observable.
- Use backoff where appropriate.
- Ensure repeated processing is safe.
- Provide a way to identify and recover stuck or failed jobs.
- Avoid holding ordinary user requests open for long external
  operations.

## 7. Security and privacy

- Never commit secrets or access tokens.
- Keep secrets out of logs and error messages.
- Use least-privilege access.
- Protect credentials at rest and in transit.
- Define data retention and deletion behaviour.
- Use synthetic data for development and demonstrations.
- Do not collect payment card credentials for this project without a
  separately justified and compliant scope.

## 8. Testing expectations

When implementation begins, test at multiple levels:

- Unit tests for business rules and validation.
- Integration tests for database behaviour.
- Contract or adapter tests for marketplace mappings.
- API tests for authentication and authorisation.
- Failure tests for timeouts, retries and duplicate events.
- Concurrency tests for inventory-sensitive operations.
- End-to-end tests for the primary seller workflow.

A passing happy-path test is not sufficient evidence for inventory or
order correctness.

## 9. Observability

- Record meaningful operational events.
- Include correlation identifiers where useful.
- Track synchronisation outcomes and retry counts.
- Avoid logging credentials or unnecessary personal data.
- Make failures actionable rather than silently swallowing them.

## 10. Documentation and change management

- Keep setup instructions aligned with the actual repository.
- Record consequential architectural decisions.
- Update the progress log only with verified work.
- Document external API assumptions and source links.
- Review dependency and provider changes before upgrading.

## 11. Scope management

- Deliver one complete, validated workflow before adding many partial
  features.
- Defer infrastructure that does not solve a current requirement.
- Prefer a small number of well-understood dependencies.
- Flag work that threatens the one-month initial target.
