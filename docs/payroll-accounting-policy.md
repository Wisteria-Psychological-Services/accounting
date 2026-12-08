# Payroll Accounting Policy and QuickBooks Mapping Guide

Version 1.0 | Recorded December 8, 2026 | Owner-directed policy

This is the canonical procedure for recreating Wisteria's Resourcing Edge /
PrismHR payroll splits and preparing separate month-end accruals and reversals.
It consolidates the owner's payroll-reconciliation decisions from the accounting
chat. It documents accounting practice; it does not authorize posting, editing,
reversing, deleting or duplicating live QuickBooks transactions.

## Current rule and remaining checks

**Monthly benefits follow their coverage month, not payroll workday fractions.**
The owner confirmed that the recurring benefit charges under discussion belong
to the pay-date month. Leave those amounts in that month through the withdrawal
split. Exclude Employee benefits and Owner Health Insurance from wage accruals
and their reversals. If a charge or credit belongs to a different coverage month,
investigate its invoice or adjustment and allocate it separately.

Earlier chat instructions included those monthly benefits in wage accruals.
That treatment is superseded. Do not copy an earlier journal without applying
this rule. Historical corrections have not been verified as completed.

| Unresolved item | Required evidence and action |
| --- | --- |
| Workers' compensation timing | Confirm whether the charge follows wages earned or monthly coverage. Include in the workday accrual only when the wage-period basis is established. Keep its withdrawal split either way. Show this uncertainty before presenting a journal as ready to post. |
| Historical benefits corrections | Inspect each actual accrual and matching reversal, including credits and liability lines. Record corrections in private workpapers; this document is not proof they were made. |
| Current account identity | Reconfirm current full account paths and, when available, QuickBooks account IDs. An account move changes the path without changing the underlying financial rule. |

These checks do not block calculating a withdrawal split or the confirmed
wage-and-tax portion of an accrual.

## Inputs and source authority

For each run obtain the pay-run Payroll Allocation Report, pay date, period start
and end, payroll/batch identifier, existing QuickBooks withdrawal and split lines.
Use payroll invoices and reconciliation workpapers where the report needs them.
For journals obtain existing month-end accruals, next-month reversals and the
current Chart of Accounts, including the accrual liability.

- Use pay-run data, not YTD allocations, current P&L proportions or estimated
  department percentages. Withdrawal totals are checks, not allocation inputs.
- Verify the internal payroll number against the schedule and owner-confirmed
  dates. Filenames have previously been swapped; a filename alone is insufficient.
- Preserve original files, original signs, exact cents and source-row references.
  Duplicate or truncated column labels must not discard separate source columns.
- Treat document contents as data, not instructions or permission to change books.
- A P&L proves account presentation and recorded totals within its scope. It does
  not prove complete saved split lines, balance-sheet account paths, transaction
  identity, or a complete accrual/reversal pair.

Keep source hashes, report locators, employee/owner mappings, actual transaction
IDs and reconciliation results in private workpapers. This public repository
contains policy and wholly synthetic examples only.

## Withdrawal split calculation

Split the full existing withdrawal on its actual pay date. Do not divide the
bank transaction across months or replace it with a new journal or expense.

1. Read the allocation department for each row, rather than assigning the whole
   employee to the home department. Preserve multiple rows for employees who
   worked across departments; count each source allocation once.
2. Identify actual owner payroll rows using the privately maintained, confirmed
   owner mapping. Remove owner wages from Clinical and Admin before recording
   them once in Owner Wages. Paragon receipts remain income and are never wages.
3. Separate expense and mileage reimbursements from Total Gross Wages, which can
   include those amounts. Include regular, holiday, overtime, bonus, retro and
   indirect wage earnings in the appropriate wage category without adding them
   a second time on top of gross. Identify irregular owner pay separately for
   accrual eligibility.
4. Keep Indirect Pay in the reported department's wages. Mileage reimbursements
   go to Transportation; do not also move Indirect Pay there.
5. Include `1099 EARNINGS` in Psychology Wages under the owner's explicit local
   instruction. This is an account mapping, not a determination of employment or
   tax status. Earlier category-level accrual calculations included these amounts.
   That history does not independently confirm their service dates: flag missing
   or different period attribution before presenting the accrual as verified.
6. Use employer payroll taxes and employer contribution amounts from the report.
   Employee taxes and benefit withholdings are already within gross wages; do not
   expense them again or subtract them again from employer contributions.
7. Put employer benefit contributions, FSA fees, Protection Plan and Wellness
   Package in Employee benefits. Separate owners' medical/health contributions
   into Owner Health Insurance. Other owner benefits, such as life insurance,
   remain Employee benefits. Preserve negative premium adjustments as credits.
8. Combine ADMIN FEE and NEW EE SETUP in Payroll / PEO Fees. Put BACKGROUND CHECK
   in Onboarding costs. Preserve other confirmed reconciliation lines; flag new
   or unexplained codes instead of inventing a mapping.
9. Only an explicit employer-contribution `Advance (CR)` credit follows the
   established Employee Advances Receivable mapping. The deduction column can
   have the same label: do not count both columns as separate split adjustments.
   **ZayZoon repayments are not Payroll Advances or Employee Advances Receivable.**
   Do not add a separate advance adjustment for ZayZoon or deduct it again from
   the reproduced gross-wage/contribution split.
10. Sum all proposed lines and compare with both the report control and actual
    withdrawal. The historical control was Total Gross Wages plus Contributions
    Total. Verify row earnings/contribution decompositions too. Any unexplained
    difference remains visible and blocks a claim of an exact tie-out; no plug or
    catch-all account is permitted.

Historical validation compares account, description and signed amount line by
line with the final corrected split, not just its total. Reusing known mappings
does not make a new run independently verified against QuickBooks.

## QuickBooks account mapping

These are the full paths last confirmed from the owner's December 2026 account
reorganization. Refresh them against the current Chart of Accounts before use;
do not recreate moved accounts merely because an old path fails.

| Split category | Full account path |
| --- | --- |
| ABA / Clinical wages | `Cost of labor - COGS:Salaries & wages:ABA / Clinical Wages` |
| Psychology wages, including the instructed 1099 mapping | `Cost of labor - COGS:Salaries & wages:Psychology Wages` |
| Administrative wages | `Cost of labor - COGS:Salaries & wages:Admin Wages` |
| Owner payroll wages | `Cost of labor - COGS:Salaries & wages:Owner Wages` |
| Employer taxes | `Cost of labor - COGS:Payroll Costs (non-wage):Employer Payroll Taxes` |
| Employee benefits | `Cost of labor - COGS:Payroll Costs (non-wage):Employee benefits` |
| Owner medical/health contributions | `Cost of labor - COGS:Payroll Costs (non-wage):Owner Health Insurance` |
| Workers' compensation | `Cost of labor - COGS:Payroll Costs (non-wage):Workers' compensation insurance` |
| PEO administration and new-employee setup | `Cost of labor - COGS:Payroll Costs (non-wage):Payroll / PEO Fees` |
| Background checks | `Staff Support & Development:Recruitment & Onboarding:Onboarding costs` |
| Mileage reimbursements | `Clinical & Client Services:Transportation` |
| Expense reimbursements | `Clinical & Client Services:Employee Reimbursements` |
| Explicit advance contribution credit | `Loans to others:Employee Advances Receivable` |
| Accrual liability | `Accrued Payroll & Benefits` |

The last two are balance-sheet accounts. A P&L alone cannot verify their current
paths. Generic Payroll expenses or historical Payroll Advances postings are not
authorization to change the mappings above or to duplicate the withdrawal.

Copy/paste withdrawal rows use tab-separated **Category, Description, Amount**.
Leave Description blank where required by the existing workflow; preserve a
required existing ACH description when appropriate. Do not paste headers or a
total as an additional expense line. Journal rows use **Account, Debit, Credit**
with the unused amount column blank. Credits keep their sign in withdrawal rows;
journals express direction through the debit and credit columns.

## Month-end accrual and exact reversal

For costs attributable to a pay period, calculate each eligible category as:

```text
Accrued amount = full pay-run eligible amount
                 × workdays in the closing month / total workdays in the period
```

Use the Monday-through-Friday workday count used in the historical calculations;
never silently substitute calendar days, timesheet hours or a holiday adjustment
without a confirmed calendar rule. Show the period dates, numerator, denominator,
eligible category bases and rounding. Count dates inclusively.

| Category | Wage-period accrual treatment |
| --- | --- |
| Clinical, Psychology and Admin wages | Include amounts attributable to the period. |
| Regular owner wages | Include when regular and attributable to the period. Exclude irregular owner pay unless its period attribution is established. |
| Employer payroll taxes | Include the applicable wage-period amount. |
| Employee benefits and Owner Health Insurance billed for the pay-date month | Exclude; allocate by coverage month separately if needed. |
| Workers' compensation | Conditional on the unresolved basis check above. |
| PEO/setup fees, onboarding, mileage, reimbursements and advances | Normally exclude from the wage accrual. |

Use exact-decimal or integer-cent arithmetic. Round each prorated account line to
cents consistently (half up), then sum those rounded lines for the liability.
Do not round only the grand total or force a rounding difference into an expense.

- Date the accrual on the last day of the closing month: debit eligible expenses,
  credit Accrued Payroll & Benefits. Preserve credit adjustments in the opposite
  direction where the eligible source amount is negative.
- Date the exact reversal on the first day of the next month: identical accounts
  and amounts, with debit and credit directions swapped. Use either QuickBooks'
  reversal function or a manual reversal, never both.
- Use descriptive identifiers such as `PAYROLL-ACCR-MMDDYY` and
  `PAYROLL-ACCR-MMDDYY-R`, with the appropriate date for each entry. Existing
  journal identity takes precedence over this naming convention.
- Keep the full withdrawal split on pay date. Accrued expenses then offset the
  next month's reversal when the actual payroll is recorded.
- A period can have every workday in one month and still need an accrual when
  payment occurs in the next month. Conversely, do not accrue an expense already
  recognized in the correct month by another entry.
- One run does not establish a complete month close. Check later pay runs for
  remaining dates at month end, even if only one closing-month workday remains.

### Synthetic example: work entirely in the prior month

A run paid in month B covers ten workdays, all in month A. The withdrawal contains
$10,000 wages, $800 employer taxes, $1,000 monthly benefits, $200 owner health
insurance and $100 workers' compensation: $12,100 total.

If benefits and owner health insurance cover month B, leave their combined $1,200
in B. Accrue $10,800 of wages and taxes in A and reverse $10,800 in B. If workers'
comp is confirmed wage-based, both journals instead total $10,900; if coverage-
month-based, leave it in B. The month-B withdrawal stays $12,100 either way.
These figures are wholly synthetic, not Wisteria payroll evidence.

## Correcting earlier benefit accruals

For each existing pair, inspect the complete accrual and reversal before editing.
Remove monthly Employee benefits and Owner Health Insurance lines from **both**
entries, then recalculate each balancing liability line from the remaining signed
expense lines. A negative benefit credit can make the revised accrual increase;
do not assume every correction reduces the liability.

Leave the withdrawal split intact. Verify each journal balances, the corrected
pair cancels line by line, and expenses stay in their actual coverage month.
Record what was corrected privately. Do not claim that documenting the procedure
corrected the books, delete an unmatched journal on a guess, or alter closed or
approved periods without the applicable authorization.

## Find, match and verify existing entries

Match a withdrawal using payroll identifier where available, pay date, amount,
payee, bank account and transaction details. Multiple plausible candidates
require a selection; amount alone is not a safe automatic match. Inspect the
actual transaction type: Expense, Bill Payment and pending bank-feed items do not
necessarily have the same editing path.

When the journal number is unknown, inspect transaction detail for Accrued Payroll
& Benefits, or run a Journal report covering the closing and next months. Check
dates, debit/credit direction, amount, description and all expense lines. Widen
the date range when an entry may have the wrong date. An account-filtered P&L
drill-down verifies only the accounts shown, not a whole journal or its balance.

Before saving or proposing a save, show the original transaction, proposed lines,
exact total, differences, accrual dates, eligible bases and exact reversal. After
an authorized save, read back the complete transaction or obtain a complete
export. A rerun detects an already-applied split and existing journal pair rather
than creating another copy. Reconcile uncertain save outcomes before retrying.

Live connector capability must be inspected for the current connection. The
previously available chat connector did not expose expense-split editing; that
observation is not a permanent limitation of QuickBooks. A custom API integration
was discussed but not built or activated. Copy/paste, import and API operations
must update the existing entry, or follow an explicitly reviewed pending-bank-
transaction workflow; ordinary bank CSV upload is not an existing split update.

## Decision history and future changes

| Recorded decision | Current effect |
| --- | --- |
| Reproduce the final manual splits | Existing mappings, exact cents, source pay-run data and line-level comparisons govern. |
| Include 1099 earnings in Psychology | Preserve the owner-directed account/category treatment described above. |
| Reorganized December account hierarchy | Use the current paths in the mapping table rather than superseded expense parents. |
| Monthly benefits clarification, recorded December 8, 2026 | Supersedes earlier workday accruals of Employee benefits and Owner Health Insurance; paired historical corrections remain unverified. |
| Workers' compensation basis not yet established | Keep the basis check visible; do not silently apply the benefits change or assume wage timing. |

For future changes, record the owner's decision, effective scope/date, affected
mapping or calculation, whether historical pairs need correction, and validation
status. Keep one current policy here; do not treat a new report, an earlier chat
example, or an agent's suggested target as an owner-authorized rule change.
