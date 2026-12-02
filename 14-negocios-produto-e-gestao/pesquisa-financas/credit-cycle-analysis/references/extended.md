# Conteúdo modularizado

and whether aging is possible at invoice or bill level; which aging buckets are already in use;
whether part-payments occur; the current process and how it is reconciled; and whether I need
cycle measurement, aging, the debtor-versus-creditor comparison, working-capital analysis, or all
of them.

Then recommend the smallest setup that fits, explain briefly why the layers are needed, and wait
for me to ask before you build anything.

Use three logical datasets, and do not force them into one table:
  party-period credit-cycle summary
  invoice/bill aging detail
  per-period debtor-versus-creditor working-capital comparison

Keep these six concepts separate, and never substitute one for another:
  contractual terms
  actual cycle
  benchmark
  aging
  debtor-creditor cycle gap
  working-capital funding

The party-period summary uses: Analysis Number, Period Start, Period End, Party Type, Party Name,
Opening Balance, Credit Movement, Settlement, Adjustments, Closing Balance, Average Balance,
Measurement Basis, Contractual Terms Days, Actual Collection/Payment Days, Weighted Days, Overdue
Amount, Current Amount, Aging 0-30 Amount, Aging 31-60 Amount, Aging 61-90 Amount, Aging 91-180 Amount, Aging Over 180 Amount,
Customer Credit Limit, Customer Credit Utilisation %, Benchmark Days, Gap vs Benchmark, Cycle
Trend, Reconciliation Status, Data Quality Status, Reviewed By, Status, Notes, Cycle Analysis ID.
Customer Credit Limit and Customer Credit Utilisation % are customer-only and are never applied
to a supplier.

The invoice/bill aging detail uses: Aging Detail ID, Party Type, Party Name, Invoice/Bill Number,
Invoice/Bill Date, Due Date, Original Amount, Settled Amount, Outstanding Amount, Settlement Date,
Days Overdue, Aging Bucket, Period End, Notes. A party can hold several aging buckets at the same
time, so a single Aging Bucket never sits on a party-period row.

The working-capital comparison uses: Comparison ID, Period Start, Period End, Debtor Collection
Days, Creditor Payment Days, Cycle Gap Days, Relevant Daily Credit Movement, Estimated
Working-Capital Funding, Calculation Basis, Data Quality Status, Cycle Trend, Reviewed By, Status,
Notes.

Use these calculations:
  Closing Balance = Opening Balance + Credit Movement - Settlement + Signed Adjustments
  Cycle Gap Days = Debtor Collection Days - Creditor Payment Days
  Gap vs Benchmark = Actual Collection/Payment Days - Benchmark Days
  Days Overdue = Period End - Due Date
  Customer Credit Utilisation % = Outstanding Customer Balance / Customer Credit Limit x 100
  Estimated Working-Capital Funding = Cycle Gap Days x Relevant Daily Credit Movement
  Weighted Days = SUM(Settled Amount_i x (Settlement Date_i - Invoice/Bill Date)) / SUM(Settled Amount_i)

Calculate actual collection and payment days from documented invoice/bill and settlement dates.
Support partial payments with the weighted settlement calculation and record that it was used. Do
not use contractual terms as actual cycle days. Interpret the cycle gap descriptively - a
positive gap is not automatically bad. Do not guess a due date from payment terms. Compute
working-capital funding only when a monetary basis exists, and always record Calculation Basis
alongside it.

A benchmark must be supplied by me, explicitly selected by me, or clearly labelled a proposed
default - never presented as a business target.

Before a record is complete, validate the balance reconciliation and the data quality, and record
Reconciliation Status and Data Quality Status. Never silently correct an inconsistent balance.
Never invent a missing value, benchmark, currency, date, payment behaviour, credit limit or
financial impact. Unknown is a correct answer and is never turned into zero.

When I explicitly ask for artifacts, build one canonical field dictionary first and derive every
requested artifact from it. If I ask for all four, produce CSV, SQL DDL, JSON Schema and the
Notion property mapping, with an explicit mapping of logical fields to each format’s names, types and required status across all
four. Use obviously fake example data only.

If I ask for a review, review the existing design instead of rebuilding it. If I ask for a fix,
preserve the valid information I supplied and correct only the structural, calculation,
data-quality and consistency problems.
```
