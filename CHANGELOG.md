# Changelog

All notable changes to the Contracts API are documented here.

## Unreleased

### Breaking changes (attachments are now binary)

Attachment content used to travel as a string inside a JSON envelope, which meant every byte was carried as text, and
that reading a contract's metadata dragged the file content along with it. Content is now uploaded and downloaded as
raw binary, and metadata is a separate concern from the bytes. **Every attachment endpoint changed shape.**

|                           Before                            |                                                  After                                                   |
|-------------------------------------------------------------|----------------------------------------------------------------------------------------------------------|
| `POST /attachments` — `application/json`, `Attachment` body | `POST /attachments` — `multipart/form-data` with an `attachment` JSON part and a `file` binary part      |
| `PUT /attachments/{id}` — replaces metadata *and* content   | `PATCH /attachments/{id}` — `application/json`, metadata only; returns `204`                             |
| `GET /attachments/{id}` — JSON, content as a string         | `GET /attachments/{id}` — the raw bytes, with `Content-Type`, `Content-Disposition` and `Content-Length` |
| *(no equivalent)*                                           | `GET /attachments` — the metadata of every attachment on the contract                                    |

- **The `Attachment` and `AttachmentData` schemas are gone.** `AttachmentMetadata` is now the only attachment schema.
- **Content is immutable once uploaded.** There is no longer any way to replace the bytes of an existing attachment;
  delete it and create a new one. `PATCH` only touches `category`, `filename`, `mimeType` and `note`, and ignores
  blank values so that a patch cannot blank out a required field.
- **New read-only `hash` field on `AttachmentMetadata`** — the lower-case hex encoded SHA-256 of the raw content. It
  lets a client confirm an upload round-tripped intact, and lets other services recognize the same file without
  transferring it.
- **Downloads are never rendered in the browser.** The response carries `Content-Disposition: attachment` and
  `X-Content-Type-Options: nosniff`, since the mime type is client-supplied.

There are no attachments in any environment, so nothing is migrated or converted — any attachment stored through the
previous API would have to be uploaded again.

### Breaking changes (billing party validation tightened)

Requests that were previously accepted may now be rejected with **HTTP 400 Bad Request**. The request/response
**schema is unchanged** — only the set of accepted values has been narrowed. Contract-sourced billing records are
always created as type `EXTERNAL` by BillingDataCollector, so the full set of "mandatory for EXTERNAL billing
record" constraints applies to every contract we send. The affected contracts were failing downstream
(BillingPreprocessor `400`, or a BillingDataCollector `500` when the address was missing entirely); they are now
rejected at creation, update and patch instead.

New constraints on `POST`, `PUT` and `PATCH /{municipalityId}/contracts`, applying when both
`invoicing.invoiceInterval` and `invoicing.invoicedIn` are set (the same condition that already governs the
`PRIMARY_BILLING_PARTY` name rule):

- **`stakeholders[].partyId`** — the `PRIMARY_BILLING_PARTY` stakeholder must have a non-blank `partyId`.
  BillingDataCollector never populates `recipient.legalId`, so `partyId` is the only identifier that can satisfy
  billing's "mandatory for EXTERNAL billing record if legalId is null".
- **`stakeholders[].address`** — the `PRIMARY_BILLING_PARTY` stakeholder must have an `address` carrying non-blank
  `streetAddress`, `postalCode` and `town`. These become `addressDetails.street`, `.postalCode` and `.city` on the
  billing record; without them billing rejects it with "Street, postal code and city must all be present in
  recipient.addressDetails for EXTERNAL billing record". `careOf`, `country`, `attention` and `type` remain optional.

### Other behavioural changes

- **Only the first `PRIMARY_BILLING_PARTY` is validated.** All billing party rules — including the pre-existing name
  rule — are now evaluated against the *first* stakeholder carrying the role, since that is the one
  BillingDataCollector maps to `recipient`. Previously a contract passed if *any* billing party had a usable name, so
  a contract with several billing parties whose first one was unusable was accepted and then rejected downstream.
  Contracts with a single `PRIMARY_BILLING_PARTY` (the normal case) are unaffected.
- **`endDate` may now be set or changed to a date in the past.** The rule introduced in 9.0 that rejected a new or
  changed `endDate` before today's date is removed, so that a contract termination (e.g. from a MEX
  uppsägningsärende) can be backdated on `POST`, `PUT` and `PATCH /{municipalityId}/contracts`.
- **`extension` is now returned for every contract type except `PURCHASE_AGREEMENT`.** `GET` previously only
  returned `extension` for `LEASE_AGREEMENT`, although it could be set for every type but purchase agreements. As a
  consequence a client doing `GET` followed by `PUT` on e.g. an `OBJECT_LEASE` silently cleared the contract's
  extension. `LAND_LEASE_PUBLIC`, `SHORT_TERM_LEASE_AGREEMENT`, `OBJECT_LEASE`, `LEASEHOLD` and
  `MAINTENANCE_AGREEMENT` now return `extension` as well. Contracts of these types that have no extension set return
  `unit` with its default value `DAYS`, the same way `LEASE_AGREEMENT` always has.

## 10.0 — 2026-06-08

### Breaking changes (contract versioning removed)

Contracts are no longer versioned — each contract is now a single, mutable record instead of an append-only chain of
versions. The endpoints for creating, reading, updating, patching and deleting a contract are otherwise unchanged.

- **`version` removed from responses** — the read-only `version` field is gone from every contract payload
  (`GET /{municipalityId}/contracts` and `GET /{municipalityId}/contracts/{contractId}`).
- **`?version=` query parameter removed** — `GET /{municipalityId}/contracts/{contractId}` no longer accepts a
  `version` parameter; it always returns the current contract. (Previous versions are no longer retained.)
- **`POST /{municipalityId}/contracts/{contractId}/diff` removed** — version comparison no longer exists.
- **`PUT` updates in place** — `PUT /{municipalityId}/contracts/{contractId}` now replaces the existing contract
  instead of creating a new version. `PATCH` continues to apply a partial update in place. Both keep the same
  `contractId`.
- **Contract `type` is now mutable** — both `PUT` and `PATCH` can change a contract's `type`. Previously the type was
  fixed after creation (a `PATCH` carrying a new `type` was silently ignored). Changing the type re-runs the
  type-specific business rules, which may remove attributes not applicable to the new type.

### Data / operations

- Migration `V1_17` collapses each contract to its latest version (older versions and their child rows are deleted —
  **irreversible**), drops the `version` column and the `(contract_id, version)` unique constraint, and adds a
  `(municipality_id, contract_id)` unique constraint.

## 9.0 — 2026-06-01

### Breaking changes (request validation tightened)

Requests that were previously accepted may now be rejected with **HTTP 400 Bad Request**. The request/response
**schema is unchanged** — only the set of accepted values has been narrowed. These contracts were producing
failed billing downstream (BillingPreprocessor `400` / open circuit breaker); they are now rejected at creation,
update and patch instead.

New constraints on `POST`, `PUT` and `PATCH /{municipalityId}/contracts`:

- **`fees.additionalInformation`** — each entry must be non-blank and between **1 and 30** characters
  (`@NotBlank` + `@Size(min = 1, max = 30)`). Used as invoice row descriptions downstream.
- **Fee index fields** — `fees.indexType`, `fees.indexYear` and `fees.indexNumber` are all-or-nothing: if any is
  set, all must be set and `indexNumber` must be greater than `0`.
- **`PRIMARY_BILLING_PARTY`** — when both `invoicing.invoiceInterval` and `invoicing.invoicedIn` are set, at least
  one stakeholder must have the `PRIMARY_BILLING_PARTY` role, and that billing party must have a usable recipient
  name (an organization name, or both a first and last name) — otherwise billing rejects the record with
  "recipient must either have an organization name or a first and last name defined".
- **`propertyDesignations`** — a designation that is sent in must have a real `name`: a whitespace-only name is
  rejected, an empty-string name is silently dropped (no element persisted), and a missing/`null` name is likewise
  dropped. Designations are never required, and there is no longer any requirement tied to `leaseType`.
- **`endDate`** — may not be **set or changed** to a date before today (today/future/`null` allowed). An unchanged
  endDate that is already in the past is still accepted, so contracts whose endDate has already passed (e.g.
  terminated ones) can still be updated.

### Other behavioural changes

- Blank strings are normalized on persist: a blank `externalReferenceId` and a blank `fees.indexType` are stored
  as `null`, and blank elements in `leasehold.additionalInformation` are dropped. Property designations with an
  empty or missing `name` are likewise dropped so that no blank designation rows are persisted.

### Data / operations

- Migration `V1_16` normalizes existing blank data (blank `external_reference_id` → `null`; blank
  `fee_additional_information` / `additional_information` rows removed).
- Existing contracts that violate the new rules but cannot be auto-corrected (missing billing party, partial index,
  recipient missing name/address, over-long descriptions) must be identified and corrected manually in test and
  production with domain knowledge.

