[← Profile](../README.md)

# Contract operations and data quality

## Keep the agreement, evidence and owner together

As sole in-house counsel to a contractor, I built the review and approval workflow from scratch for about 50 contracts a month, with escalation by deal value. I tracked signed contracts through inspection, acceptance, invoicing and payment.

At a legal AI startup, I validated a migration of more than 10,000 contract records through field mapping and import checks. The working examples below show those checking and handoff methods on fictional records.

## Independent migration checks

The validator compares the XML source with a separately saved JSON destination. It checks stable identity, source revision, owners, real dates, exact amounts and access metadata.

| Saved batch | Destination records | Clean | Held | Exception types |
|---|---:|---:|---:|---:|
| Before correction | 8 | 3 | 5 | 4 |
| After correction | 8 | 8 | 0 | 0 |

The four exception types are a missing owner, a destination-ID collision, an impossible date and a stale source revision. The collision affects two records, so four exception types hold five records. Missing amounts remain null; a known zero remains zero. The parser rejects DTD/entity input.

- [Walk through the migration decision](https://ingridkao.com/lab/05_solution_delivery/).
- [Inspect the flawed-batch report](evidence/migration-flawed.json).
- [Inspect the corrected-batch report](evidence/migration-corrected.json).
- [Download the contract operations tracker (Excel)](../docs/Contract_Operations_Tracker.xlsx) or [read the workbook guide](https://ingridkao.com/lab/02_legal_ops/readme.html#explore-the-tracker).

**Payment exceptions and acceptance holds**

On the Obligations sheet, enter both the invoice amount and the amount paid. If the payment row leaves the acceptance requirement blank, the status reads **Confirm acceptance requirement** even if the evidence is marked Verified. If acceptance is required and funds have been paid without verified evidence, the status reads **Paid exception review**.

## Review and knowledge gates

The routing example sends a request to its next reviewer; it does not grant signature authority. The tracker connects 24 fictional contracts with 48 obligations and 12 compliance-calendar tasks.

The knowledge example checks that the guidance text still matches its approval, cited sources, review date and permitted role. One article is eligible; a draft and an overdue article are blocked. [Inspect the saved article checks](evidence/knowledge-gate.json).

The executed examples have 30 migration tests and 29 knowledge-gate tests. The recorded results describe the supplied fixtures and local controls. A clean migration batch still requires record-owner signoff and platform checks.

[Read the Work Samples, pages 3–4 and 6](../docs/Ingrid_Kao_Work_Samples.pdf)

## Subcontract administration

The [construction workflow](https://github.com/ingrid-kao/legal-workflow-lab/tree/main/07_construction_workflow) includes a Python approval engine, 48 tests, an Excel tracker and a workflow specification. It separates approval from signature authority, blocks requester self-approval, checks documents before signature and tracks guarantees after execution. A companion issues list compares AIA A201-2017 with Taiwan PCC model terms from an owner-side perspective.
