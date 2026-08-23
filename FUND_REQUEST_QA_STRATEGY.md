# Fund Request: an aggressive end-to-end test strategy

Written against the shipped code, not against generic SCF theory. Every rule below is marked as *enforced*, *partially enforced*, or *assumed*, so you always know whether you are testing a requirement or discovering one.

**Module** Factoring Finance fund request · **Base path** `/api/v1/factoring-finance/fund-request` · **Scenarios** 300+ · **Trigger** UAT: one invoice settled twice

## Contents

- [Part 00 — How to use this document](#part-00-how-to-use-this-document)
- [Part 01 — The complete Fund Request lifecycle](#part-01-the-complete-fund-request-lifecycle)
- [Part 02 — Business rules, and whether they are real](#part-02-business-rules-and-whether-they-are-real)
- [Prime suspects — Twelve places the code says a duplicate could come from](#prime-suspects-twelve-places-the-code-says-a-duplicate-could-come-from)
- [Part 03 — Positive scenarios](#part-03-positive-scenarios)
- [Part 04 — Negative input testing](#part-04-negative-input-testing)
- [Part 05 — Unhappy paths](#part-05-unhappy-paths)
- [Part 06 — Duplicate & reuse — the section that matters](#part-06-duplicate-reuse-the-section-that-matters)
- [Part 07 — Concurrency & race conditions](#part-07-concurrency-race-conditions)
- [Part 08 — Workflow & state transitions](#part-08-workflow-state-transitions)
- [Part 09 — Limits & financial calculation](#part-09-limits-financial-calculation)
- [Part 10 — Invoice eligibility](#part-10-invoice-eligibility)
- [Part 11 — Remake, reject and delete](#part-11-remake-reject-and-delete)
- [Part 12 — API & payload manipulation](#part-12-api-payload-manipulation)
- [Part 13 — Database & data integrity](#part-13-database-data-integrity)
- [Part 14 — Failure, retry and idempotency](#part-14-failure-retry-and-idempotency)
- [Part 15 — UI & UX negative testing](#part-15-ui-ux-negative-testing)
- [Part 16 — Notifications, audit and reports](#part-16-notifications-audit-and-reports)
- [Part 17 — Sixty edge cases](#part-17-sixty-edge-cases)
- [Part 18 — Master test matrix](#part-18-master-test-matrix)
- [Part 19 — The twenty to run first](#part-19-the-twenty-to-run-first)

---

## Part 00 — How to use this document

You asked for the lifecycle first, then the catalogue. That order matters here more than usual, because the Fund Request module does *not* behave the way a textbook SCF fund request behaves, and several of the tests worth running only make sense once you know how the code actually decides things. So Part 1 is a description of the implementation, not an idealised model.

**Where the facts come from**

Business rules in Part 2 carry a provenance tag:

- `ENFORCED` — a check exists in the backend. The test verifies it holds under abuse.
- `PARTIAL` — a check exists on one path but not on a sibling path (e.g. create but not update, or create but not authorize). These are the richest bug seams.
- `FE-ONLY` — the browser enforces it, the server does not. Every one of these is an API-tampering test.
- `ASSUMED` — I could not find the rule in code. It may live in a stored procedure, a trigger, an operating manual, or it may simply not exist. **Confirm with the BA before logging a defect.** These are stated as assumptions, never invented as fact.

**Depth per scenario**

You asked fifteen questions of every negative scenario. Answering all fifteen for all 300 would produce something nobody executes. So: the duplicate/reuse scenarios in Part 6 and the top concurrency scenarios in Part 7 — the ones closest to your UAT defect — get the full fifteen-field treatment. Everything else uses a consistent condensed form that still carries the fields that decide pass/fail: what you are attacking, the expected system behaviour, the expected API shape, and the expected database state. The master matrix in Part 18 then gives every scenario a row with preconditions, data, expected result, DB validation, priority and severity.

**Product scope**

The catalogue is written for **Factoring Finance**, where the customer is the supplier drawing against invoices owed by anchors. The same module is duplicated almost line-for-line for Reverse Factoring, Hybrid Reverse Factoring and Work Order Finance, each with its own tables (`rf_`, `hrf_`, `po_` prefixes) and its own copy of the same logic. **Treat every P0 you find in FF as a regression candidate in the other three** — the code was copied, so the bugs were too. Part 18 flags which tests to re-run per product.

> **A note on your UAT finding**
>
> An invoice appearing twice in settlement is consistent with at least five distinct mechanisms in this codebase, and they need different fixes. Part 6 and the Prime Suspects section separate them so your defect report can name the mechanism rather than the symptom. Reproduce with database evidence — the row count in `factoring_payment_request_details` for that `invoice_id` tells you immediately which of the five you hit.

---

## Part 01 — The complete Fund Request lifecycle

### 1.0 The entities, and where they actually live

| Concept | Table / source | What it really is here |
|---|---|---|
| Fund Request (header) | `factoring_payment_request_summary` | One requisition (`requisition_id`, e.g. `R000123`) for one customer. Holds `total_requested_amount`, `total_invoice_amount`, `net_fund_availability`, debit/credit account ids, `payment_status_id`, `wf_id`, `is_deleted`, `is_refund`, `change_log`, `remarkshistory`. |
| Fund Request line | `factoring_payment_request_details` | One row per invoice drawn against. Holds `invoice_id`, `requested_amount`, `company_supplier_id`, `company_anchor_id`, `is_deleted`, `is_refund`, QE flags. **No unique constraint on (summary, invoice).** |
| Invoice | `factoring_invoice` | Holds `invoice_amount`, `invoice_date`, `maturity_date`, `disbursement_status`, `collection_status`, `settlement_priority`, `wf_id`. Invoice approval is itself a workflow. |
| Supplier / Customer | `company` (`id_in_cbs`) | In FF the *supplier is the borrower*. The API keys on the CBS id, not the UUID, on several endpoints. |
| Anchor / Buyer | `company` via `factoring_anchor_limit` | The debtor. Financing percentage is per-anchor. |
| Customer limit | `factoring_mother_limit` + `factoring_mother_limit_history` | `credit_limit`, `invoice_processing_rate`, `safety_deposit_rate`, `has_inner_limit`, `is_forcefully_locked`. Versioned by history rows with `is_active`. |
| Anchor limit | `factoring_anchor_limit` | `financing_percentage`, `is_active`. Versioned: updates deactivate the old row and insert a new one. |
| Group limit | group limit tables | Shared ceiling across related companies and across all five products. |
| Inner limit | `mother_limit_history.has_inner_limit` | Optional combined FF + WF + HRF ceiling, measured from the `ledger`. |
| Eligible amount | computed in SQL, not stored | Per invoice, recomputed on every read. See §1.2. |
| Available limit | `client_report_by_cbs_id_v2()` | `netFundAvailableForDisbursement`. Computed, not stored. |
| Workflow status | `workflow_record`, `workflow_milestone` | **The real status.** Milestones carry `milestone_seq`, `milestone_role_id`, `milestone_status` (Pending/Done), `last_modified_user`. |
| Authorization status | `payment_status` via `payment_status_id` | A *second* status: `1` Pending · `2` Done · `3` Rejected · `5` Deleted. Not always in step with the milestone status. |
| Disbursement | `payment_authorization` → `transaction` → `ledger` | Created only at the CAD Authorizer step. `ledger` is where utilisation is measured from. |
| Settlement / repayment | `factoring_collection_summary` / `_details` | `settlement_amount`, `sales_discount`, `ait`, `charge_amount`. |
| Bank accounts | `fi_account` | `loan` account (debited) and `CD` account (credited), per company per product. |
| Failed transfers | `pending_transactions` | A failed CBS transfer does not fail the request; it is queued for an auto-retry cron. |
| Audit | `*_audit` tables + `change_log` jsonb + `remarkshistory` jsonb | Three parallel audit mechanisms; they do not all capture the same things. |

### 1.1 How invoices are selected and linked

The maker picks a customer, and the UI calls `GET /fund-request/invoices/:supplierCbsId`. That returns two merged lists: normal eligible invoices and refundable invoices. An invoice appears in the normal list only if *all* of these hold:

- its own approval workflow reached **CAD Authorizer = Done**;
- `maturity_date > get_system_date_in_millis()` — a matured invoice silently disappears;
- an **active** anchor limit row exists for that supplier/anchor pair (inner join — no active anchor limit, no invoice);
- its computed `eligibleAmount > 0`.

The maker selects rows and types a request amount per row. On submit, one `factoring_payment_request_details` row is inserted per selected invoice with `requested_amount`. That row *is* the link — there is no separate allocation table.

> **The single most important thing to understand about this module**
>
> Reuse of an invoice is **not** prevented by a status flag and **not** prevented by a database constraint. It is prevented *arithmetically*: the eligibility query subtracts everything already requested against that invoice. If any code path stops a prior request row from being counted — soft-deleting it, rejecting its parent, or writing it with a different anchor id — capacity silently reappears and the invoice can be financed again, *even if the first disbursement already moved real money*. Almost every duplicate-financing test in Part 6 is an attack on that subtraction.

### 1.2 How the eligible amount is calculated

Computed in SQL per invoice, on every list read (and recomputed server-side at submit):

```sql
collection_applied = Σ(settlement_amount + sales_discount + ait)   -- approved collections only
loan_credit        = Σ(settlement_amount + sales_discount)          -- AIT excluded: not a repayment
fin_base           = GREATEST(0, invoice_amount − collection_applied)
prevRequested      = Σ requested_amount
                     WHERE detail.invoice_id = i.id
                       AND detail.company_supplier_id = i.company_supplier_id
                       AND detail.company_anchor_id  = i.company_anchor_id
                       AND detail.is_deleted  = false
                       AND summary.is_deleted = false
                       AND payment_status.code <> '3'      -- rejected requests release capacity

eligible = GREATEST(0, fin_base × financing_percentage/100
                       − GREATEST(0, prevRequested − loan_credit))
```

Three consequences you should design tests around. **One:** pending and authorised requests both consume capacity, so a second request cannot double-allocate — *provided* the detail row is counted. **Two:** a collection frees capacity, so a settled invoice can legitimately be drawn against again; "already settled" is therefore *not* automatically an error state here. **Three:** the join keys include supplier and anchor, so a detail row written with the wrong `company_anchor_id` becomes invisible to the subtraction.

### 1.3 How the requested amount is calculated

Per invoice, the maker types it (or the "auto" mode waterfall-distributes a target amount across invoices in list order, capping each at its own eligible amount). The header total is where it gets interesting:

- The **browser** computes `grandTotalRequestedAmount` as the sum of the line amounts and sends it in the payload.
- The **server** independently recomputes `Σ requestAmount` and uses *that* for all limit checks.
- But the server then stores the **client's** `grandTotalRequestedAmount` into `total_requested_amount` — and *that* stored value is what is later disbursed to CBS.

The two numbers are never reconciled. See Suspect S-01.

### 1.4 Validations before submission

Server-side, in order, inside one transaction:

1. **Schema validation** — types, UUID format, string lengths, numeric ranges (each line amount 0…1,000,000,000; at least one invoice; no maximum count).
2. **Casbin permission** — `fundRequest:create`, with a company-ownership resolver.
3. **Workflow template resolution** — a template for the acting role must exist, else `TEMPLATE_NOT_FOUND_ERROR`.
4. **Group limit** — group utilisation + requested ≤ group limit (skipped if the company is in no group).
5. **Absolute ceiling** — Σ requested ≤ ৳10,00,00,000 (`EXCEEDED_MAXIMUM_AMOUNT_LIMIT`).
6. **Net fund availability** — Σ requested ≤ `netFundAvailableForDisbursement` (`EXCEEDED_NET_FUND_AVAILABILITY`).
7. **Inner limit** — ledger utilisation across FF (+WF/+HRF) + requested ≤ credit limit (skipped unless configured).
8. **Per-invoice eligibility** — each line's amount is re-checked against the *server-recomputed* eligible amount; lines with `requestAmount ≤ 0` skip this check entirely.

### 1.5 What happens after submission

In one database transaction: a requisition id is generated from a Postgres sequence; the summary row is inserted with `payment_status = Pending (1)`; a workflow instance is created; attachments are stored; one detail row per invoice is inserted; each invoice's `disbursement_status` is set to `'F'` if the request consumes its full eligible amount, otherwise `'P'`; a notification is emitted to the next milestone role and an email is queued. Then COMMIT.

> **Assumption A-1**
>
> `disbursement_status` is written at *submission*, before any authorisation and before any money moves. So an invoice reads as "fully disbursed" while its fund request is still merely pending. I am assuming this is intentional (the flag means "fully committed", not "paid"). If the business expects it to mean "money has left the bank", every downstream report using it is wrong — worth one explicit question to the BA before you file anything.

### 1.6 The maker → authorizer workflow

The route the request takes is a workflow template chosen by the creating role, so the number of approval steps is configuration, not code. The common shapes are *SCF Maker → SCF Authorizer → CAD Maker → CAD Authorizer* for customer-initiated requests, and a shorter internal chain when a CAD user creates it. Two mechanics matter for testing:

- **Only the CAD Authorizer step moves money.** Every earlier acceptance just forwards the milestone.
- **Dual role:** when the `additional-role` feature flag is on, a user holding CAD Authorizer who performs a *create or update* is silently downgraded to CAD Maker for that request, and when they act on a workflow the system picks the *earliest pending milestone among all their roles*. This is the mechanism to attack for four-eyes bypass.

### 1.7 What happens during authorization

`PUT /fund-request/update-status` takes an **array** of `{id, statusId, remarks}` — bulk approve is a first-class feature. Per item, inside its own transaction:

1. a transaction-scoped Postgres advisory lock is taken on the item id; a concurrent second authorizer fails fast with `CONCURRENT_AUTHORIZATION`;
2. the acting role must own a milestone whose status is `Pending`, else `MILESTONE_NOT_FOUND`;
3. if this is the CAD Authorizer accepting: a CBS limit check runs, then group limit and inner limit are re-validated;
4. a `payment_authorization` row is created, a fund transfer is sent to CBS, and on success a `transaction` plus two `ledger` rows (DR loan, CR current account) are written;
5. the workflow milestone is forwarded (or rolled back, if rejecting), `payment_status_id` is updated, remarks history is appended, notifications and emails are emitted.

Errors do not fail the HTTP call. Each item's failure is caught and pushed into an `errors[]` array returned with a success-shaped response. **A bulk approve of five items can return HTTP 200 with five failures inside.**

### 1.8 What happens after authorization

The loan account is debited and the customer's CD account credited in CBS; ledger rows make the exposure visible to the inner-limit and net-fund-availability calculations; the request shows as `Done`; any outstanding purchase-order loan is transferred from PO to FF (a failure here is collected as a non-fatal error); the maker is notified of full approval.

### 1.9 Financing, disbursement and settlement

There is no separate "disburse" action — **authorisation by the CAD Authorizer *is* the disbursement**. Settlement is a different module: collections are recorded against invoices in `factoring_collection_*`, which reduces `fin_base` and credits the loan, which in turn feeds back into eligibility. A settlement-sync service and maturity cron jobs also act on these records without a user present.

### 1.10 Invoice status through the process

| Event | `disbursement_status` | `collection_status` | Note |
|---|---|---|---|
| Invoice created & approved | unset / Pending | unset / Pending | Becomes selectable only after CAD Authorizer = Done. |
| Included in a request (partial draw) | `'P'` | — | Written at submission, not at approval. |
| Included in a request (full draw) | `'F'` | — | Same. |
| Request authorised / disbursed | *unchanged* | — | **No status change at disbursement.** |
| Request rejected / sent for rework | *unchanged* | — | Capacity is released arithmetically but the flag still says disbursed. |
| Request deleted | forced to `'P'` | — | Forced to Partial regardless of what it was before. |
| Partially settled | — | `'P'` | Set by the collection module. |
| Fully settled | — | `'F'` | Removes the invoice from the settlement list. |

> **Status vocabulary collision — test this early**
>
> In the shared status enum, *Partially Disbursed* and *Partially Settled* are both the literal string `'P'`, and *Fully Disbursed* and *Fully Settled* are both `'F'`. They currently live in different columns so nothing breaks, and the settlement list even filters `collection_status != 'F'` using the *disbursement* constant — correct only by coincidence. Any query, report or export that reads one column and labels it with the other vocabulary will be silently wrong. Check every report that displays an invoice "status".

### 1.11 Remake, reject, cancel

There is no "cancel" and no "draft" — a request exists only once submitted. Three exits:

- **Reject / send back for rework** — `update-status` with `statusId = 3`. Rolls the workflow milestone back to the previous step and sets `payment_status = Rejected`. The summary is *not* soft-deleted, and because the eligibility query excludes status `'3'`, all its capacity is released.
- **Remake** — the maker edits and re-submits via `PUT /fund-request`. Amounts are updated in place on existing detail rows; new invoices are inserted; a change log entry is appended.
- **Delete** — `PUT /fund-request/fund-request-isDeleted` soft-deletes summary and all details and sets status Deleted.

### 1.12–1.15 Duplicates, concurrency, locking, and where validation lives

**Duplicate prevention (1.12):** arithmetic only, as described in §1.2. There is no unique index on `(payt_req_sum_id, invoice_id)`, and the create path does not deduplicate the incoming invoice array.

**Concurrency (1.13):** one advisory lock, taken per fund-request-id at authorisation only. There is *no* lock at creation, no lock per invoice, and no lock per customer — so limit checks at creation are read-then-write with no serialisation.

**Locking after each stage (1.14):** what is genuinely immutable is thinner than you would expect. Update is gated by Casbin permission and by whether the UI offers the button, not by a status precondition in the service layer. The delete endpoint has no status precondition at all. Assume nothing is locked until you have proved it via the API.

**Front-end vs back-end (1.15):** the browser enforces "amount > 0 and numeric", "net fund availability not negative", "at least one invoice", and which buttons appear for which role. All of these are advisory. Because every payload is RSA+AES encrypted by the client, tampering is easiest from the browser console through the app's own request layer, or by disabling encryption in a local build — not by editing raw JSON in Burp. Part 12 explains the practical technique.

---

## Part 02 — Business rules, and whether they are real

| ID | Rule | Status | Where / caveat |
|---|---|---|---|
| BR-01 | A request must contain at least one invoice line. | `ENFORCED` | Validator, `min: 1`. No maximum — test 5,000 lines. |
| BR-02 | Per-line request amount ≤ that invoice's eligible amount. | `ENFORCED` | Recomputed server-side; client value ignored. Lines with amount ≤ 0 skip the check. |
| BR-03 | Σ request amounts ≤ ৳10,00,00,000 absolute ceiling. | `ENFORCED` | Hard-coded at create *and* update. |
| BR-04 | Σ request amounts ≤ customer net fund availability. | `PARTIAL` | Checked at create and update. **Not re-checked at authorisation.** |
| BR-05 | Group limit not breached. | `PARTIAL` | Create + authorise. Runs on a *separate connection* outside the request transaction, so it cannot serialise. |
| BR-06 | Inner limit (FF+WF+HRF) not breached. | `PARTIAL` | Create + authorise, but **not at update**. Measured from `ledger`, so pending requests are invisible to it. |
| BR-07 | Only invoices approved to CAD Authorizer level are financeable. | `ENFORCED` | In the list query and re-validated at submit. |
| BR-08 | Matured invoices cannot be financed. | `ENFORCED` | `maturity_date > system date`. Strictly greater — maturity today = not financeable. |
| BR-09 | An invoice cannot be drawn beyond financing % of its net receivable. | `ENFORCED` | Via the eligible-amount formula. |
| BR-10 | The same invoice cannot appear twice in one request. | `ASSUMED` | **No dedup in code, no DB constraint.** Suspect S-02. |
| BR-11 | The same invoice cannot be over-drawn across two requests. | `ENFORCED` | Arithmetically, and only while both detail rows remain countable. |
| BR-12 | Two authorizers cannot approve the same request concurrently. | `ENFORCED` | Advisory lock + pending-milestone check. |
| BR-13 | A user cannot be both maker and checker on the same item. | `ASSUMED` | The guard exists in the workflow service but **the fund request path never passes the user id that activates it**. Suspect S-03. |
| BR-14 | A role can only act when its milestone is Pending. | `ENFORCED` | This is the real replay guard. Test it hard — it is doing a lot of load-bearing work alone. |
| BR-15 | An authorised (Done) request cannot be edited. | `ASSUMED` | No status precondition found in the update service. Test via API. |
| BR-16 | An authorised (Done) request cannot be deleted. | `ASSUMED` | No status precondition in the delete endpoint. Suspect S-04. |
| BR-17 | Removing an invoice during remake releases it. | `ASSUMED` | The update path only inserts and updates — **it never deletes or soft-deletes dropped lines**. Suspect S-05. |
| BR-18 | Header total must equal the sum of line amounts. | `FE-ONLY` | Computed in the browser, stored verbatim, disbursed verbatim. Suspect S-01. |
| BR-19 | Request amount must be > 0 and numeric. | `PARTIAL` | Browser blocks ≤ 0. Server allows 0 and simply skips the line — silently, with no error. |
| BR-20 | Money moves exactly once per request. | `ASSUMED` | No idempotency key anywhere in the CBS call chain. Part 14. |
| BR-21 | A failed CBS transfer must not leave a financial record. | `PARTIAL` | The DB transaction rolls back — but CBS may already have moved money. Suspect S-06. |
| BR-22 | Rejecting a request releases its capacity. | `ENFORCED` | By design — status `'3'` is excluded from the subtraction. This is also the danger. |
| BR-23 | Only permitted roles may create / authorise. | `PARTIAL` | Casbin on most routes. `POST /refund`, `GET /invoices/:id`, `GET /buyers/:id` and `/companies` have **no permission middleware**. Suspect S-07. |
| BR-24 | The maker of record is preserved for audit. | `ASSUMED` | Update and status-change both overwrite `created_by` with the acting user. Suspect S-08. |
| BR-25 | An expired or inactive limit blocks new financing. | `ASSUMED` | Only `is_active` on the anchor limit is checked in the eligibility query — no expiry-date or limit-status test found. |
| BR-26 | A locked / forcefully-locked customer cannot draw. | `ASSUMED` | A lock flag exists and the UI reacts to it; confirm the create path enforces it server-side. |
| BR-27 | Reports agree on how much has been disbursed against an invoice. | `ASSUMED` | At least three different aggregations of `requested_amount` exist with different filters. Suspect S-09. |

---

## Prime suspects — Twelve places the code says a duplicate could come from

These came out of reading the implementation, not from running it. Each one is a hypothesis with a named reproduction — **verify before filing**. They are ordered by how likely they are to explain what you saw in UAT.

#### S-01 · The disbursed amount is a client-supplied number **P0 / Critical**

*Location — fundRequest.service.ts create() → fundRequest.repo.ts create() → processRequest() → makeTransaction()*

All limit checks run against the server's own `Σ requestAmount`. But the summary row stores the client's `grandTotalRequestedAmount`, and at authorisation the CBS transfer amount is read back from that stored column. Raise the header total while leaving the lines alone and every check passes on the small number while the large number is what gets paid.

**Test:** one invoice, line amount ৳1,000, header total ৳9,999,000. Expect rejection. If it saves, authorise it in a test environment and compare the CBS transfer amount against Σ lines.

#### S-02 · The same invoice twice in one payload **P0 / Critical**

*Location — create(): eligibility is validated from a Map built once; the insert loop has no dedup; no unique index on (payt_req_sum_id, invoice_id)*

Each line is checked against the invoice's eligible amount *independently*. Send the same `invoice_id` twice at half its eligible amount each and both lines pass, both rows insert, and the invoice is now financed twice inside a single requisition. Every downstream join then reports it twice — **this is the most direct explanation of an invoice appearing twice in settlement**.

**Test:** FR-DUP-001. Confirm with `SELECT invoice_id, count(*) FROM factoring_payment_request_details WHERE payt_req_sum_id = ? GROUP BY 1 HAVING count(*) > 1;`

#### S-03 · Four-eyes is switched off on this path **P0 / Critical**

*Location — updateWorkflowStatus(wfId, statusCode, roleId) — the optional 4th argument userId is never passed by the fund request module*

The "same user cannot approve as both maker and checker" check runs only when a user id is supplied. The limit modules supply it. Fund request, invoice and collection do not. Combined with the dual-role swap — which lets a CAD Authorizer create as CAD Maker, then act on the earliest pending milestone among their own roles — one person may be able to originate and fully authorise a disbursement alone.

**Test:** FR-ROLE-004 and FR-ROLE-005, with the `additional-role` flag both on and off.

#### S-04 · Deleting a disbursed request recycles its invoices **P0 / Critical**

*Location — updateIsDeleted(): no status precondition; soft-deletes details; resets every invoice to 'P'*

The delete endpoint accepts any request id in any state. Soft-deleting the detail rows removes them from the eligibility subtraction, so the invoices become fully financeable again — while the original ledger entries, CBS transfer and loan remain. Finance the same invoice a second time and it now legitimately appears twice everywhere downstream. **Second most likely explanation of your UAT defect.**

**Test:** FR-DUP-011 and FR-STATE-009.

#### S-05 · Removing a line during remake does not remove it **P1 / High**

*Location — update(): iterates only the invoices present in the payload — updates rows that carry a detailsId, inserts those that don't, deletes nothing*

Drop an invoice from a request and re-submit: the original detail row survives untouched. The invoice is still financed, still consumes capacity, and still flows into settlement — but the UI (which renders from the same detail rows) will show it, so this needs a database check to see. Related: the invoice's `disbursement_status` is never reset for the dropped line.

**Test:** FR-RMK-006.

#### S-06 · CBS succeeds, database rolls back **P0 / Critical**

*Location — makeTransaction(): CBS fund transfer is called first, then transaction + ledger rows are written inside the same DB transaction*

If the CBS call succeeds but anything afterwards throws — missing ledger account, DB error, the PO-transfer step, a network blip — the DB rolls back and the item is reported as failed. Money has moved; nothing records it. The maker will naturally retry, and the retry has no idempotency key, so the transfer runs again.

**Test:** FR-RTY-004 with the CBS mock configured to succeed slowly, plus FR-RTY-005 (timeout then retry).

#### S-07 · Unprotected endpoints on the fund request router **P1 / High**

*Location — fundRequest.routes.ts — POST /refund has no validator and no enforcePermission; GET /invoices/:supplierId, /buyers/:supplierId, /companies, POST /po-list-loan-balance have no permission middleware*

Any authenticated user — including a customer user belonging to a different company — can enumerate another customer's financeable invoices, and can POST a refund fund request. Try it with a low-privileged account and a supplier id you do not own.

**Test:** FR-SEC-001, FR-SEC-002.

#### S-08 · The maker of record is overwritten **P2 / Medium**

*Location — fundRequest.repo.ts update() and updateStatus() both SET created_by = <acting user>*

After the first approval, `created_by` on the summary is the approver's username, not the maker's. The audit trail of who originated a disbursement is destroyed by the act of approving it — and any four-eyes check that ever gets wired to `created_by` would then compare the approver against themselves.

**Test:** FR-AUD-002.

#### S-09 · Three different answers to "how much was disbursed" **P2 / Medium**

*Location — eligibility query filters is_deleted + rejected; the settlement list's disbursementAmount filters nothing; getInvoiceWiseLoanAmount filters nothing*

The settlement screen's per-invoice disbursement amount sums *all* detail rows including soft-deleted ones and those on rejected requests. Reject a request and the settlement screen still counts its amount, while the fund-request screen does not.

**Test:** FR-RPT-003.

#### S-10 · Two sources of truth for status **P1 / High**

*Location — getSummary(): status = CASE WHEN is_deleted THEN payment_status.name ELSE max(workflow milestone).milestone_status END*

The screen shows the milestone status; `payment_status_id` is a parallel column updated separately. Any path that updates one without the other produces a request that reads Pending on screen and Done in the database, or vice versa. Un-deleting a request (`isDeleted: false`) leaves `payment_status` at Deleted while restoring visibility and capacity consumption.

**Test:** FR-DB-004, FR-STATE-012.

#### S-11 · Bulk authorise trusts the array you send it **P0 / Critical**

*Location — updateStatus(): loops the body array with a per-item BEGIN/COMMIT; the advisory lock releases at each COMMIT; no dedup of ids*

The lock protects against two *concurrent* requests, not against the same id appearing twice in one array. The second pass then depends entirely on the pending-milestone check to stop it. Send `[{id: X, statusId: 2}, {id: X, statusId: 2}]` and see whether two `payment_authorization` rows and two CBS transfers result.

**Test:** FR-DUP-021 — run this one early.

#### S-12 · The submit button re-enables itself mid-flight **P1 / High**

*Location — rootApiSlice sets a single global boolean utility.isLoading, not a per-request counter; ButtonLoader disables on that boolean*

Every API call sets the flag true on start and false on finish. If any background query — a list refetch, a notification poll — completes while your submit POST is still in flight, the flag flips to false and Submit becomes clickable again. This is a genuine double-submission path in the real UI, not just a theoretical one, and it needs no tooling to hit.

**Test:** FR-UI-002, on a slow-network throttle.

---

## Part 03 — Positive scenarios

Run these first, not because they find bugs, but because every negative test below depends on knowing what a clean run looks like in the database. Capture the row counts and amounts from FR-POS-001 as your baseline.

| ID | Scenario | Expected result & database check |
|---|---|---|
| FR-POS-001 | Single invoice, request amount well below eligible amount. | 1 summary + 1 detail row. `payment_status = 1`. Invoice `disbursement_status = 'P'`. Requisition id generated. Notification to next milestone role. Re-open the invoice list: the same invoice reappears with eligible reduced by exactly the requested amount. |
| FR-POS-002 | Single invoice, request amount exactly equal to eligible amount. | Accepted. Invoice `disbursement_status = 'F'`. Invoice disappears from the selectable list (eligible now 0). |
| FR-POS-003 | Multiple invoices across multiple anchors in one request. | One summary, N details. Header total = Σ lines. Each invoice's eligible amount reduced independently. Anchor-wise net fund figures update correctly. |
| FR-POS-004 | Request total exactly equal to net fund availability. | Accepted (the check is `>`, not `≥`). Record the exact figure — FR-LIM-002 depends on it. |
| FR-POS-005 | Auto-distribution mode: enter a target amount and let the system spread it. | Waterfall in list order, each line capped at its own eligible amount, remainder surfaced as a banner. Σ lines ≤ target. No line exceeds its eligible amount. |
| FR-POS-006 | Full maker → authorizer → CAD maker → CAD authorizer chain. | Each step advances one milestone. Only the final step creates `payment_authorization`, `transaction` and 2 `ledger` rows (DR loan, CR CD). Status becomes Done. |
| FR-POS-007 | Disbursement lands in CBS. | Ledger amounts equal `total_requested_amount`. DR + CR net to zero. `transaction.ft_id` populated from the CBS response. Customer CD balance increases by the same amount. |
| FR-POS-008 | Reject at an intermediate step. | Milestone rolls back to the previous role. `payment_status = 3`. Rework notification + email to the maker. Invoices become selectable again with capacity restored. |
| FR-POS-009 | Remake after rejection with the same invoices and lower amounts. | Detail rows updated in place. `change_log` appended with old→new values. Workflow re-enters the approval chain. |
| FR-POS-010 | Remake adding one new invoice. | New detail row inserted with a fresh id; existing rows updated. Header total reflects both. |
| FR-POS-011 | Two independent requests for two different customers, in parallel. | No interference. Each consumes only its own limit. |
| FR-POS-012 | Full invoice lifecycle: create → approve → finance → collect → verify eligibility restored. | After collection, eligible amount increases by the credited portion (settlement + sales discount), *not* by AIT. Invoice reappears in the selectable list if eligible > 0. |
| FR-POS-013 | Bulk authorise three independent requests in one call. | Three authorisations, three transfers, empty `errors[]`. Each amount matches its own summary. |
| FR-POS-014 | Attachments: upload the maximum permitted number and sizes. | All stored, all downloadable, all listed on the detail view. Deleting one leaves the rest intact. |
| FR-POS-015 | Legitimate retry after a genuine CBS failure. | The failed item appears in `errors[]`; the request remains Pending; retrying disburses exactly once. Verify no orphan `payment_authorization` row from the failed attempt. |
| FR-POS-016 | Refund request against a refundable invoice. | Summary carries `is_refund = true`; narration uses the refund type; refund capacity comes from the refundable-invoices source, not the standard eligibility formula. |
| FR-POS-017 | Version history after two remakes. | `change_log` contains two entries in order, each with old and new values for amounts, lines and attachments. |
| FR-POS-018 | Repeat FR-POS-001 and FR-POS-006 in RF, HRF and WOF. | Same outcomes against `rf_`, `hrf_`, `po_` tables. Establishes the cross-product baseline. |

---

## Part 04 — Negative input testing

Two layers to attack, and they behave differently. The **UI layer** filters most of this. The **API layer** runs an express-validator schema which is strict about types and ranges but knows nothing about business meaning. Everything in the "API behaviour" column below should be verified by sending the payload yourself — the browser will not let you produce most of it.

### 4.1 Field-level input matrix

| ID | Input | Field | Expected behaviour | Layer |
|---|---|---|---|---|
| FR-NEG-001 | Blank / empty string | request amount | Rejected, `VALIDATION_ERROR`, field named in the message. Must not coerce to 0. | BE |
| FR-NEG-002 | `null` | request amount | Rejected. Must not become an SQL NULL in `requested_amount`. | BE |
| FR-NEG-003 | `0` | request amount | Validator permits it (min 0). Service silently *skips* the line. **Expected:** either reject with a clear message, or persist nothing and say so. Silent partial acceptance is the defect — the maker believes 3 invoices were submitted, 2 were. | BE |
| FR-NEG-004 | Negative, e.g. `-1000` | request amount | Rejected by validator (min 0). **Also check the total:** if a negative ever reaches the service, it reduces Σ and lets the limit check pass while the positive lines still insert. Verify the validator cannot be bypassed by sending the value as a string. | BE |
| FR-NEG-005 | `"1000"` (numeric string) | request amount | Confirm coerced consistently. Mixed string/number lines must produce the same Σ as all-numeric. | BE |
| FR-NEG-006 | `"abc"`, `"1e5"`, `"0x10"`, `"Infinity"`, `"NaN"` | request amount | All rejected. Critically: a value that becomes `NaN` makes every `>` comparison false, so it would pass *all* limit checks. This is the highest-value input test in this section. | BE |
| FR-NEG-007 | `1000.999` (3 dp) | request amount | Column is `numeric(20,2)`. Expect rejection or defined rounding — never silent truncation that makes Σ lines ≠ header. | BE |
| FR-NEG-008 | `0.001` | request amount | Rounds to 0.00 in the column. Determine whether a 0.00 detail row is created. | BE |
| FR-NEG-009 | `1000000000.01` (above validator max) | request amount | Rejected at field level before the ৳10 crore business check. | BE |
| FR-NEG-010 | `1e308`, `Number.MAX_SAFE_INTEGER + 1` | request amount | Rejected. Watch for precision loss producing a different stored value than sent. | BE |
| FR-NEG-011 | `"1,00,000"` (comma formatting) | request amount | Rejected — must not parse as `1`. | Both |
| FR-NEG-012 | `" 1000 "`, `"1000\n"` | request amount | Rejected or trimmed deterministically. | BE |
| FR-NEG-013 | Leading / trailing / multiple internal spaces | remarks, invoice number | Trimmed. `" "` must not satisfy a required-field check. | Both |
| FR-NEG-014 | 256 chars, 257 chars | remarks | 256 accepted, 257 rejected — not truncated silently (truncation loses audit content). | BE |
| FR-NEG-015 | 128 / 129 chars | invoice number | Boundary on the validator max. | BE |
| FR-NEG-016 | `<script>alert(1)</script>` | remarks, overdue comment | Stored escaped; rendered as text in detail view, version history, notification body, email body and any PDF/Excel export. Check *every* render surface, not just the form. | Both |
| FR-NEG-017 | `'; DROP TABLE --`, `' OR 1=1 --` | remarks, search, filter | No effect — all queries are parameterised. Focus effort on the *search and filter* endpoints, where string interpolation is more common. | BE |
| FR-NEG-018 | Bangla text (বাংলা), emoji (💰), RTL marks, zero-width joiner | remarks, company name | Stored and re-read byte-identical. Check email and notification rendering, and Excel export encoding. | Both |
| FR-NEG-019 | 4-byte astral characters, combining diacritics | remarks | Must not truncate mid-character at the length limit. | BE |
| FR-NEG-020 | `%00`, ` `, control characters | any string | Rejected — Postgres `text` cannot store NUL. | BE |
| FR-NEG-021 | Non-UUID: `"1"`, `"abc"`, `""` | invoice id, buyer id | Rejected with `VALIDATION_ERROR`, never reaching a database cast error. | BE |
| FR-NEG-022 | Well-formed UUID that does not exist | invoice id | Rejected: *"Invoice X is no longer eligible for a fund request."* No partial insert. | BE |
| FR-NEG-023 | UUID of an invoice belonging to a different supplier | invoice id | Rejected — it will not be in the eligible map. Confirm the error does not leak the other customer's data. | BE |
| FR-NEG-024 | Empty invoice array `[]` | invoices | Rejected (`min: 1`). | BE |
| FR-NEG-025 | 5,000-element invoice array | invoices | No maximum is defined. Measure: request duration, connection hold time, whether the whole thing is one transaction, whether the gateway times out mid-transaction. A timeout here is the retry/duplicate scenario in Part 14. | BE |
| FR-NEG-026 | Deeply nested object instead of a number | request amount | Rejected, no unhandled 500. | BE |
| FR-NEG-027 | Duplicate JSON keys in the payload | any | Last-wins is normal; confirm no parser divergence between validation and use. | BE |
| FR-NEG-028 | Non-image / executable / 0-byte file; file renamed to `.pdf` | attachment | MIME sniffing not extension trust. 0-byte rejected. Oversize rejected by the size handler with a clean message, not a raw multer error. | BE |
| FR-NEG-029 | Filename `../../etc/passwd`, or 300 chars | attachment | Path traversal blocked; stored name sanitised; download endpoint cannot escape the upload root. | BE |
| FR-NEG-030 | Attachment count above the configured maximum | attachments | Rejected with the file-size/limit handler message, and **the fund request must not be created**. | BE |

### 4.2 Additional invalid inputs worth testing that were not on your list

- **A `wfStartDate` in the far future or far past** — it is passed straight into workflow creation. A future start date may create a workflow that no milestone query can find.
- **A `wfProjectId` for a different product** — creates a fund request running on another product's approval chain.
- **A `supplierId` (CBS id) with different casing or padding** — the lookup is by CBS id string, not UUID.
- **Two lines whose `buyerId` disagrees with the invoice's real anchor** — see Part 12; this is the anchor-mismatch attack on the eligibility subtraction.
- **`isRefund: true` on an ordinary invoice line** — the refund flag *bypasses the server-side eligibility recomputation entirely*. This is the single highest-value field to tamper with in the whole payload.
- **`isQuarterEndInterest` / `isQuarterEndLpc` set on a principal line** — changes settlement priority and the suspense-to-income release behaviour downstream.
- **`detailsId` on update pointing at another request's detail row** — the update writes by detail id with no ownership check in the SQL.

---

## Part 05 — Unhappy paths

| ID | Situation | What should happen |
|---|---|---|
| FR-UNH-001 | Customer has no active mother limit. | No invoices returned (inner join). UI must say why, not show an empty table with no explanation. |
| FR-UNH-002 | Customer has no LOAN or no CD account for this product. | Create fails cleanly before any row is written. Verify no orphan summary. |
| FR-UNH-003 | No workflow template configured for the acting role. | `TEMPLATE_NOT_FOUND_ERROR` with the admin-contact message. Nothing persisted. |
| FR-UNH-004 | Workflow template changed while a request is mid-approval. | Milestone lookup fails → `MILESTONE_NOT_FOUND` with a refresh instruction. The request must not become permanently unactionable — confirm there is a recovery path. |
| FR-UNH-005 | The workflow engine service is down at create time. | Create fails; no summary row. Verify with a row count, because the notification failure path only logs. |
| FR-UNH-006 | The workflow engine is down at authorise time, after the CBS transfer. | Item lands in `errors[]` and the DB rolls back — **but the money moved.** Reconciliation required. This is S-06. |
| FR-UNH-007 | CBS returns a response with no `cbsFtId`. | `CBS_FT_NOT_FOUND`; rollback; no transaction or ledger row. Confirm CBS did not actually post. |
| FR-UNH-008 | CBS returns a business decline (insufficient limit at the bank side). | The CBS message is surfaced verbatim per the error-handling contract. Request stays Pending and is re-authorisable. |
| FR-UNH-009 | RabbitMQ is down when a notification is emitted. | The fund request still commits. Notifications are best-effort. Confirm no rollback and no duplicate on broker recovery. |
| FR-UNH-010 | The email service is down at submit. | Same — commit must not depend on email. Check whether the email call is awaited inside the transaction (it is), and how long it blocks the DB connection. |
| FR-UNH-011 | The first item of a 5-item bulk authorise throws *before* its transaction starts. | The outer handler catches it and the loop aborts — returning an empty `errors[]`. The UI shows success while nothing happened. High-value test. |
| FR-UNH-012 | Bulk authorise where item 3 of 5 fails. | Items 1, 2, 4, 5 commit; item 3 in `errors[]`. UI must show a per-item result, not one global toast. |
| FR-UNH-013 | PO-to-FF loan transfer fails during authorisation. | Collected as a non-fatal error while the disbursement stands. Confirm the maker is told, and that the PO is not left half-transferred. |
| FR-UNH-014 | Customer is deactivated between create and authorise. | Define expected behaviour with the BA — the code has no check here. `ASSUMED` |
| FR-UNH-015 | An invoice on a pending request is deleted / rejected by another user. | Authorisation should refuse or exclude it. Currently nothing re-validates invoices at authorise time. |
| FR-UNH-016 | An invoice on a pending request matures before authorisation. | Same — the maturity filter applies only to selection. Financing a matured receivable is a credit-policy breach. |
| FR-UNH-017 | The anchor's financing percentage is reduced while a request is pending. | Eligible amounts shrink retroactively; the pending request now exceeds them. Nothing re-validates. Expect a defect. |
| FR-UNH-018 | The anchor limit is deactivated (new version created) while a request is pending. | The invoice vanishes from lists but the pending request still disburses. |
| FR-UNH-019 | A collection is recorded against an invoice on a pending request. | Capacity changes underneath the request. Verify the eventual disbursement does not exceed the now-lower eligible amount. |
| FR-UNH-020 | The database connection pool is exhausted during a large bulk authorise. | Clean failure, no half-written items, no leaked connections. Watch for the advisory lock leaking with a released connection. |
| FR-UNH-021 | System date function returns an unexpected value (EOD not run). | All date-derived logic — maturity filter, `created_on`, ledger date — must stay consistent. Note that ledger CR uses wall-clock `Date.now()` while DR uses the EOD date; on a day where they differ, the two legs of one transfer carry different dates. |
| FR-UNH-022 | Two products (FF and WF) draw against the same underlying PO. | Inner limit should catch the combined exposure — only if it is configured. Otherwise both draw in full. |

---

## Part 06 — Duplicate & reuse — the section that matters

Your twenty-five scenarios, plus what the code suggests you add. The first four get the full fifteen-field treatment because they are the most likely explanations of what you saw in UAT; the rest use the condensed form.

**The one query to run after every test in this part**

```sql
-- How many times is this invoice financed, and by whom?
SELECT d.invoice_id, d.payt_req_sum_id, s.requisition_id,
       d.requested_amount, d.is_deleted AS detail_deleted,
       s.is_deleted AS summary_deleted, ps.code AS status_code,
       d.company_anchor_id, d.is_refund
FROM   factoring_payment_request_details d
JOIN   factoring_payment_request_summary s ON s.id = d.payt_req_sum_id
JOIN   payment_status ps ON ps.id = s.payment_status_id
WHERE  d.invoice_id = '<invoice-uuid>'
ORDER  BY s.created_on;
```

Two rows with `status_code = '2'` (Done) and neither deleted = the invoice was financed twice. That is your defect evidence.

#### FR-DUP-001 — Same invoice added twice to the same Fund Request

- **Attacking** — The absence of both an in-payload dedup and a database unique constraint on `(payt_req_sum_id, invoice_id)`. Per-line eligibility is validated against a map built once, so each copy is measured against the *full* eligible amount independently.
- **Preconditions** — Invoice INV-1, eligible amount ৳100,000. Customer net fund availability > ৳200,000.
- **How** — Build the request normally with INV-1 at ৳60,000. Intercept the outgoing payload (see Part 12) and duplicate the invoice object so the array holds INV-1 twice at ৳60,000 each. Header total ৳120,000. Submit.
- **System should** — Reject with a duplicate-invoice error before any write.
- **User sees** — *"Invoice INV-1 appears more than once in this request."*
- **API returns** — `400`, `VALIDATION_ERROR` (or `DUPLICATE_RECORD`).
- **Database** — Zero new rows in summary and details.
- **Invoice status** — Unchanged.
- **FR status** — No request created.
- **Limit** — Untouched.
- **Txn record** — None.
- **Retryable** — Yes — after correcting the payload.
- **Duplicate risk** — **Yes, currently.** Expected failure: two detail rows, invoice financed ৳120,000 against a ৳100,000 capacity, and it appears twice in every downstream join including settlement.
- **Severity** — **P0 / Critical**
- **Defect class** — Missing input deduplication + missing database uniqueness constraint. Fix belongs in *both* layers.

#### FR-DUP-002 — Same invoice on two different Fund Requests

- **Attacking** — Whether the arithmetic guard actually holds across requests.
- **Preconditions** — INV-1 eligible ৳100,000, no prior draw.
- **How** — Create FR-A for ৳60,000. Do not authorise it. Reload the invoice list and create FR-B for the same invoice at ৳60,000.
- **System should** — Show INV-1 with eligible ৳40,000 after FR-A, and reject FR-B's ৳60,000 with *"Request amount for invoice INV-1 cannot exceed the eligible amount of 40000."* A second request for ৳40,000 or less must be accepted — **this is legal and expected**, so do not report the split draw itself as a defect.
- **API returns** — `400` `VALIDATION_ERROR` for the over-draw; `200` for ৳40,000.
- **Database** — Two detail rows summing to exactly ৳100,000, never more.
- **Invoice status** — `'P'` after FR-A, `'F'` after FR-B completes the capacity.
- **Limit** — Both pending requests consume net fund availability? **No** — pending requests are invisible to `netFundAvailableForDisbursement`, which reads the ledger. Record the figure before and after FR-A; if it did not move, that is FR-LIM-010.
- **Duplicate risk** — Low for the invoice; high for the customer-level limit.
- **Severity** — **P1 / High** if the over-draw is accepted.

#### FR-DUP-011 — Same invoice reused after the request was already authorised, via delete

- **Attacking** — Suspect S-04. The delete endpoint has no status precondition and soft-deletes detail rows, which removes them from the eligibility subtraction — while the disbursement stands.
- **Preconditions** — FR-A containing INV-1 at its full eligible amount, fully authorised, CBS transfer completed, ledger rows present.
- **How** — Call `PUT /fund-request/fund-request-isDeleted` with `[{ id: <FR-A id>, isDeleted: true }]` as an authorizer. Then reload the invoice list for that customer.
- **System should** — Refuse to delete a disbursed request: *"A disbursed fund request cannot be deleted."*
- **API returns** — `409` conflict.
- **Database** — No change to `is_deleted` on summary or details; `payment_status` stays Done.
- **Invoice status** — Unchanged. **Expected failure:** forced to `'P'` for every invoice on the request, regardless of prior state.
- **FR status** — Stays Done. Expected failure: becomes Deleted while its ledger entries remain.
- **Limit** — Utilisation must not drop — the loan still exists. Expected failure: the invoice's eligible amount is fully restored.
- **Txn record** — The original `transaction` and `ledger` rows must survive and remain linked to a visible request.
- **Duplicate risk** — **Yes — this is the cleanest path to financing one invoice twice with real money both times.** Follow through: after deleting, create a new request for the same invoice and authorise it. Then look at the settlement screen.
- **Severity** — **P0 / Critical**
- **Defect class** — Missing state precondition on a destructive endpoint; soft-delete used as a business operation on financially committed data.

#### FR-DUP-021 — Double-click Submit / the same id twice in a bulk authorise

- **Attacking** — Two things at once: the UI's global loading flag (S-12), and the bulk authorise loop's per-item commit that releases the advisory lock between passes (S-11).
- **Preconditions** — A request at the CAD Authorizer milestone. Network throttled to Slow 3G.
- **How** — **(a)** In the UI, click Authorise repeatedly during the request. **(b)** Via the API, send `[{id: X, statusId: "2"}, {id: X, statusId: "2"}]` in one call. **(c)** Send the same call twice in quick succession from two tabs.
- **System should** — Deduplicate ids in the array, or make the second pass fail the pending-milestone check. Exactly one authorisation regardless of path.
- **User sees** — One success. If the second pass is rejected it should say so — *"This request has already been authorised."* — not silently vanish into `errors[]`.
- **API returns** — `200` with one success and one `MILESTONE_NOT_FOUND` or `CONCURRENT_AUTHORIZATION` entry in `errors[]`.
- **Database** — **Exactly one** `payment_authorization` row for this summary; exactly one `transaction`; exactly two `ledger` rows.
- **Limit** — Utilisation increases once, by the request amount, not twice.
- **Txn record** — One CBS transfer. Check the CBS mock's request log directly — a second call that failed downstream still moved money.
- **Idempotent** — It must be. There is no idempotency key in the chain, so the only defence is the milestone state check.
- **Duplicate risk** — High. Run all three variants; they exercise different guards.
- **Severity** — **P0 / Critical**
- **Defect class** — Missing idempotency on a money-moving endpoint; array not deduplicated; client-side guard is not a guard.

### The remaining reuse scenarios

| ID | Scenario | Expected result | Risk |
|---|---|---|---|
| FR-DUP-003 | Same invoice submitted twice — identical payload sent twice. | Second submission is measured against the reduced eligible amount and rejected if it over-draws. Two separate requisitions is legitimate if capacity allows; verify Σ never exceeds capacity. | **P1** |
| FR-DUP-004 | Same invoice submitted by two different users sequentially. | User identity is irrelevant to eligibility — the second user must see the reduced amount. Confirm no per-user caching of the invoice list. | **P1** |
| FR-DUP-005 | Same invoice from two browser sessions of the same user, submitted simultaneously. | See FR-CON-001. One wins or both fit within capacity; combined draw never exceeds eligible. | **P0** |
| FR-DUP-006 | Same invoice, two different users, simultaneous submit. | Identical to above. There is no lock at creation, so this is a genuine race — run it 20 times. | **P0** |
| FR-DUP-007 | Same invoice after the request was Remade. | Remake updates in place. Capacity must not double-count the pre-remake amount. Check the detail row count did not grow. | **P1** |
| FR-DUP-008 | Same invoice after the request was Rejected. | Capacity fully released — **by design**. Reuse is expected and correct. Verify the released amount is exactly what was requested, not more. | **P2** |
| FR-DUP-009 | Rejected then re-submitted then rejected again, three cycles. | Eligible amount returns to the same value each time. No drift, no accumulation, no negative. | **P1** |
| FR-DUP-010 | Same invoice after the request was Deleted (while still Pending). | Capacity released. Legitimate. Confirm the invoice's `disbursement_status` is restored to something meaningful — currently it is forced to `'P'` even if it had never been drawn. | **P2** |
| FR-DUP-012 | Same invoice after full settlement. | Collection frees capacity, so the invoice may legitimately reappear. Verify the freed amount equals settlement + sales discount, and *excludes* AIT. | **P1** |
| FR-DUP-013 | Same invoice after partial settlement. | Partial capacity restored proportionally. Cross-check against the sales ledger report for the same customer. | **P1** |
| FR-DUP-014 | Same invoice after over-collection (settlement > requested). | The formula clamps with `GREATEST(0, …)`. Eligible must not exceed `fin_base × fp%`. This clamp is deliberate — verify it holds. | **P0** |
| FR-DUP-015 | Same invoice number under a different supplier. | Two genuinely different invoices. Both financeable independently. Confirm no report merges them by number. | **P2** |
| FR-DUP-016 | Same invoice number, same supplier, different anchor. | Determine with the BA whether this should be blocked at invoice creation. The eligibility subtraction keys on (supplier, anchor, invoice) — so these are treated as separate capacity pools. | **P1** |
| FR-DUP-017 | Two invoice records with different ids but identical number, supplier, anchor, amount and dates. | Check whether invoice creation rejects this (`INVOICE_NUMBER_ALREADY_EXISTS` exists as an error code — verify it fires). If both exist, both are financeable — the same commercial receivable funded twice. | **P0** |
| FR-DUP-018 | Invoice Excel file imported twice. | Second import rejected or deduplicated. Check the migration/import path separately — it is a different code path from manual creation and may not apply the same duplicate check. | **P0** |
| FR-DUP-019 | Duplicate invoice ids submitted through the API only (no UI). | Same as FR-DUP-001; listed separately because the UI cannot produce it and it must be blocked server-side. | **P0** |
| FR-DUP-020 | Modified payload: same invoice, second copy flagged `isRefund: true`. | The refund flag skips server-side eligibility recomputation entirely. The second copy would be accepted at any amount up to the ৳10 crore ceiling. **Run this one.** | **P0** |
| FR-DUP-022 | Browser refresh immediately after submit, then resubmit from the restored form. | Second submission measured against reduced capacity. No duplicate requisition with identical content and timestamps. | **P1** |
| FR-DUP-023 | Network timeout at 30s, then user retries. | The first request may have committed. Retry must not create a second requisition for the same content. Currently nothing prevents it — see Part 14. | **P0** |
| FR-DUP-024 | Response lost (kill the response mid-flight), user resubmits. | Same as above. This is the classic duplicate-order problem and the module has no idempotency key. | **P0** |
| FR-DUP-025 | Two requests created at the same millisecond for the same customer. | Requisition ids come from a Postgres sequence, so they must differ. Verify no collision, and that both are visible in the list. | **P2** |
| FR-DUP-026 | *Added:* invoice tampered to a different `buyerId` than its real anchor. | The prior-request subtraction joins on `company_anchor_id`. A row written with the wrong anchor is invisible to it — the invoice's capacity never decreases. Draw against it repeatedly. | **P0** |
| FR-DUP-027 | *Added:* un-delete a deleted request (`isDeleted: false`). | Capacity is re-consumed but `payment_status` stays Deleted, so the request is invisible in the UI while still holding limit. Ghost exposure. | **P1** |
| FR-DUP-028 | *Added:* same QE (quarter-end) invoice appearing under two anchors in settlement. | BANK-anchored quarter-end rows surface under *every* anchor of the supplier by design. **This may be exactly what you saw in UAT.** The guard is at settlement submit, not at list time — verify two concurrent collections under different anchors cannot both settle it. | **P0** |
| FR-DUP-029 | *Added:* partially-settled invoice included in two collections concurrently. | The settlement lock rejects `collection_status = 'F'` only. A `'P'` invoice can be selected by both. Verify Σ settlements cannot exceed the outstanding amount. | **P0** |
| FR-DUP-030 | *Added:* the same detail row updated by two remakes via a tampered `detailsId`. | The update writes by detail id with no check that the row belongs to the request being updated. Point request B's payload at request A's detail row. | **P0** |

---

## Part 07 — Concurrency & race conditions

> **Method**
>
> Two browser profiles is enough for the workflow races, but the amount races need real simultaneity. Capture one valid encrypted request from the browser (Network tab → Copy as cURL), then fire N copies with `xargs -P` or a 10-thread JMeter group with a synchronising timer. Repeat every race **at least 20 times** — a race that fails one time in eight will look like a pass on a single run. Between runs, reset with the query in Part 6.
>
> Known guard: an advisory lock at *authorisation* only, keyed by fund request id, released at commit. There is **no** lock at creation, none per invoice, none per customer. Predict outcomes accordingly.

| ID | Race | Expected | Risk |
|---|---|---|---|
| FR-CON-001 | User A and User B both select INV-1 (eligible ৳100,000) and both submit ৳100,000 at the same instant. | One succeeds, one is rejected for exceeding the eligible amount. Combined draw ≤ ৳100,000. **No lock exists here** — expect both to succeed. | **P0** |
| FR-CON-002 | Same as above but ৳60,000 each (fits individually, not together). | The subtler version — both pass their individual checks. Σ = ৳120,000 against ৳100,000 capacity. | **P0** |
| FR-CON-003 | Available limit ৳10,00,000. Two users each submit ৳7,00,000 simultaneously. | Combined exposure must not exceed the limit. One rejected with `EXCEEDED_NET_FUND_AVAILABILITY`. | **P0** |
| FR-CON-004 | Same as FR-CON-003 but at the *authorisation* step, two different requests, two different authorizers. | The advisory lock is per fund-request-id, so both proceed. Net fund availability is not re-checked at authorise at all. Inner limit is, but reads the ledger — and neither transaction has committed. Expect a limit breach. | **P0** |
| FR-CON-005 | Same request, two authorizers of the same role, simultaneous approve. | The advisory lock fires: one wins, the other gets `CONCURRENT_AUTHORIZATION`. This one should pass — verify it does, then verify the loser's item produced no partial writes. | **P1** |
| FR-CON-006 | Submit, then click Submit repeatedly before the response returns. | One requisition. See FR-DUP-021. | **P0** |
| FR-CON-007 | Invoice available at page load; another user consumes it fully before you submit. | Your submit is rejected with the recomputed eligible amount in the message. Stale UI is acceptable; a stale *decision* is not. | **P1** |
| FR-CON-008 | Authorise a request while the maker is simultaneously updating it. | Serialise or reject. Both paths write to the same summary. Watch for the authoriser disbursing the pre-edit amount while the post-edit lines are stored. | **P0** |
| FR-CON-009 | Two makers update the same request simultaneously (last-write-wins test). | Second write should conflict, not silently overwrite. There is no version column and no optimistic locking — expect silent loss. | **P1** |
| FR-CON-010 | Authorise while another user deletes the same request. | One must lose. Worst case: deleted *and* disbursed. | **P0** |
| FR-CON-011 | Reject and authorise the same request simultaneously. | Advisory lock covers this — verify. Then check the milestone: one rolls back while the other forwards. | **P0** |
| FR-CON-012 | Two different requests sharing one invoice, authorised simultaneously. | Different lock keys, so both proceed. Nothing re-validates invoice eligibility at authorise. Combined draw can exceed the invoice's capacity. | **P0** |
| FR-CON-013 | Bulk authorise 20 requests for the same customer in one call. | Sequential per item, so the ledger updates between items — inner limit should catch the breach mid-loop. Verify the items after the breach fail cleanly rather than aborting the loop (see FR-UNH-011). | **P0** |
| FR-CON-014 | Two users bulk-authorise overlapping sets of requests. | Per-item locks mean each item is safe; the aggregate limit is not. | **P0** |
| FR-CON-015 | Create a request while an admin reduces the customer's credit limit. | Whichever commits second must see the other. Test both orderings. | **P1** |
| FR-CON-016 | Create a request while the anchor's financing percentage is being changed. | The anchor limit is versioned by deactivate-then-insert. Submitting in that window may find zero active rows and drop the invoice from eligibility mid-flight. | **P1** |
| FR-CON-017 | Record a collection against an invoice while a request using it is being authorised. | Both change the loan balance. Verify the ledger nets correctly and the outstanding figure is right afterwards. | **P0** |
| FR-CON-018 | Settle an invoice while a fund request for it is pending. | Capacity moves under the pending request. Authorise afterwards and check for over-financing. | **P0** |
| FR-CON-019 | The maturity auto-settlement cron fires while a manual authorisation is in flight. | No user is present for the cron path — verify it takes the same locks. This is where unattended double-settlement lives. | **P0** |
| FR-CON-020 | The failed-transaction auto-retry cron fires while a user manually retries the same item. | Exactly one transfer. No idempotency key exists — this is a high-probability duplicate. | **P0** |
| FR-CON-021 | The settlement-sync service processes an invoice while a collection is being created for it. | Same invoice, two writers, different services, different connections. | **P0** |
| FR-CON-022 | Two collections including the same BANK-anchored QE invoice, under different anchors, submitted together. | The row lock at settlement should let only the first through. Verify — this is the guard the code comments claim exists. | **P0** |
| FR-CON-023 | PO-to-FF loan transfer running while a second fund request for the same customer is authorised. | Both touch the loan balance during one authorisation window. | **P1** |
| FR-CON-024 | Group limit: two *different companies in the same group* each submit an amount that fits alone but breaches the group ceiling together. | The group check runs on a separate connection outside the request transaction, so it cannot serialise. Expect a breach. | **P0** |
| FR-CON-025 | Inner limit: FF and WF requests for the same customer authorised simultaneously. | Both read ledger utilisation before either commits. Combined exposure exceeds the inner limit. | **P0** |
| FR-CON-026 | A user's role or permission is revoked mid-authorisation. | Casbin policy is loaded once at startup — confirm whether revocation takes effect without a restart. If not, that is a finding on its own. | **P1** |
| FR-CON-027 | Session expires between the permission check and the CBS call. | The transfer either completes atomically or not at all. It must not half-run. | **P1** |
| FR-CON-028 | 50 concurrent creates for 50 different customers. | Baseline load. Watch the connection pool — each create holds a connection across an awaited email send. | **P2** |
| FR-CON-029 | Connection pool exhausted by long-running creates while an authorisation needs a connection. | Clean queueing or clean failure. No advisory lock leaked to the pool with a released connection. | **P1** |
| FR-CON-030 | Requisition id generation under 100 concurrent creates. | All ids unique and gapless-or-defensibly-gapped. Sequence must not be reused after a rollback in a way that produces a duplicate display id. | **P2** |
| FR-CON-031 | Authorise the same request from two *different roles* that both have a pending milestone (dual-role user). | Both may pass the milestone check with different role ids. Combined with the missing four-eyes guard, one person completes both steps. | **P0** |
| FR-CON-032 | Delete and remake the same request simultaneously. | Deterministic outcome. Not: deleted summary with newly inserted detail rows attached to it. | **P1** |

---

## Part 08 — Workflow & state transitions

Two state machines run in parallel and can disagree: the **workflow milestone chain** (which the UI displays) and **`payment_status_id`** (which reports and the eligibility query read). Every test below should assert on *both*.

### 8.1 The real states

| Displayed | Milestone | `payment_status` | Reachable from |
|---|---|---|---|
| Pending | current role's milestone = Pending | `1` | Create; Remake; Reject (rolls back) |
| Done | all milestones Done | `2` | Final authorisation |
| Rejected | rolled back one step | `3` | Any approver rejecting |
| Deleted | unchanged | `5` | The delete endpoint, from *any* state |

There is no Draft, no Cancelled, no Processed, no Failed, and no Settled state on the fund request itself. Settlement is tracked on the invoice and in the collection tables. If your test plan references those states, map them to this set first or you will write unrunnable cases.

### 8.2 Invalid transitions to attempt

Each is executed by calling the endpoint directly with the target state, bypassing whatever the UI offers.

| ID | Attempt | System must prevent by | Risk |
|---|---|---|---|
| FR-STATE-001 | Done → authorise again (`statusId: 2`). | The pending-milestone check: no milestone is Pending. Assert no second `payment_authorization` row and no second CBS call. | **P0** |
| FR-STATE-002 | Done → reject (`statusId: 3`). | Same check. If it succeeds, the disbursed request's capacity is released → the invoice can be financed again with the loan outstanding. | **P0** |
| FR-STATE-003 | Rejected → authorise directly, without a remake. | The milestone rolled back to the maker, so an approver's milestone is not Pending. Verify. | **P0** |
| FR-STATE-004 | Deleted → authorise. | No status precondition exists in the authorise path. Expect this to be possible. | **P0** |
| FR-STATE-005 | Deleted → update (remake). | Same. A deleted request that is edited becomes a live request with a Deleted status. | **P1** |
| FR-STATE-006 | Done → update (edit the amount of a disbursed request). | No status precondition in the update service. If it succeeds, the stored amount no longer matches the ledger. | **P0** |
| FR-STATE-007 | Pending → authorise using a role whose milestone is *later* in the chain (skip a step). | The milestone lookup requires that role's own milestone to be Pending. This is the workflow-bypass test. | **P0** |
| FR-STATE-008 | Send an undefined status code (`4`, `0`, `"2 "`, `"02"`). | Validator rejects. Assert nothing falls through to a default branch — status `4` is not in the enum but may not be explicitly rejected either. | **P1** |
| FR-STATE-009 | Done → delete. | See FR-DUP-011 / S-04. The headline test of this section. | **P0** |
| FR-STATE-010 | Deleted → delete again. | Idempotent no-op. Must not re-reset invoice statuses a second time. | **P2** |
| FR-STATE-011 | Rejected → delete. | Both release capacity. Assert capacity is released *once*, not counted twice anywhere. | **P2** |
| FR-STATE-012 | Deleted → un-delete (`isDeleted: false`). | Restores `is_deleted` but leaves `payment_status = 5`. Ghost request holding limit while invisible. See S-10. | **P1** |
| FR-STATE-013 | Remake a request that is at the CAD Authorizer step (not sent back to the maker). | Should require the request to be with the maker. Note the update path forwards the workflow as if approved — so an edit at a late stage may advance the chain. | **P0** |
| FR-STATE-014 | Update a request whose `wfId` in the payload points at a different request's workflow. | The update uses the client-supplied `wfId` for the workflow call. Ownership must be verified server-side. | **P0** |
| FR-STATE-015 | Browser Back after authorising, then click Authorise again on the stale page. | Rejected with a clear "already actioned" message, not a silent failure or a second transfer. | **P1** |
| FR-STATE-016 | Refresh during authorisation (kill the tab mid-request). | The server-side transaction completes or rolls back atomically. Reload and assert exactly one authorisation. | **P0** |
| FR-STATE-017 | Open an old detail URL after another user changed the status; act on it. | Server rejects on current state. The UI must refetch rather than trusting cached RTK Query data. | **P1** |
| FR-STATE-018 | Two tabs open on the same request; approve in one, reject in the other. | Second action rejected on current state. | **P1** |
| FR-STATE-019 | Reject at the *first* milestone (nothing to roll back to). | Defined behaviour, not a 500. Check what the rollback lookup returns with no previous milestone. | **P2** |
| FR-STATE-020 | Authorise a request whose workflow record was deleted or whose milestones are all NULL. | Clean `MILESTONE_NOT_FOUND`. Note the summary query inner-joins milestones — such a request may become invisible entirely. | **P1** |

---

## Part 09 — Limits & financial calculation

### 9.1 What the numbers actually mean

```sql
eligibleAmountForDisbursement = Σ (sales-ledger balance × financing %)   -- per anchor, summed
loanOutstanding               = ledger DR − ledger CR on the loan account   -- disbursed only
netFundAvailableForDisbursement
    = LEAST(eligibleAmountForDisbursement, credit_limit) − loanOutstanding
limitFree                     = credit_limit − loanOutstanding
innerLimitUtilisation         = ledger DR − CR across FF (+WF +HRF) loan accounts
```

**The consequence to build tests around:** every limit figure is derived from the *ledger*, and the ledger only moves at disbursement. **Pending fund requests are completely invisible to the limit.** A maker can stack N pending requests that each pass the check individually and together far exceed the limit; whether they all disburse then depends entirely on the re-checks at authorisation — and net fund availability is *not* among those re-checks.

| ID | Test | Expected | Risk |
|---|---|---|---|
| FR-LIM-001 | Request exactly equal to net fund availability. | Accepted (check is strictly greater-than). | **P2** |
| FR-LIM-002 | Available + 0.01. | Rejected, `EXCEEDED_NET_FUND_AVAILABILITY`. | **P0** |
| FR-LIM-003 | Available − 0.01. | Accepted; remaining availability = 0.01 exactly. | **P1** |
| FR-LIM-004 | Exactly ৳10,00,00,000. | Accepted (ceiling check is `>`). | **P2** |
| FR-LIM-005 | ৳10,00,00,000.01. | Rejected, `EXCEEDED_MAXIMUM_AMOUNT_LIMIT`. Note the validator's per-field max is also ৳1,000,000,000 — determine which fires first and that the message is comprehensible. | **P1** |
| FR-LIM-006 | Ten sequential requests each just under the limit. | Cumulative check must catch the breach. Since pending requests don't move the ledger, expect all ten to be created. | **P0** |
| FR-LIM-007 | Then authorise all ten. | The ledger moves per authorisation, so inner limit should stop the breach mid-way — *if* inner limit is configured. Without it, nothing stops them. Run with inner limit both on and off. | **P0** |
| FR-LIM-008 | Credit limit reduced below current utilisation after disbursement. | Net availability goes negative. Verify the UI and reports render a negative gracefully and no new request is accepted. | **P1** |
| FR-LIM-009 | Credit limit reduced between create and authorise. | Authorisation must re-check. It does not re-check net fund availability. Expect over-limit disbursement. | **P0** |
| FR-LIM-010 | Compare net fund availability before and after creating a pending request. | Document the actual behaviour and confirm with the BA whether pending requests *should* reserve limit. This determines whether FR-LIM-006 is a defect or a design decision. | **P0** |
| FR-LIM-011 | Credit limit increased between create and authorise. | Larger amount should not become available without a new request. | **P2** |
| FR-LIM-012 | Limit expires (end date passes) while a request is pending. | Only `is_active` is checked. An expired-but-active limit still finances. Confirm expiry handling with the BA. `ASSUMED` |  |
| FR-LIM-013 | Limit set inactive / blocked / forcefully locked while a request is pending. | Authorisation must refuse. Test the forceful-lock flag specifically — the UI reacts to it, verify the server does. | **P0** |
| FR-LIM-014 | Anchor limit deactivated and re-created with a new financing percentage. | Eligible amounts change retroactively for *existing* invoices. Confirm this is intended; it re-prices past receivables. | **P1** |
| FR-LIM-015 | Two active anchor limit rows for the same supplier/anchor (data anomaly). | The eligibility query would return the invoice once per active row. Deliberately create this state and confirm it cannot happen — or that it is handled. | **P0** |
| FR-LIM-016 | Financing percentage of 0, 100, and >100. | 0 → eligible 0, invoice not listed. 100 → full invoice financeable. >100 → should be impossible; if a limit can be saved with 110%, the invoice is over-financed by design. | **P0** |
| FR-LIM-017 | Group limit exactly met, then +0.01. | `EXCEEDED_GROUP_LIMIT` with the utilisation figures in the message. | **P0** |
| FR-LIM-018 | Group limit where one member has negative utilisation. | Negative members are clamped to 0 before summing — verify a member's over-collection cannot create group headroom. | **P1** |
| FR-LIM-019 | Inner limit with WF and HRF inclusion toggled on and off. | Utilisation set changes accordingly. Verify the product codes summed match the configuration. | **P1** |
| FR-LIM-020 | Rounding: invoice ৳1,000,000.005 at 79.5% financing. | `numeric(20,2)` in the column, floating point in the JavaScript comparison. Find the case where the JS check passes and the stored value differs, or vice versa. Test amounts ending .005, .015, .025. | **P0** |
| FR-LIM-021 | Σ of many small lines vs one large line, same total. | Identical stored total. Watch for accumulated floating-point drift across 500 lines. | **P1** |
| FR-LIM-022 | Header total vs Σ line amounts after a remake that changed one line. | Must agree. The header is client-supplied on both create and update — this will diverge if the client is wrong or tampered. | **P0** |
| FR-LIM-023 | Ledger DR total vs CR total for one disbursement. | Equal and opposite, same amount as `total_requested_amount`. Also check the two legs carry consistent dates. | **P0** |
| FR-LIM-024 | Loan outstanding after: disburse ৳100k → collect ৳40k → disburse ৳30k. | Outstanding ৳90k. Cross-check against the customer report, the sales ledger report and the fund disbursement report — all three should agree. | **P0** |
| FR-LIM-025 | Collection with AIT: settlement ৳50k, sales discount ৳5k, AIT ৳2k. | Loan credited ৳55k (AIT excluded); receivable base reduced by ৳57k (AIT included). Getting these two backwards is a classic and would silently change every eligible amount. | **P0** |
| FR-LIM-026 | Over-collection: settle more than was ever drawn. | Eligible amount clamps at `fin_base × fp%` and never exceeds it. Verify the `GREATEST(0, …)` clamp holds. | **P0** |
| FR-LIM-027 | Invoice fully collected, then check eligible amount. | `fin_base` → 0, eligible → 0, invoice drops off the list. Not a negative number. | **P1** |
| FR-LIM-028 | Unallocated cash present for the customer. | Confirm whether it is included in or excluded from availability — the report functions have been revised specifically around this. Cross-check the unallocation screen. | **P1** |

---

## Part 10 — Invoice eligibility

For each state: is the invoice *selectable* (appears in the list), and is it *submittable* (survives the server-side recheck)? The two are separate code paths and can disagree — that gap is where bugs live.

| ID | Invoice state | Selectable | Submittable | Note |
|---|---|---|---|---|
| FR-ELG-001 | Approved, unmatured, undrawn | Yes | Yes | Baseline. |
| FR-ELG-002 | Approval workflow still Pending | No | No | Requires CAD Authorizer = Done. |
| FR-ELG-003 | Invoice rejected in its own workflow | No | No | Confirm by submitting its id directly. |
| FR-ELG-004 | Maturity date = today | No | No | Filter is strictly `>`. Confirm the business wants same-day exclusion — this is an off-by-one worth asking about. |
| FR-ELG-005 | Maturity date = tomorrow | Yes | Yes | Boundary pair with the above. |
| FR-ELG-006 | Matured yesterday | No | No | But if it was already on a pending request, it still disburses. See FR-UNH-016. |
| FR-ELG-007 | Fully drawn (eligible = 0) | No | No | Excluded by `eligibleAmount > 0`. |
| FR-ELG-008 | Partially drawn | Yes | Yes, up to remaining | Core positive case. |
| FR-ELG-009 | Fully settled | Depends | Depends | Collection frees capacity, so it may legitimately reappear. **Do not assume this is a bug** — confirm the intended policy with the BA and record the answer. |
| FR-ELG-010 | Partially settled | Yes | Yes | Capacity restored proportionally. |
| FR-ELG-011 | Belongs to a different supplier | No | No | Submit its id anyway — must be rejected, not silently accepted. |
| FR-ELG-012 | Belongs to a different anchor of the same supplier | Yes, under that anchor | Yes | But submitting it with a *mismatched* `buyerId` is FR-DUP-026. |
| FR-ELG-013 | Anchor has no active limit row | No | No | Inner join drops it entirely — with no explanation in the UI. Usability finding at minimum. |
| FR-ELG-014 | Invoice amount = 0 | No | No | Eligible computes to 0. |
| FR-ELG-015 | Invoice amount = 0.01 | Yes if fp% keeps it > 0 | Yes | At 79%, eligible = 0.0079 → rounds to 0.01 or 0.00. Determine which and whether the row is usable. |
| FR-ELG-016 | Invoice amount at the maximum permitted | Yes | Capped by the ৳10 crore ceiling | Boundary. |
| FR-ELG-017 | Invoice soft-deleted | ? | ? | The eligibility query has **no `is_deleted` filter on the invoice table**. If invoices can be soft-deleted, verify they disappear. `Test this.` |
| FR-ELG-018 | Supplier company inactive | ? | ? | No active check found in the eligibility query. `ASSUMED` |
| FR-ELG-019 | Anchor company inactive | ? | ? | Same. |
| FR-ELG-020 | Invoice missing maturity date (NULL) | No | No | `NULL > date` is NULL, so the row is filtered. Confirm no crash and consider whether silent exclusion is acceptable. |
| FR-ELG-021 | Maturity date before invoice date | Yes if still future | Yes | Nothing validates the ordering at fund-request time. Should be blocked at invoice creation — verify there. |
| FR-ELG-022 | Invoice date in the future | Yes | Yes | Not filtered. Financing an invoice not yet issued is a policy question. `ASSUMED` |
| FR-ELG-023 | Linked to a purchase order with an outstanding PO loan | Yes | Yes | The PO-settlement block is currently **commented out** in the create path. Confirm with the BA whether it should be enforced; if yes, this is an open gap. |
| FR-ELG-024 | Quarter-end interest / LPC accrual row | Yes, in settlement lists | n/a | BANK-anchored rows surface under every anchor. See FR-DUP-028. |
| FR-ELG-025 | Refundable invoice | Yes, from a separate source | Yes, **without eligibility recheck** | The refund path bypasses the server-side recomputation. Highest-risk row in this table. |
| FR-ELG-026 | Invoice already on a pending request by another user | Yes, at reduced eligible | Yes, up to remaining | Correct behaviour — verify the reduction is exact. |
| FR-ELG-027 | Invoice on a rejected request | Yes, full capacity | Yes | By design. |
| FR-ELG-028 | Invoice on a soft-deleted request | Yes, full capacity | Yes | By design — and the mechanism behind S-04. |

### Dates, credit period and maturity

| ID | Case | Expected |
|---|---|---|
| FR-DATE-001 | Invoice date = system date. | Accepted. |
| FR-DATE-002 | Invoice date one year in the past, maturity still future. | Accepted — age alone is not a filter. Confirm the business is comfortable with that. |
| FR-DATE-003 | Maturity = invoice date (zero credit period). | Not financeable (maturity is not in the future). |
| FR-DATE-004 | Maturity before invoice date. | Should be blocked at invoice creation. Verify there, then confirm the fund request cannot use it. |
| FR-DATE-005 | Maturity on 29 Feb of a leap year; and 29 Feb in a non-leap year. | Valid / rejected respectively, at invoice creation. |
| FR-DATE-006 | Maturity on the 31st for a 30-day month; month-end and year-end boundaries. | No off-by-one in the millisecond comparison. Test 31 Dec 23:59:59.999 and 1 Jan 00:00:00.000. |
| FR-DATE-007 | System date function returns a value different from wall-clock (EOD not rolled). | All date comparisons use the system date consistently. Note the ledger CR leg uses wall-clock while the DR leg uses the EOD date — assert both legs of one transfer. |
| FR-DATE-008 | Browser timezone set to UTC−11 and UTC+13; submit near midnight. | Dates are epoch milliseconds, so the stored value must not shift by a day. Test the display too. |
| FR-DATE-009 | Maturity falls on a Friday/Saturday or a public holiday. | Confirm whether holiday shifting applies. Nothing in the fund request path handles it. `ASSUMED` |
| FR-DATE-010 | `wfStartDate` set to 0, negative, or year 2100. | Validated as a bigint but not range-checked. A nonsensical workflow start date may make milestones unfindable. |

---

## Part 11 — Remake, reject and delete

> **Two behaviours to know before writing these**
>
> **One:** the update path calls the workflow service with the *approved* status code — so a remake *forwards* the milestone rather than merely saving. Assert the milestone position after every remake. **Two:** the update path never deletes detail rows, so removing a line is a no-op in the database (S-05).

| ID | Test | Expected | Risk |
|---|---|---|---|
| FR-RMK-001 | Remake after rejection, no changes at all. | Accepted. Change log records an empty or no-op entry. Milestone re-enters the chain at the right step. | **P2** |
| FR-RMK-002 | Remake after rejection, reducing one line amount. | Detail row updated in place, same row id. Capacity recalculated. Change log shows old → new. | **P1** |
| FR-RMK-003 | Remake increasing a line amount above its eligible amount. | Rejected. Note the update path uses a special eligibility query that *excludes this request's own* prior amount — verify it excludes exactly one request's contribution, not more. | **P0** |
| FR-RMK-004 | Remake increasing the amount to exactly the recomputed eligible amount. | Accepted; invoice becomes `'F'`. | **P1** |
| FR-RMK-005 | Remake adding a new invoice. | New detail row inserted. Header total updated. New invoice's capacity consumed. | **P1** |
| FR-RMK-006 | Remake *removing* an invoice. | Detail row deleted or soft-deleted; invoice's `disbursement_status` restored; capacity released. **Expected failure:** the row survives, the invoice stays committed, and the request disburses an invoice the maker believes they removed. Verify by row count, not by the UI. | **P0** |
| FR-RMK-007 | Remake removing *all* invoices (empty array). | Rejected by the validator. Confirm nothing was written before the rejection. | **P1** |
| FR-RMK-008 | Remake after the customer's limit was reduced below the request amount. | Rejected with `EXCEEDED_NET_FUND_AVAILABILITY`. Note the update path does *not* re-check group or inner limit — so those breaches pass here even though create blocks them. | **P0** |
| FR-RMK-009 | Remake after one of its invoices matured. | Should be rejected or the line dropped with a message. Nothing checks maturity at update. | **P0** |
| FR-RMK-010 | Remake after one of its invoices was fully collected. | Eligible recomputed; over-draw rejected. | **P1** |
| FR-RMK-011 | Five consecutive remakes. | Five change-log entries, in order, each with correct old/new values. No capacity drift after each cycle — measure the eligible amount at every step and confirm it returns to the same value for the same line amount. | **P0** |
| FR-RMK-012 | Remake submitted twice (double-click Update). | One change-log entry, one set of updates, no duplicated inserted lines. | **P0** |
| FR-RMK-013 | Remake while another user authorises the request. | See FR-CON-008. | **P0** |
| FR-RMK-014 | Remake with browser refresh mid-request. | Atomic — either the whole update or none of it. | **P1** |
| FR-RMK-015 | Remake with a `detailsId` belonging to a *different* fund request. | Rejected. Currently the update writes by detail id with no ownership check in the SQL. | **P0** |
| FR-RMK-016 | Remake of an authorised (Done) request. | Rejected — no status precondition exists. See FR-STATE-006. | **P0** |
| FR-RMK-017 | Remake of a deleted request. | Rejected. See FR-STATE-005. | **P1** |
| FR-RMK-018 | Attachments: add on remake, delete on remake, delete all. | Change log records attachment changes. Deleted files are actually removed and no longer downloadable by id. | **P2** |
| FR-RMK-019 | After remake, check `created_by` on the summary. | Should still be the original maker. **Expected failure (S-08):** overwritten with whoever performed the update. | **P2** |
| FR-RMK-020 | After remake, check the detail row's `updated_by`. | Should be the acting user. Currently hard-coded to `"System"` — audit loss. | **P2** |
| FR-RJT-001 | Reject with remarks; check remarks history. | Appended, not replaced. Prior remarks preserved with author and timestamp. | **P2** |
| FR-RJT-002 | Reject with empty remarks. | Confirm with the BA whether a reason is mandatory. Optional in the validator today. | **P2** |
| FR-RJT-003 | Reject, then immediately check the invoice list. | Full capacity restored. Invoice `disbursement_status` is *not* reset — it still reads `'F'` or `'P'`. Flag as a data-integrity defect even though eligibility is correct. | **P1** |
| FR-RJT-004 | Reject → remake → reject → remake, twice. | Stable. No accumulation in remarks history, change log or capacity. | **P1** |
| FR-DEL-001 | Delete a pending request; verify invoice statuses afterwards. | Every invoice on it is forced to `'P'` — including invoices that had never been drawn and should return to their original state. Report as data corruption. | **P1** |
| FR-DEL-002 | Delete with a non-existent request id. | Clean 404-style error, not a silent success. | **P2** |
| FR-DEL-003 | Delete with an id belonging to another company. | Blocked by the company-ownership resolver. Verify with a real cross-company id. | **P0** |
| FR-DEL-004 | Delete an array of several requests in one call. | The handler destructures only the *first* element — the rest are silently ignored. Confirm and report: a bulk delete that reports success while deleting one item. | **P1** |

---

## Part 12 — API & payload manipulation

> **How to tamper when every payload is encrypted**
>
> Request bodies are hybrid-encrypted in the browser (AES-256-GCM payload + RSA-wrapped key) before they leave, so a proxy sees only `{encryptedPayload, encryptedSymmetricKey, iv, authTag}`. Editing that in Burp is not practical. Three approaches that are:
>
> Note that encryption is *transport* protection, not authorisation. Everything below must be rejected by server-side logic, not by the difficulty of producing the payload.
>
> 1. **Browser console (best).** Call the app's own encrypt-and-send layer with a payload you construct. You get a genuine, correctly-encrypted, correctly-CSRF'd request with arbitrary contents.
> 2. **Local build with encryption disabled.** Run the frontend against the test API with the auto-encryption branch short-circuited, then use Burp normally. Best for repeatable regression runs.
> 3. **Script the client crypto.** Reimplement the encryption in a Node or Python script using the public key the app fetches. Best for the concurrency runs in Part 7, where you need many identical requests fired together.

| ID | Tamper | Must be rejected by | Risk |
|---|---|---|---|
| FR-API-001 | `grandTotalRequestedAmount` raised far above Σ lines. | Server recomputation of the header total before storing. **Currently stored verbatim and later disbursed.** The single highest-value tamper in this module (S-01). | **P0** |
| FR-API-002 | `grandTotalInvoiceAmount` altered. | Same. Corrupts every report keyed on invoice value. | **P1** |
| FR-API-003 | `eligibleAmount` on a line raised. | Ignored — the server recomputes. Verify it truly is ignored on create *and* update. | **P0** |
| FR-API-004 | `isRefund: true` added to an ordinary line. | Refund lines skip the eligibility recomputation entirely and take the client's `eligibleAmount`. There must be a server-side check that the invoice is genuinely refundable. | **P0** |
| FR-API-005 | `invoiceAmount` on a line altered. | Stored on the detail row denormalised. Does not change eligibility, but does change what every report shows. Must be sourced from the invoice table. | **P1** |
| FR-API-006 | `buyerId` changed to a different anchor. | Written to `company_anchor_id`, which is a join key in the capacity subtraction. A mismatched anchor makes the draw invisible to future eligibility checks (FR-DUP-026). | **P0** |
| FR-API-007 | `supplierId` (CBS id) changed to another customer. | Casbin company-ownership resolver. Verify with a real second company, not a fabricated id. | **P0** |
| FR-API-008 | `supplierCompanyId` and `supplierId` made to disagree on update. | Server must derive one from the other, not trust both. | **P0** |
| FR-API-009 | `motherLimitId` changed to another customer's limit. | Required by the update validator. Confirm it is validated for ownership, not just format. | **P0** |
| FR-API-010 | `id` on update changed to another company's fund request. | Company resolver + Casbin. Test cross-company and same-company-different-user. | **P0** |
| FR-API-011 | `detailsId` pointing at another request's detail row. | Ownership check in the update SQL. Currently the update is `WHERE id = $1` only. | **P0** |
| FR-API-012 | `wfId` changed to another request's workflow. | The update and status paths pass the client's `wfId` into workflow calls. | **P0** |
| FR-API-013 | `statusId` set to `2` (Done) by a non-CAD role. | The role must own a pending milestone, and only the CAD Authorizer role triggers disbursement. Verify a mid-chain role sending status 2 forwards without moving money. | **P0** |
| FR-API-014 | `statusId` set to `5` (Deleted) via `update-status`. | Only the delete endpoint should produce Deleted. Check the status code is whitelisted. | **P1** |
| FR-API-015 | Duplicate ids in the `update-status` array. | Deduplication or the milestone check. See S-11 / FR-DUP-021. | **P0** |
| FR-API-016 | 1,000-element `update-status` array. | No maximum defined. Measure duration and connection hold; each item is a separate transaction on one connection. | **P1** |
| FR-API-017 | Mandatory field removed (`invoices`, `supplierId`, `wfProjectId`). | Validator, with a field-specific message. | **P2** |
| FR-API-018 | Unexpected extra fields (`isDeleted`, `paymentStatusId`, `createdBy`, `authorizerId`) injected. | The create repo spreads the request body — verify unknown fields cannot reach a column. Try `authorizerId` and `isRefund` at summary level specifically. | **P0** |
| FR-API-019 | Wrong datatypes: array where a number is expected, object where a string is expected. | Validator. No unhandled 500, no stack trace in the response. | **P2** |
| FR-API-020 | Replay a captured create request verbatim, three times. | Three requisitions is arguably correct, but each must respect the reduced capacity. Assert Σ draws ≤ eligible. | **P0** |
| FR-API-021 | Replay a captured `update-status` authorise request. | Second replay must fail the pending-milestone check. Assert one `payment_authorization` row. | **P0** |
| FR-API-022 | Replay a captured request from a *previous day*. | Same guards. Check whether CSRF token and session lifetimes bound the replay window. | **P1** |
| FR-API-023 | Call `update-status` directly without ever visiting the UI. | Works by design — the point is that all guards are server-side. Confirm they are. | **P0** |
| FR-API-024 | Call `POST /fund-request/refund` as a low-privileged user. | **No `enforcePermission` and no validator on this route.** (S-07) | **P0** |
| FR-API-025 | `GET /fund-request/invoices/:supplierId` for a company you do not belong to. | No permission middleware on this route. Information disclosure of another customer's receivables. | **P0** |
| FR-API-026 | `GET /fund-request/companies` as a customer user. | No permission middleware. Enumerates the bank's customer list. | **P1** |
| FR-API-027 | `GET /fund-request/download/:id` with another company's attachment id. | Only validates UUID format. Verify ownership is checked before the file is served. | **P0** |
| FR-API-028 | `DELETE /fund-request/files/:id` for another company's attachment. | Same. Destructive, so higher severity. | **P0** |
| FR-API-029 | Request without a CSRF token, and with another session's token. | Rejected by CSRF middleware on all mutating routes. | **P1** |
| FR-API-030 | Expired / tampered / `alg:none` JWT. | 401 from the auth middleware. Check the auth service rejects an unsigned token. | **P0** |
| FR-API-031 | Valid token, role claim edited to an authorizer role. | Signature invalidates it. If the role is read from the token rather than the database, that is a critical finding on its own. | **P0** |
| FR-API-032 | Unencrypted plaintext body sent to an endpoint expecting encryption. | Clean rejection, not a partial parse. | **P2** |
| FR-API-033 | Malformed encryption envelope (bad auth tag, wrong iv length). | Clean rejection, no oracle in the error message that distinguishes padding from key failure. | **P1** |
| FR-API-034 | Multipart form with the encrypted field present but files omitted, and vice versa. | Both halves validated together. | **P2** |

**What must be enforced server-side, without exception**

- Recomputation of every monetary total from the line rows — **never store a client-supplied aggregate.**
- Recomputation of every eligible amount, on every path including refund lines.
- Uniqueness of invoice ids within a request, and a database constraint behind it.
- Ownership of every id in the payload: fund request, detail row, invoice, limit, workflow, attachment.
- The current state of the request before any update, authorise or delete.
- The acting user's milestone position — never a role or status supplied by the client.
- Every limit check, re-run at authorisation, not only at creation.

---

## Part 13 — Database & data integrity

**Invariants — run these as SQL assertions after every test session**

```sql
-- 1. No invoice appears twice in one fund request
SELECT payt_req_sum_id, invoice_id, count(*)
FROM factoring_payment_request_details
WHERE is_deleted = false GROUP BY 1,2 HAVING count(*) > 1;

-- 2. Header total equals the sum of its live lines
SELECT s.id, s.requisition_id, s.total_requested_amount, SUM(d.requested_amount) AS line_sum
FROM factoring_payment_request_summary s
JOIN factoring_payment_request_details d ON d.payt_req_sum_id = s.id AND d.is_deleted = false
WHERE s.is_deleted = false
GROUP BY 1,2,3 HAVING s.total_requested_amount <> SUM(d.requested_amount);

-- 3. No invoice drawn beyond its financeable capacity
--    (compare Σ live requested_amount per invoice against invoice_amount × financing %)

-- 4. Exactly one authorisation per disbursed request
SELECT payment_request_summary_id, count(*) FROM payment_authorization
GROUP BY 1 HAVING count(*) > 1;

-- 5. Every disbursed request has exactly one transaction and two balanced ledger rows
-- 6. Every ledger row belongs to a transaction that belongs to a live authorisation
-- 7. No fund request is Done in payment_status while its milestones are still Pending
-- 8. No settlement total exceeds the disbursed total for the same invoice
```

| ID | Risk | How to provoke it | Risk |
|---|---|---|---|
| FR-DB-001 | Duplicate invoice→request relationship. | FR-DUP-001. Invariant 1. **There is no unique index to prevent it** — recommend one as part of the fix. | **P0** |
| FR-DB-002 | Header total ≠ Σ lines. | FR-API-001, or any remake that skips a zero-amount line. Invariant 2. | **P0** |
| FR-DB-003 | Two `payment_authorization` rows for one request. | FR-DUP-021, FR-STATE-001. Invariant 4. | **P0** |
| FR-DB-004 | `payment_status` and milestone status disagree. | Un-delete (FR-STATE-012); any error between the workflow call and the status update. Invariant 7. | **P1** |
| FR-DB-005 | Fund request status updated but invoice status not. | Reject a request — invoice keeps `'F'`. Reproducible every time (FR-RJT-003). | **P1** |
| FR-DB-006 | Invoice status updated but no request exists. | Delete a request: invoices are forced to `'P'` with no live request behind them. | **P1** |
| FR-DB-007 | Transaction row without ledger rows, or unbalanced ledger. | Kill the process between the transaction insert and the second ledger insert. Invariants 5–6. | **P0** |
| FR-DB-008 | Ledger rows exist but CBS has no matching transfer. | Point the CBS mock at a failure after returning a fake `ftId`. Reconcile `transaction.ft_id` against the CBS log. | **P0** |
| FR-DB-009 | CBS transfer exists but no ledger rows. | S-06 — force a DB error after the CBS call. **The most financially dangerous state in the system.** | **P0** |
| FR-DB-010 | Orphan detail rows after a failed create. | Force an error late in create (e.g. break the notification path). The transaction should roll everything back — verify. | **P1** |
| FR-DB-011 | Orphan attachment files on disk after a rollback. | Files are written by middleware *before* the transaction. A rollback leaves the file. Check disk vs table. | **P2** |
| FR-DB-012 | Requisition sequence consumed by a rolled-back create. | Sequences are non-transactional, so gaps are expected. Confirm gaps are acceptable to the business and that no duplicate is ever issued. | **P3** |
| FR-DB-013 | Negative available limit. | Reduce the credit limit below outstanding. Then check every screen that renders it, and whether a new request can still be created. | **P1** |
| FR-DB-014 | Negative eligible amount. | Should be impossible (`GREATEST(0, …)`). Try over-collection plus a reduced financing percentage together. | **P1** |
| FR-DB-015 | Denormalised names diverge (supplier/anchor renamed after the request). | Rename a company; check the detail rows and every report. Decide whether historical names should be preserved. | **P2** |
| FR-DB-016 | Audit table missing rows for an operation. | Compare `*_audit` row counts before/after create, update, status change and delete. | **P1** |
| FR-DB-017 | Timestamps inconsistent between related rows. | Summary `created_on`, detail `created_on`, ledger dates and CBS posting date should be coherent. The two ledger legs use different clocks — assert that. | **P2** |
| FR-DB-018 | Detail rows attached to a soft-deleted summary but not themselves deleted. | Delete a request and check both flags moved together. Then check the eligibility subtraction, which requires *both*. | **P1** |
| FR-DB-019 | Trigger-maintained summary tables drift from source rows. | HRF keeps a trigger-maintained customer summary. After each HRF test, compare it against a recomputation from the detail rows. | **P0** |
| FR-DB-020 | Rollback failure leaves a connection in a broken transaction state. | Force an error inside a catch block. Watch for a connection returned to the pool mid-transaction and the next request inheriting it. | **P0** |

---

## Part 14 — Failure, retry and idempotency

> **The core problem**
>
> There is no idempotency key anywhere in this flow — not on create, not on authorise, not on the CBS call. The only thing preventing a retry from disbursing twice is that the workflow milestone is no longer Pending. That is a single point of failure protecting real money, so every test here is really asking the same question: *does the milestone check hold under this failure mode?*

| ID | Failure | Expected | Risk |
|---|---|---|---|
| FR-RTY-001 | Network throttled to Slow 3G during create. | One requisition. UI stays disabled throughout — see S-12, which makes this fail in the real UI. | **P0** |
| FR-RTY-002 | Network disconnected mid-create (after request, before response). | Server commits; client shows an error. Reconnect, refresh, and verify **exactly one** requisition. Then resubmit and verify capacity was already consumed. | **P0** |
| FR-RTY-003 | Nginx/gateway timeout during a large create. | Same. The failure mode users actually hit — pair with FR-NEG-025 (large invoice arrays). | **P0** |
| FR-RTY-004 | CBS succeeds slowly; app times out and rolls back. | S-06. Money moved, no record. Verify against the CBS mock log, then check `pending_transactions`. | **P0** |
| FR-RTY-005 | User retries after FR-RTY-004. | Second transfer must be blocked. With no idempotency key, only the milestone state stands in the way — and the first attempt rolled back, so the milestone may still be Pending. **Expect a double disbursement.** | **P0** |
| FR-RTY-006 | Auto-retry cron picks up a `pending_transactions` row that already succeeded. | Exactly one transfer. Verify the cron reconciles against CBS before retrying. | **P0** |
| FR-RTY-007 | Auto-retry cron and a manual retry run together. | See FR-CON-020. | **P0** |
| FR-RTY-008 | API returns 500 mid-authorisation. | Full rollback of that item. Other items in the array unaffected. Error surfaced per item. | **P1** |
| FR-RTY-009 | API returns 400 for one item in a bulk call. | Item in `errors[]`; UI shows which one. Not a global failure toast. | **P2** |
| FR-RTY-010 | API returns 401 mid-flow (token expired). | Redirect to login; the in-flight write either completed atomically or not at all. Verify by row count after re-login. | **P1** |
| FR-RTY-011 | API returns 403 (permission revoked between page load and submit). | Clear message; nothing written. | **P2** |
| FR-RTY-012 | API returns 409 (`CONCURRENT_AUTHORIZATION`). | Message tells the user another authorizer is acting. Retrying after that authorizer finishes must be blocked by the milestone check, not succeed. | **P0** |
| FR-RTY-013 | Response received but the UI fails to update (throw in the response handler). | The write happened. The user will retry. Assert one requisition. | **P0** |
| FR-RTY-014 | Browser killed immediately after submit. | Server-side atomicity. Reopen and verify. | **P1** |
| FR-RTY-015 | Session expires *during* submit / authorise / settlement. | Three separate tests. Each must be atomic. The auth check happens before the work, so a mid-flight expiry should not abort a running transaction — confirm. | **P0** |
| FR-RTY-016 | RabbitMQ down, then recovers, during create. | No duplicate notification when the broker returns. The fund request itself is unaffected. | **P2** |
| FR-RTY-017 | Email service slow (10s) during create. | The email send is awaited *inside* the transaction — so it holds a database connection and extends the transaction window. Measure it, and check pool behaviour under 20 concurrent creates. | **P1** |
| FR-RTY-018 | Database killed mid-transaction during authorisation. | Postgres rolls back. Verify no `payment_authorization` or ledger row survives — and reconcile CBS. | **P0** |
| FR-RTY-019 | Same create request replayed 10× in parallel from a script. | The definitive idempotency test. Count requisitions and Σ draws against the invoice. | **P0** |
| FR-RTY-020 | Same authorise request replayed 10× in parallel. | One `payment_authorization`, one transfer, nine clean failures. | **P0** |

---

## Part 15 — UI & UX negative testing

| ID | Test | Expected | Risk |
|---|---|---|---|
| FR-UI-001 | Double-click Submit / Update / Authorise. | One action. The button disables on the first click and stays disabled until the response. | **P0** |
| FR-UI-002 | Submit on a slow connection, then trigger a background refetch (switch tabs, let a notification poll fire) and click Submit again. | Button must stay disabled. **Expected failure (S-12):** the global loading flag is cleared by whichever request finishes first, re-enabling Submit mid-flight. This is the most reproducible duplicate path in the UI. | **P0** |
| FR-UI-003 | Rapid-click the invoice checkbox 20 times. | Selection state stays consistent; no duplicate entry in the selected list. | **P2** |
| FR-UI-004 | Select an invoice, navigate to tab 2, back to tab 1, change the amount, forward again. | Amounts persist correctly; the header total recalculates. | **P2** |
| FR-UI-005 | Browser Back after a successful submit, then Submit again. | Either the form is cleared or the submission is rejected server-side. Never a silent second requisition. | **P0** |
| FR-UI-006 | Browser Forward into a stale create form. | Same. | **P1** |
| FR-UI-007 | Refresh mid-form. | Defined behaviour — either a warning or a clean reset. Not a half-populated form that submits partial data. | **P2** |
| FR-UI-008 | Two tabs creating requests for the same customer simultaneously. | Independent state. No shared Redux leakage between tabs (they are separate contexts, but selection is stored in Redux — verify). | **P1** |
| FR-UI-009 | Open the same request in two tabs; authorise in one, refresh the other. | Second tab shows the new status and hides the action buttons. | **P1** |
| FR-UI-010 | Copy the detail URL and open it as a different user / role / company. | Blocked by the company resolver + Casbin, with a permission message rather than an empty page or a crash. | **P0** |
| FR-UI-011 | Open the edit URL for a request that is not with you. | Blocked server-side. The page must not render an editable form it cannot save. | **P1** |
| FR-UI-012 | Enter an amount, then clear the field, then submit. | Empty is not zero. Either blocked or explicitly excluded with a message. | **P1** |
| FR-UI-013 | Paste a formatted amount (`1,00,000.00`) into the amount field. | Rejected or normalised — not parsed as `1`. | **P1** |
| FR-UI-014 | Use the browser's number-input spinner to go below 0. | Blocked. Then verify the server rejects it too. | **P2** |
| FR-UI-015 | Validation error shown, then fix the field. | Error clears. Errors keyed by row index — reorder or remove rows and confirm errors do not attach to the wrong line. | **P1** |
| FR-UI-016 | Remove a selected invoice from the middle of the list. | Remaining amounts and errors stay with their own rows. Index-keyed error state is a known hazard in this component. | **P1** |
| FR-UI-017 | Auto-distribution with a target larger than total eligible capacity. | Remainder banner shown; no line exceeds its own eligible amount; Σ = total capacity, not the target. | **P0** |
| FR-UI-018 | Auto-distribution, then manually edit one line, then switch back to auto. | Deterministic. No stale manual value surviving into the auto payload. | **P1** |
| FR-UI-019 | Invoice count and header total on screen vs the saved request. | Identical. Compare the view page against a direct database read — this is where a client-supplied total shows up. | **P0** |
| FR-UI-020 | Paginate the invoice list, select rows on pages 1 and 3, submit. | All selections retained. Selections must not be dropped by pagination or filtering. | **P0** |
| FR-UI-021 | Select rows, then apply a filter that hides them, then submit. | Defined behaviour — either the hidden selections persist (and the total shows them) or they are cleared with a message. Silent inclusion of invisible invoices is a serious usability defect in a financial screen. | **P0** |
| FR-UI-022 | Sort by amount / date / anchor; check ordering with mixed data and nulls. | Stable, correct. Numeric sort on numeric columns, not lexicographic. | **P2** |
| FR-UI-023 | Search with a partial invoice number, special characters, and a very long string. | No crash, sensible results, no SQL error surfaced. | **P2** |
| FR-UI-024 | Stale cache: authorise a request, then navigate back to the list without a hard refresh. | RTK Query cache invalidated; the list shows the new status. | **P1** |
| FR-UI-025 | Success toast shown while `errors[]` is non-empty. | Must not happen. The bulk authorise response returns 200 with per-item failures — verify the UI reads the array. | **P0** |
| FR-UI-026 | Error toast shown for a request that actually succeeded. | The mirror case. Provoke by killing the response after the commit. | **P0** |
| FR-UI-027 | The money-transfer animation modal appears for a non-final approval. | The client predicts whether this is the final approval. Test a dual-role user accepting at an intermediate step — the modal should not claim money moved. | **P1** |
| FR-UI-028 | Notification badge count after acting on a request. | Decrements correctly; does not go negative; does not double-count on a re-render. | **P2** |
| FR-UI-029 | Zoom to 200%, and a 320px-wide viewport. | Amount columns remain readable; the submit button remains reachable. | **P3** |
| FR-UI-030 | Keyboard-only: tab through the invoice table, select, enter amounts, submit. | All controls reachable with a visible focus state. | **P3** |

---

## Part 16 — Notifications, audit and reports

| ID | Test | Expected | Risk |
|---|---|---|---|
| FR-NOT-001 | Submit → notification to the next milestone role only. | Correct role, correct link, actor excluded from their own notification. | **P2** |
| FR-NOT-002 | Submit when no next milestone role can be resolved. | The request still commits and the failure is logged. **But nobody is notified** — the request sits invisible in someone's queue. Confirm there is an operational way to find these. | **P1** |
| FR-NOT-003 | Approve at an intermediate step → forwarded notification. | To the next role, not to the maker. | **P2** |
| FR-NOT-004 | Final approval → "fully approved" notification to the maker's role. | Correct type (`APPROVED`), and the previous pending notification is marked read. | **P2** |
| FR-NOT-005 | Reject → rework notification to the first milestone role. | Type `REWORKED`. Email sent to the maker. | **P2** |
| FR-NOT-006 | Notification sent when the transaction actually failed. | Must not happen. Force a CBS failure and confirm no approval notification or email goes out. | **P0** |
| FR-NOT-007 | Duplicate notification for one action. | Once per action. Check after a retry, a double-click and a bulk authorise containing the same id twice. | **P2** |
| FR-NOT-008 | Notification delivered to a user of another company. | Must not happen. Notifications target roles — verify company scoping. | **P0** |
| FR-NOT-009 | Badge count does not decrease after acting. | The mark-as-read call is keyed by link; verify it matches the link used when the notification was created. | **P2** |
| FR-NOT-010 | Email content: amounts, customer name, requisition id, Bangla characters. | Correct and correctly encoded. No internal ids or stack traces. | **P2** |
| FR-NOT-011 | Bulk authorise of 20 requests. | 20 notifications, not 400. Check the emitter is not inside a nested loop. | **P2** |
| FR-AUD-001 | Change log after a remake. | Old and new values for header totals, each line, and attachments. Appended, not replaced. | **P1** |
| FR-AUD-002 | `created_by` on the summary after an approval. | Should still be the maker. **Expected failure (S-08):** overwritten by the approver. | **P1** |
| FR-AUD-003 | `updated_by` on detail rows after a remake. | Should be the acting user; currently hard-coded `"System"`. | **P2** |
| FR-AUD-004 | Remarks history across maker → authorizer → reject → remake. | Every entry preserved with author, role and timestamp, in order. | **P1** |
| FR-AUD-005 | Audit tables after each operation. | A row per change. Compare counts before and after create, update, status change and delete. | **P1** |
| FR-AUD-006 | Who authorised, visible on the detail page. | Each milestone's actor and timestamp. Verify against `workflow_milestone.last_modified_user` — which is only written when a user id is passed, and the fund request path does not pass one (S-03). **Expect the field to be empty.** | **P0** |
| FR-AUD-007 | A rejected or failed action creating a misleading financial history entry. | No ledger, transaction or authorisation row from a rejected request. Version history should show the attempt without implying money moved. | **P0** |
| FR-RPT-001 | Fund disbursement report vs the sum of disbursed requests. | Equal for the same date range. Check whether it includes deleted and rejected requests. | **P0** |
| FR-RPT-002 | Customer report `loanOutstanding` vs the ledger. | Equal. Both derive from the ledger — a mismatch means a filter difference. | **P0** |
| FR-RPT-003 | Settlement screen's per-invoice disbursement amount vs the fund request screen's. | Must agree. **Expected failure (S-09):** the settlement figure includes soft-deleted and rejected detail rows; the fund request figure excludes them. Reject a request and compare the two screens. | **P0** |
| FR-RPT-004 | Sales ledger balance report vs eligible amounts on the fund request screen. | Consistent. Both feed off the same underlying figures via different functions. | **P1** |
| FR-RPT-005 | Anchor-wise net fund breakdown vs the customer total. | Σ anchors = total, allowing for the credit-limit cap applied at customer level. | **P1** |
| FR-RPT-006 | Excel / PDF export vs the on-screen figures. | Identical, including decimals, Bangla text and negative values. | **P2** |
| FR-RPT-007 | Reports at a month-end and year-end boundary. | A request created at 23:59:59.999 on the last day appears in that period, not the next. | **P1** |
| FR-RPT-008 | Reports after an invoice is financed twice (FR-DUP-001). | Establish which reports show the duplicate and which silently aggregate it away — this tells you how long such a defect could hide in production. | **P0** |

### Role, permission and session testing

| ID | Test | Expected | Risk |
|---|---|---|---|
| FR-ROLE-001 | Maker creates; the Authorise button is not offered to them. | Correct, and the API also refuses. | **P1** |
| FR-ROLE-002 | Maker calls `update-status` directly. | Casbin denies the AUTHORIZE action. | **P0** |
| FR-ROLE-003 | Authorizer calls `PUT /fund-request` (edit). | Casbin denies UPDATE — unless the dual-role swap applies. Test with the `additional-role` flag on and off. | **P0** |
| FR-ROLE-004 | **A maker approves their own request.** | Must be blocked. The guard exists but is never activated on this path (S-03). Test with a single user holding both roles. | **P0** |
| FR-ROLE-005 | Dual-role user (CAD Maker + CAD Authorizer) walks a request through both milestones alone. | Must be blocked. The role-swap plus earliest-pending-milestone selection makes this the practical four-eyes bypass. | **P0** |
| FR-ROLE-006 | Same user logged in from two browsers with different roles active. | Actions attributed to the correct role each time; no cross-session role leakage. | **P1** |
| FR-ROLE-007 | User's role changed while a request is pending with them. | The milestone still points at the old role. Confirm the request does not become unactionable, and that the new role cannot act on it improperly. | **P1** |
| FR-ROLE-008 | User deactivated; existing session used to authorise. | Rejected. Check whether session validity is re-verified per request or only at login. | **P0** |
| FR-ROLE-009 | Permission removed from the role while a user is on the page. | Casbin policy is loaded once at startup — determine whether a policy change requires a restart. If so, that is an operational finding worth raising. | **P0** |
| FR-ROLE-010 | Customer user of company A opens company B's fund request. | Blocked by the company resolver. | **P0** |
| FR-ROLE-011 | Concurrent sessions for one user; log out of one. | Defined behaviour. If sessions are independent, confirm that is intended for an authorizer account. | **P2** |
| FR-ROLE-012 | Idle timeout during form fill; submit after the timeout. | 401 with a clear message; the form contents are recoverable or the user is warned before losing them. | **P2** |

---

## Part 17 — Sixty edge cases

Compact by design — each is a boundary you can set up in under five minutes.

| ID | Edge case | Watch for |
|---|---|---|
| EDGE-01 | Request amount exactly 0.00. | Line silently skipped, no error. |
| EDGE-02 | Request amount 0.01. | Smallest storable value; does a detail row appear? |
| EDGE-03 | Request amount 0.001. | Rounds to 0.00 in the column. |
| EDGE-04 | Request amount 0.005 (banker's rounding boundary). | JS vs Postgres rounding disagree. |
| EDGE-05 | Eligible amount 0.01; request 0.01. | Invoice flips to fully disbursed. |
| EDGE-06 | Eligible 0.01; request 0.02. | Rejected at the smallest possible margin. |
| EDGE-07 | Exactly ৳10,00,00,000. | Accepted (ceiling is exclusive). |
| EDGE-08 | ৳10,00,00,000.01. | Rejected — check which of the two ceilings fires. |
| EDGE-09 | Per-field max ৳1,000,000,000 on one line. | Field limit vs business ceiling interaction. |
| EDGE-10 | Net fund availability exactly 0. | Any request rejected; message is comprehensible. |
| EDGE-11 | Net fund availability negative. | Rendering and rejection both handle the sign. |
| EDGE-12 | Credit limit 0. | Nothing financeable; no divide-by-zero. |
| EDGE-13 | Financing percentage 0. | Eligible 0; invoice absent from the list. |
| EDGE-14 | Financing percentage 100. | Full invoice financeable. |
| EDGE-15 | Financing percentage 33.33 on ৳1,000,000. | Repeating decimal; check the stored value. |
| EDGE-16 | Invoice amount 0.01 with 79% financing. | Sub-paisa eligibility. |
| EDGE-17 | Exactly one invoice in the request. | Baseline. |
| EDGE-18 | Two invoices, one of them at amount 0. | Header total counts it, the insert skips it. |
| EDGE-19 | 100 invoices in one request. | Duration, transaction size, notification volume. |
| EDGE-20 | 1,000 invoices. | Timeout risk → retry → duplicate risk. |
| EDGE-21 | 5,000 invoices. | No maximum is enforced. Find the practical breaking point. |
| EDGE-22 | All lines for the same invoice (100 copies). | The extreme form of FR-DUP-001. |
| EDGE-23 | Two lines, identical amount, identical invoice. | Minimal duplicate reproduction. |
| EDGE-24 | Same customer, two requests, identical content, same second. | Requisition uniqueness. |
| EDGE-25 | Same invoice number, two suppliers. | Reports must not merge them. |
| EDGE-26 | Same supplier is also an anchor for another supplier. | Company plays two roles; limit maths must not conflate them. |
| EDGE-27 | Supplier and anchor are the same company. | Should be impossible; verify it is blocked at limit setup. |
| EDGE-28 | Customer with exactly one anchor, and one with 50. | Anchor-wise breakdown correctness at both ends. |
| EDGE-29 | Maturity date = system date exactly (millisecond equality). | Strict `>` excludes it. |
| EDGE-30 | Maturity = system date + 1 ms. | Included. The tightest boundary in the module. |
| EDGE-31 | Maturity 29 Feb 2028. | Leap year handling. |
| EDGE-32 | Maturity 31 Dec 23:59:59.999. | Year boundary in reports. |
| EDGE-33 | Maturity 1 Jan 00:00:00.000. | The other side of the same boundary. |
| EDGE-34 | Invoice created 31 Jan, 30-day credit period. | Month-length arithmetic. |
| EDGE-35 | Submit at 23:59:59 on the EOD rollover. | EOD date vs wall clock on the two ledger legs. |
| EDGE-36 | Browser timezone UTC+13, submit at 00:30 local. | Stored date must not shift a day. |
| EDGE-37 | Remarks exactly 256 characters. | Accepted, stored whole. |
| EDGE-38 | Remarks 257 characters. | Rejected, not truncated. |
| EDGE-39 | Invoice number exactly 128 characters. | Accepted end to end, including in reports. |
| EDGE-40 | Invoice number of a single character. | Accepted; search still finds it. |
| EDGE-41 | Company name with a leading digit or an ampersand. | Passes name validators used in lookups. |
| EDGE-42 | Remarks entirely in Bangla. | Correct in UI, email, export and PDF. |
| EDGE-43 | Remarks that are only emoji. | 4-byte characters survive the round trip. |
| EDGE-44 | Zero attachments; then the maximum permitted. | Both accepted. |
| EDGE-45 | Attachment exactly at the size limit, and one byte over. | Clean accept / clean reject. |
| EDGE-46 | Two attachments with identical filenames. | Stored separately; both downloadable. |
| EDGE-47 | First-ever request for a brand-new customer. | No prior history; all aggregates start at 0, not NULL. |
| EDGE-48 | First request after the customer's limit was just approved. | Freshly active limit is picked up immediately. |
| EDGE-49 | Request that consumes the customer's entire limit exactly. | Availability lands on exactly 0, not −0.00. |
| EDGE-50 | Request when outstanding already equals the limit. | Rejected cleanly. |
| EDGE-51 | Collection that exactly clears the outstanding. | Outstanding lands on 0; eligibility fully restored. |
| EDGE-52 | Collection exceeding the outstanding. | Clamps; no negative outstanding, no inflated eligibility. |
| EDGE-53 | Invoice with a collection but no disbursement. | Eligibility maths with `prevRequested = 0`. |
| EDGE-54 | Invoice whose AIT alone exceeds its amount. | `fin_base` clamps to 0. |
| EDGE-55 | Customer belonging to a group of exactly one member. | Group maths degenerates correctly. |
| EDGE-56 | Customer in a group where another member has zero utilisation. | No NULL propagation in the sum. |
| EDGE-57 | Inner limit enabled with WF and HRF both off. | FF-only utilisation. |
| EDGE-58 | Two requests authorised in the same millisecond. | Both ledger sets complete and distinct. |
| EDGE-59 | Authorise the oldest pending request after 30 days. | Stale request: limits, invoices and maturity have all moved on. |
| EDGE-60 | Every test above, repeated on RF, HRF and WOF. | The code was copied; assume the defects were too. |

---

## Part 18 — Master test matrix

The execution matrix for the highest-value ninety. Every other ID defined in Parts 3–17 maps onto the same columns — the scenario sections carry their preconditions and expected results, so they can be imported into your test management tool with the same headers without being restated here.

| Test ID | Category | Scenario | Preconditions | Test steps | Test data | Expected result | Expected message | DB validation | Pri | Sev |
|---|---|---|---|---|---|---|---|---|---|---|
| FR-POS-001 | Positive | Single invoice, partial draw | Approved invoice, eligible ৳100,000; availability > ৳100,000 | Select invoice → enter ৳60,000 → submit | INV-1, ৳60,000 | Created, status Pending | Success toast with requisition id | 1 summary + 1 detail; invoice `'P'`; eligible now ৳40,000 | P1 | Medium |
| FR-POS-002 | Positive | Draw exactly the eligible amount | Eligible ৳100,000 | Enter ৳100,000 → submit | INV-1, ৳100,000 | Created | Success | Invoice `'F'`; absent from list | P1 | Medium |
| FR-POS-006 | Positive | Full approval chain | Pending request; four roles configured | Approve at each milestone in turn | Requisition R-x | Money moves once, at the CAD Authorizer step | Approval notification to maker | 1 `payment_authorization`, 1 `transaction`, 2 balanced `ledger` rows | P0 | Critical |
| FR-POS-012 | Positive | Collection restores eligibility | Fully drawn invoice | Record and approve a collection → reload invoice list | Settlement ৳50k, discount ৳5k, AIT ৳2k | Eligibility restored by ৳55k of loan credit | — | Eligible recomputed; AIT excluded from loan credit | P0 | Critical |
| FR-NEG-003 | Negative | Zero request amount | Valid invoice | API: set line amount to 0 → submit | 0 | Explicit rejection, or acceptance with the line clearly excluded | Amount must be greater than zero | No detail row for that line; header total must not include it | P1 | High |
| FR-NEG-006 | Negative | Non-numeric amount reaches the comparison | Valid invoice | API: amount `"abc"` / `"NaN"` / `"Infinity"` | "abc" | Rejected at validation | `VALIDATION_ERROR` | Nothing written. NaN would pass every limit check silently | P0 | Critical |
| FR-NEG-025 | Negative | Unbounded invoice array | Customer with many invoices | API: submit 5,000 lines | 5,000 × ৳100 | Bounded, or rejected with a limit message | Too many invoices | Transaction duration and connection hold time measured | P1 | High |
| FR-DUP-001 | Duplicate | Same invoice twice in one request | Eligible ৳100,000 | Duplicate the invoice object in the payload → submit | INV-1 ×2 @ ৳60,000 | Rejected before any write | Invoice appears more than once | **0 rows**; assert `count(*) = 1` per invoice per request | P0 | Critical |
| FR-DUP-002 | Duplicate | Same invoice, two requests | Eligible ৳100,000; FR-A drew ৳60,000 | Create FR-B for ৳60,000 | INV-1 ৳60,000 | Rejected; ৳40,000 accepted | Cannot exceed eligible amount of 40000 | Σ requested ≤ ৳100,000 always | P0 | Critical |
| FR-DUP-011 | Duplicate | Delete a disbursed request, then refinance | FR-A disbursed, ledger rows present | Call the delete endpoint → reload invoice list → create and authorise FR-B | `{id, isDeleted:true}` | Delete refused | A disbursed request cannot be deleted | Ledger unchanged; invoice not restored; no second disbursement | P0 | Critical |
| FR-DUP-017 | Duplicate | Two invoice records, identical data | Invoice creation access | Create the same invoice twice → finance both | Identical number, supplier, anchor, amount | Second invoice rejected at creation | `INVOICE_NUMBER_ALREADY_EXISTS` | One invoice row; one financeable capacity | P0 | Critical |
| FR-DUP-020 | Duplicate | Duplicate line flagged `isRefund` | Eligible ৳100,000 | Second copy with `isRefund:true` at ৳500,000 | INV-1 ×2 | Rejected — refundability verified server-side | Invoice is not refundable | No detail row bypassing eligibility | P0 | Critical |
| FR-DUP-021 | Duplicate | Same id twice in a bulk authorise | Request at CAD Authorizer | Send `[{id:X},{id:X}]` | Same id ×2 | One authorisation | Second item: already authorised | 1 `payment_authorization`, 1 CBS transfer (check the CBS log directly) | P0 | Critical |
| FR-DUP-026 | Duplicate | Anchor id mismatched on the line | INV-1 belongs to anchor A | Submit with `buyerId` = anchor B → then re-check eligibility | Wrong anchor UUID | Rejected: anchor must match the invoice | Invoice/anchor mismatch | Capacity subtraction still finds the row; eligible reduced | P0 | Critical |
| FR-DUP-028 | Duplicate | QE invoice under two anchors in settlement | BANK-anchored QE row; supplier with 2 anchors | Open settlement under each anchor → submit both | Same QE invoice | Only the first settles | Already settled | One `collection_details` row for that invoice | P0 | Critical |
| FR-DUP-029 | Duplicate | Partially settled invoice in two concurrent collections | `collection_status = 'P'` | Submit both collections together | Same invoice | Σ settlement ≤ outstanding | Amount exceeds outstanding | No over-settlement | P0 | Critical |
| FR-CON-001 | Race | Two users, same invoice, full eligible amount | Eligible ৳100,000 | Fire both requests simultaneously, 20 iterations | ৳100,000 each | Combined draw ≤ ৳100,000 | One rejected on eligibility | Σ requested per invoice ≤ capacity, every iteration | P0 | Critical |
| FR-CON-002 | Race | Two users, amounts that fit alone but not together | Eligible ৳100,000 | Simultaneous ৳60,000 each | ৳60,000 ×2 | One rejected | Eligible amount exceeded | Σ = ৳100,000 max | P0 | Critical |
| FR-CON-003 | Race | Two users, customer limit | Availability ৳10,00,000 | Simultaneous ৳7,00,000 each | ৳7,00,000 ×2 | One rejected | `EXCEEDED_NET_FUND_AVAILABILITY` | Σ ≤ availability | P0 | Critical |
| FR-CON-004 | Race | Two authorisations, same customer, different requests | Two pending requests, together over the limit | Authorise both simultaneously | Two requisitions | Second rejected on limit | Limit exceeded | Ledger utilisation never exceeds the credit limit | P0 | Critical |
| FR-CON-005 | Concurrency | Two authorizers, same request | Request at one milestone; two users in that role | Both approve simultaneously | Same id | One wins | `CONCURRENT_AUTHORIZATION` | 1 authorisation; loser wrote nothing | P0 | Critical |
| FR-CON-012 | Race | Two requests sharing an invoice, authorised together | Both pending, together over the invoice's capacity | Authorise both simultaneously | Shared INV-1 | Combined draw ≤ capacity | Eligibility exceeded | Σ requested per invoice ≤ capacity | P0 | Critical |
| FR-CON-020 | Race | Auto-retry cron vs manual retry | A failed transfer in `pending_transactions` | Trigger the cron while manually retrying | Same transaction | Exactly one transfer | — | 1 `transaction`; CBS log shows one call | P0 | Critical |
| FR-CON-024 | Race | Group limit across two member companies | Group limit ৳10,00,000, zero utilisation | Both members submit ৳7,00,000 simultaneously | Two companies | One rejected | `EXCEEDED_GROUP_LIMIT` | Group utilisation ≤ group limit | P0 | Critical |
| FR-CON-025 | Race | Inner limit across FF and WF | Inner limit on, WF included | Authorise an FF and a WF request together | Combined over the limit | One rejected | `EXCEEDED_INNER_LIMIT` | Combined ledger utilisation ≤ credit limit | P0 | Critical |
| FR-CON-031 | Race | Dual-role user, two pending milestones | User holds CAD Maker + CAD Authorizer; flag on | Act twice in succession | Same request | Blocked at the second step | Same user cannot approve as maker and checker | Two distinct `last_modified_user` values across milestones | P0 | Critical |
| FR-STATE-001 | State | Authorise an already-Done request | Request disbursed | Re-send `statusId: 2` | Same id | Rejected | `MILESTONE_NOT_FOUND` / already authorised | Still 1 authorisation, 1 transaction | P0 | Critical |
| FR-STATE-002 | State | Reject a Done request | Request disbursed | Send `statusId: 3` | Same id | Rejected | Cannot reject a disbursed request | `payment_status` stays 2; capacity not released | P0 | Critical |
| FR-STATE-004 | State | Authorise a deleted request | Request soft-deleted | Send `statusId: 2` | Same id | Rejected | Request has been deleted | No authorisation row created | P0 | Critical |
| FR-STATE-006 | State | Edit a disbursed request | Request Done | Send an update with a changed amount | New total | Rejected | Cannot edit a disbursed request | `total_requested_amount` still matches the ledger | P0 | Critical |
| FR-STATE-007 | State | Skip an approval step | Request at milestone 1 | Authorise as the milestone-3 role | Later role | Rejected | `MILESTONE_NOT_FOUND` | Milestone sequence intact | P0 | Critical |
| FR-STATE-009 | State | Delete a disbursed request | Request Done | Call the delete endpoint | `isDeleted:true` | Rejected | Cannot delete a disbursed request | Detail rows not soft-deleted; invoices not reset to `'P'` | P0 | Critical |
| FR-STATE-012 | State | Un-delete a deleted request | Request deleted | Send `isDeleted:false` | Same id | Status restored consistently, or the operation refused | — | `is_deleted` and `payment_status` must agree | P1 | High |
| FR-STATE-014 | State | Update with another request's `wfId` | Two requests exist | Swap `wfId` in the payload | Foreign wfId | Rejected | Invalid workflow reference | Neither workflow advanced | P0 | Critical |
| FR-LIM-002 | Boundary | Availability + 0.01 | Availability ৳500,000.00 | Submit ৳500,000.01 | +0.01 | Rejected | `EXCEEDED_NET_FUND_AVAILABILITY` | Nothing written | P0 | Critical |
| FR-LIM-005 | Boundary | Ceiling + 0.01 | Availability above the ceiling | Submit ৳10,00,00,000.01 | +0.01 | Rejected | `EXCEEDED_MAXIMUM_AMOUNT_LIMIT` | Nothing written | P1 | High |
| FR-LIM-006 | Limit | Stack ten pending requests | Availability ৳1,000,000 | Create ten requests of ৳900,000 each | 10 × ৳900,000 | Later requests rejected once cumulative exposure exceeds the limit | `EXCEEDED_NET_FUND_AVAILABILITY` | Σ pending + outstanding ≤ limit | P0 | Critical |
| FR-LIM-007 | Limit | Authorise all ten | Result of FR-LIM-006 | Bulk authorise all | Ten ids | Authorisation stops at the limit | Limit exceeded | Ledger utilisation ≤ credit limit | P0 | Critical |
| FR-LIM-009 | Limit | Limit cut between create and authorise | Pending request at the old limit | Reduce the limit → authorise | New lower limit | Authorisation rejected | Limit exceeded | No ledger rows written | P0 | Critical |
| FR-LIM-013 | Limit | Limit locked/blocked before authorisation | Pending request | Set the forceful-lock flag → authorise | Lock on | Rejected | Customer limit is locked | No disbursement | P0 | Critical |
| FR-LIM-016 | Limit | Financing percentage above 100 | Limit maintenance access | Set 110% → check eligibility | 110 | Rejected at limit setup | Percentage must be ≤ 100 | Eligible never exceeds invoice amount | P0 | Critical |
| FR-LIM-020 | Amount | Rounding boundary | Invoice ৳1,000,000.005, fp 79.5% | Compute eligible → request that exact amount | .005 values | JS check and stored value agree | — | No row where `requested_amount > eligible` | P0 | Critical |
| FR-LIM-023 | Amount | Ledger legs balance | Disbursed request | Read both ledger rows | — | DR = CR = `total_requested_amount` | — | Σ DR − Σ CR = 0 per transaction | P0 | Critical |
| FR-LIM-025 | Amount | AIT treatment in collections | Drawn invoice | Collect with settlement, discount and AIT → check eligibility | ৳50k/৳5k/৳2k | Loan credit ৳55k; base reduced ৳57k | — | Eligible matches the documented formula exactly | P0 | Critical |
| FR-LIM-026 | Amount | Over-collection clamp | Drawn ৳50k | Collect ৳80k → check eligibility | ৳80k | Eligible never exceeds `fin_base × fp%` | — | No inflated eligibility | P0 | Critical |
| FR-ELG-004 | Eligibility | Maturity = today | Invoice maturing today | Open the invoice list | — | Not listed | — | Excluded by the strict `>` filter | P1 | High |
| FR-ELG-017 | Eligibility | Soft-deleted invoice | An invoice marked deleted | Open the list; then submit its id | Deleted invoice | Not listed and not submittable | No longer eligible | The eligibility query has no invoice `is_deleted` filter — verify | P0 | Critical |
| FR-ELG-025 | Eligibility | Refund line bypasses recomputation | Any invoice | Submit a line with `isRefund:true` | Arbitrary amount | Refundability verified server-side | Invoice is not refundable | No detail row with an amount above real capacity | P0 | Critical |
| FR-RMK-003 | Remake | Increase above eligible on remake | Rejected request drawing ৳60,000 | Edit to ৳150,000 → save | ৳150,000 | Rejected | Cannot exceed eligible amount | Exclusion of the request's own prior amount is exact | P0 | Critical |
| FR-RMK-006 | Remake | Remove an invoice on remake | Request with 3 invoices | Remove one → save → read the detail rows | 2 remaining | Removed line no longer part of the request | — | **Detail row deleted or soft-deleted**; invoice status restored; capacity released | P0 | Critical |
| FR-RMK-008 | Remake | Remake after a limit cut | Limit reduced below the request | Edit and save | Unchanged total | Rejected | `EXCEEDED_NET_FUND_AVAILABILITY` | Group and inner limits are re-checked on update too | P0 | Critical |
| FR-RMK-011 | Remake | Five consecutive remakes | Rejected request | Remake five times, measuring eligibility each cycle | Same amounts | No capacity drift | — | Eligible returns to the same value each cycle; 5 change-log entries | P0 | Critical |
| FR-RMK-015 | Remake | Foreign `detailsId` | Two requests exist | Point request B's payload at request A's detail row | Foreign uuid | Rejected | Invalid detail reference | Request A's row unchanged | P0 | Critical |
| FR-API-001 | Security | Header total raised above Σ lines | Valid single-line request | Tamper `grandTotalRequestedAmount` → submit → authorise | Lines ৳1,000; header ৳9,999,000 | Rejected; totals recomputed server-side | `VALIDATION_ERROR` | `total_requested_amount` = Σ lines; CBS transfer = Σ lines | P0 | Critical |
| FR-API-004 | Security | `isRefund` injected on a normal line | Valid invoice | Add the flag → submit | Large amount | Rejected | Invoice is not refundable | No line bypassing eligibility | P0 | Critical |
| FR-API-006 | Security | Anchor id tampered | INV-1 under anchor A | Submit with anchor B → recheck eligibility | Wrong anchor | Rejected | Invoice/anchor mismatch | Capacity subtraction still sees the row | P0 | Critical |
| FR-API-007 | Security | Cross-company supplier id | Two companies | Submit with another company's CBS id | Foreign id | 403 | Permission denied | No row for the foreign company | P0 | Critical |
| FR-API-011 | Security | Foreign `detailsId` on update | Two requests | Swap the id → save | Foreign uuid | Rejected | Invalid detail reference | The other request's amount unchanged | P0 | Critical |
| FR-API-018 | Security | Unexpected fields injected | Valid payload | Add `authorizerId`, `paymentStatusId`, `isDeleted` | Extra fields | Ignored or rejected | — | No injected value reaches a column | P0 | Critical |
| FR-API-021 | Retry | Replay a captured authorise | Captured request | Replay it twice | Same envelope | Second replay rejected | `MILESTONE_NOT_FOUND` | 1 authorisation, 1 transfer | P0 | Critical |
| FR-API-024 | Security | Refund endpoint without permission | Low-privileged authenticated user | `POST /fund-request/refund` | Minimal body | 403 | Permission denied | No summary created | P0 | Critical |
| FR-API-025 | Security | Enumerate another company's invoices | User of company A | `GET /fund-request/invoices/<B's cbs id>` | Foreign id | 403 or empty | Permission denied | No data disclosed | P0 | Critical |
| FR-API-027 | Security | Download another company's attachment | Attachment id from company B | `GET /fund-request/download/:id` as company A | Foreign uuid | 403 | Permission denied | File not served | P0 | Critical |
| FR-API-030 | Security | Tampered / unsigned JWT | A valid token | Edit the role claim; try `alg:none` | Modified token | 401 | Unauthorized | No action performed | P0 | Critical |
| FR-ROLE-004 | Permission | Maker approves their own request | A user holding both roles | Create, then approve as the same user | Same account | Blocked | Same user cannot approve as maker and checker | `last_modified_user` differs across milestones | P0 | Critical |
| FR-ROLE-005 | Permission | Dual role walks the whole chain | `additional-role` flag on | Create as CAD Authorizer (swapped to Maker) → approve as Authorizer | Same account | Blocked at the second step | Four-eyes violation | No disbursement authorised by its own creator | P0 | Critical |
| FR-ROLE-008 | Session | Deactivated user's session | Active session, then deactivate the account | Authorise using the old session | Existing token | 401 | Account inactive | No disbursement | P0 | Critical |
| FR-ROLE-009 | Permission | Permission revoked at runtime | Casbin policy edited in the database | Attempt the action without a restart | — | Denied immediately | Permission denied | Determine whether policy reload requires a restart | P0 | Critical |
| FR-RTY-002 | Idempotency | Disconnect after submit | Valid request ready | Submit → kill the network → reconnect → refresh → resubmit | Same content | Exactly one requisition | Already submitted | `count(*) = 1` for that content | P0 | Critical |
| FR-RTY-004 | Idempotency | CBS succeeds, app rolls back | CBS mock delayed beyond the timeout | Authorise → observe failure → check CBS | — | Reconcilable; no silent loss | Transfer failed | CBS shows a transfer with no matching ledger row — the state to detect | P0 | Critical |
| FR-RTY-005 | Idempotency | Retry after FR-RTY-004 | Result of the above | Retry the authorisation | Same id | No second transfer | Already processed | One CBS transfer total | P0 | Critical |
| FR-RTY-019 | Idempotency | Ten parallel identical creates | Script with the client crypto | Fire ten copies simultaneously | Same payload | Capacity never exceeded | Eligibility exceeded on the losers | Σ requested per invoice ≤ capacity | P0 | Critical |
| FR-RTY-020 | Idempotency | Ten parallel identical authorises | One pending request | Fire ten copies simultaneously | Same id | One succeeds | `CONCURRENT_AUTHORIZATION` ×9 | 1 authorisation, 1 transaction, 2 ledger rows | P0 | Critical |
| FR-DB-001 | Database | Duplicate invoice link | After every test session | Run invariant query 1 | — | Zero rows | — | No `(summary, invoice)` pair appears twice | P0 | Critical |
| FR-DB-002 | Database | Header ≠ Σ lines | After every test session | Run invariant query 2 | — | Zero rows | — | Totals reconcile for every live request | P0 | Critical |
| FR-DB-003 | Database | Two authorisations per request | After every test session | Run invariant query 4 | — | Zero rows | — | One authorisation per request, always | P0 | Critical |
| FR-DB-009 | Database | CBS transfer with no ledger | CBS mock forced to fail late | Authorise → reconcile CBS against the ledger | — | Detected and reconcilable | — | No unrecorded money movement | P0 | Critical |
| FR-DB-019 | Database | Trigger-maintained summary drift | HRF customer with activity | Recompute from detail rows and compare | — | Equal | — | Trigger output matches a manual recomputation | P0 | Critical |
| FR-DB-020 | Database | Broken connection returned to the pool | Forced error inside a catch block | Trigger, then issue further requests | — | No inherited transaction state | — | Subsequent requests unaffected | P0 | Critical |
| FR-UI-002 | UI | Submit re-enables mid-flight | Slow 3G throttle | Submit → let a background query finish → click Submit again | Same form | Button stays disabled | — | One requisition | P0 | Critical |
| FR-UI-019 | UI | Screen total vs stored total | Saved request | Compare the view page against the database | — | Identical | — | `total_requested_amount` = displayed = Σ lines | P0 | Critical |
| FR-UI-021 | UI | Filter hides selected invoices | Multi-page invoice list | Select rows → filter them out → submit | Hidden selections | Defined and visible behaviour | Selections cleared / retained, stated explicitly | Only intended invoices in the detail rows | P0 | Critical |
| FR-UI-025 | UI | Success shown despite failures | Bulk authorise where one item fails | Authorise 3, one of which will fail | Three ids | Per-item results shown | Item X failed: reason | UI state matches the database | P0 | Critical |
| FR-UNH-011 | Unhappy | Bulk authorise aborts silently | First item's summary read fails | Send a bulk call whose first id is invalid | Bad id first | Explicit failure | Item not found | Empty `errors[]` with nothing done is the defect signature | P0 | Critical |
| FR-AUD-002 | Audit | Maker overwritten by approver | Request created by user M | Approve as user A → read `created_by` | — | Still M | — | `created_by` unchanged by approval | P1 | High |
| FR-AUD-006 | Audit | Authorizer identity recorded | Fully approved request | Read `workflow_milestone.last_modified_user` | — | Populated per milestone | — | Not null — currently only written when a user id is passed | P0 | Critical |
| FR-AUD-007 | Audit | Financial history from a failed action | Forced CBS failure | Attempt authorisation → inspect history | — | No financial record | Transfer failed | No ledger, transaction or authorisation row | P0 | Critical |
| FR-RPT-003 | Report | Settlement vs fund request disbursed amount | A rejected request exists for the invoice | Compare both screens for the same invoice | — | Equal | — | Both aggregations apply the same filters | P0 | Critical |
| FR-RPT-008 | Report | Which reports reveal a duplicate | An invoice financed twice | Check every report showing that invoice | — | The duplicate is visible somewhere | — | Establishes production detectability | P0 | Critical |
| FR-NOT-006 | Notification | Approval notice despite a failed transfer | CBS forced to fail | Authorise → check notifications and email | — | No approval notice | Transfer failed | Notification count unchanged | P0 | Critical |
| FR-INT-001 | Integration | Fund request → collection → eligibility loop | Clean customer | Finance → collect → refinance → collect | Two cycles | Figures reconcile at every step | — | Outstanding, eligible and utilisation agree across all three reports | P0 | Critical |
| FR-INT-002 | Integration | PO-to-FF loan transfer | Customer with an outstanding PO loan | Authorise an FF request | — | Transfer completes or fails visibly | Failed to transfer loan from PO to FF | PO loan not left half-transferred | P0 | Critical |
| FR-INT-003 | Integration | Maturity auto-settlement cron | Deals reaching maturity | Run the cron alongside manual activity | — | No double settlement | — | One collection per invoice per maturity event | P0 | Critical |
| FR-REG-001 | Regression | Every P0 above, on RF | RF customer configured | Re-run the P0 set against `rf_` tables | — | Same outcomes | — | Same invariants hold | P0 | Critical |
| FR-REG-002 | Regression | Every P0 above, on HRF | HRF customer configured | Re-run against `hrf_` tables, plus the trigger-maintained summary | — | Same outcomes | — | Trigger output consistent | P0 | Critical |
| FR-REG-003 | Regression | Every P0 above, on WOF | WOF customer configured | Re-run against `po_` tables | — | Same outcomes | — | Same invariants hold | P0 | Critical |

---

## Part 19 — The twenty to run first

Ordered by probability of finding a real financial defect per hour spent. The first six are directly aimed at reproducing your UAT finding with a named mechanism.

| # | Test | Why first | Suspect |
|---|---|---|---|
| 1 | FR-DUP-001 | Same invoice twice in one payload. No dedup in code, no unique constraint in the database. The shortest path from your UAT symptom to a named cause. | S-02 |
| 2 | FR-DUP-011 / FR-STATE-009 | Delete a disbursed request, then refinance its invoices. Explains a duplicate where *both* disbursements were real. | S-04 |
| 3 | FR-API-001 | Client-supplied header total is what gets disbursed. Unlimited over-financing with a trivially small invoice set. | S-01 |
| 4 | FR-DUP-021 | Same id twice in a bulk authorise. Tests the only real guard on double disbursement. | S-11 |
| 5 | FR-DUP-028 | Quarter-end invoice surfacing under every anchor in settlement. If your UAT duplicate was a QE row, this is it. | — |
| 6 | FR-DUP-026 / FR-API-006 | Anchor id mismatch makes a draw invisible to the capacity subtraction. Silent, repeatable, and undetectable from the UI. | — |
| 7 | FR-ROLE-004 / FR-ROLE-005 | Four-eyes bypass. The guard exists but this path never activates it. | S-03 |
| 8 | FR-CON-002 | Two users, one invoice, amounts that fit alone but not together. No lock exists at creation. | — |
| 9 | FR-CON-004 | Two authorisations for one customer. Net fund availability is not re-checked at authorisation at all. | — |
| 10 | FR-RTY-005 | Retry after a CBS-succeeded-but-rolled-back failure. No idempotency key anywhere in the chain. | S-06 |
| 11 | FR-RMK-006 | Removing an invoice on remake does not remove it. Silent, and invisible without a database check. | S-05 |
| 12 | FR-STATE-006 | Editing a disbursed request. No status precondition found on the update path. | — |
| 13 | FR-LIM-006 / FR-LIM-007 | Stack ten pending requests, then authorise them all. Pending requests are invisible to the limit. | — |
| 14 | FR-API-004 / FR-ELG-025 | The refund flag skips eligibility recomputation entirely. One boolean, unlimited draw. | — |
| 15 | FR-UI-002 | Submit re-enables mid-flight because the loading flag is global. The duplicate path a real user hits with no tooling. | S-12 |
| 16 | FR-API-024 / FR-API-025 | Unprotected refund and invoice-list endpoints. Two minutes to test, potentially a cross-customer disclosure. | S-07 |
| 17 | FR-RPT-003 | Settlement and fund request disagree on how much was disbursed. Reconciliation defects hide production bugs for months. | S-09 |
| 18 | FR-LIM-025 / FR-LIM-026 | AIT treatment and the over-collection clamp. Get either wrong and every eligible amount in the system shifts. | — |
| 19 | FR-CON-020 | Auto-retry cron racing a manual retry. Unattended, so it fails in production at 2am rather than in UAT. | — |
| 20 | FR-AUD-006 | Who authorised this disbursement? If `last_modified_user` is empty, you cannot answer that question for any request in the system — an audit finding in its own right. | S-03 |

### Two habits that will make the rest of this cheaper

**Run the invariant queries from Part 13 after every session**, not only after the test you think should have broken something. Several of these defects only become visible in aggregate, and a nightly invariant check will catch regressions long after this campaign ends.

**Instrument the CBS mock and read its log directly.** Several of the worst scenarios — money moved with no database record, a retry that transfers twice — are invisible from both the UI and the database. The CBS request log is the only place they show up.

---

Rules marked `ASSUMED` were not found in the code and may be enforced elsewhere or not at all — confirm each with the BA before raising a defect. Everything else was read directly from the Factoring Finance fund request module, its validators, repositories, mediators and the shared workflow service.
