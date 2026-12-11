# Balance Point

A runnable finance operations prototype that explains the difference between invoiced amounts and incoming payments. Built as an extension of Chizitalu Obiajulu's portfolio concept.


## Product Requirements (PRD)

> Retrospective MVP specification for this portfolio prototype. User personas, validation targets and future launch gates are proposed, not evidence of production adoption.

### Problem statement
Finance operations teams must reconcile invoices with incoming payments, often investigating discrepancies manually across separate ledgers. Unexplained differences delay resolution and create a risk of incorrect allocations.

### Target users
- Primary: accounts receivable and reconciliation analysts.
- Secondary: finance operations managers reviewing outstanding exceptions.

### Goals and non-goals
- Goals: identify unmatched amounts, explain each exception, and reduce manual investigation effort without sacrificing accuracy.
- Non-goals: execute payments, infer ambiguous matches, connect to banks, or provide production accounting controls.

### User stories
- As an analyst, I want to import invoice and payment ledgers so I can reconcile them in one view.
- As an analyst, I want to inspect contributing payment IDs so I can explain discrepancies.
- As a manager, I want to filter exceptions so I can prioritize unresolved balances.

### Requirements
| Priority | Requirement | Acceptance criteria |
| --- | --- | --- |
| P0 | Import and validate CSV ledgers | Invalid imports leave the existing ledger unchanged. |
| P0 | Reconcile exact invoice references | Split payments aggregate in integer cents; underpaid, overpaid, unpaid and matched invoices are distinguished. |
| P0 | Surface exceptions | Unknown references remain unallocated; investigation shows relevant payment IDs and reasons. |
| P1 | Search, filter and summarize | Users can isolate exceptions; received totals include unallocated payments. |

### Success metrics
Proposed validation targets, not measured results:
- At least 30% lower median time to investigate an exception versus a spreadsheet baseline.
- At least 99% correct classifications on a labeled synthetic dataset; zero incorrect automatic allocations in the test set.
- At least 90% unassisted completion of import-to-investigation tasks in usability testing.

### Launch plan
1. Current stage: runnable local prototype with synthetic CSVs and documented tests.
2. Validate with 5–8 finance operators using representative synthetic ledgers and a timed spreadsheet comparison.
3. Refine exception handling; add authentication, persistence, auditability and scale testing before a controlled pilot.
4. Expand only after accuracy and workflow targets are met and finance/security owners approve.

## Run locally

Requires Python 3; no package installation or API keys.

```sh
cd projects/balance-point
python3 -m http.server 8000
```

Open http://localhost:8000. Use a local server because the app uses JavaScript modules.

## Try it

1. Review the sample: two matched invoices, one underpayment, one overpayment, one unpaid invoice, and one unallocated payment.
2. Filter by status or search by customer/invoice ID.
3. Select **Investigate** to see contributing payment IDs and the reason for the exception.
4. Import invoices and payments using the sample CSV schemas. Each import replaces that ledger. Invalid imports preserve the existing ledger.
5. Restore the sample or refresh to reset. No data persists.

## Product decisions

- Exact invoice references make matches explainable; no fuzzy matching or hidden AI decisions.
- Multiple payments may settle one invoice. Amounts use integer cents to avoid common decimal rounding errors.
- Overpayments remain exceptions rather than automatically being assigned elsewhere.
- Unknown references stay unallocated for human investigation.
- Summary received includes every payment, including unallocated funds. Exception count includes nonmatched invoices plus unallocated payments.
- Synthetic USD data only. Files are read locally in browser memory; no backend, analytics, external scripts, banking connections, or live AI model.

## Validation

With Node.js 18+:

```sh
node --test tests/*.test.mjs
```

Tests cover split payments, reconciliation statuses, unknown references, duplicate identifiers, invalid amounts, and quoted CSV fields.

## Boundaries and proposed next steps

Prototype only: no authentication, persistent database, audit trail, currency conversion, date matching, credits/refunds, fee inference, or actual financial actions. Large ledgers and aggregate overflow are not supported. CSV input limit: 1 MB per file.

Before a production build, interview finance operators, validate exception categories, and evaluate time to resolve a discrepancy and incorrect match rate. These are proposed measures, not achieved outcomes.
