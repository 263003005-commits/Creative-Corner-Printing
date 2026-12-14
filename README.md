# Creative Corner Printing – Funds Dashboard

## Purpose
Show the owner where operating funds come from and how much is actually available.

## Source classification
| Source | Type | Counts as earnings? |
|---|---|---|
| Walk-in cash | Operating | Yes |
| bKash / Nagad | Operating | Yes |
| Corporate credit settlement | Operating (collection of an earlier sale) | Yes, when cash is received |
| Family investor advance | Liability, owed back | No |
| Savings transfer | Internal transfer of own money | No |

## Key definitions
- **Total cash received** = sum of all six sources.
- **Earned operating receipts** = the four operating sources.
- **Available (own money)** = total cash received − advances received (repaid and still owed).
- **Open receivables** = unpaid invoices. Tracked on a separate sheet, never added to cash.

## Files
1. `dashboard.html` / published link – the owner's visual dashboard.
2. `Creative_Corner_Funds_Dashboard.xlsx` – working model: Receipts (daily entry with source dropdown), Invoices (ledger), Dashboard (SUMIFS formulas).
3. `README.md` – this document.
4. `receipts.csv`, `invoices.csv` – source data.

## Assumptions
- Sample data for 1–14 Dec 2026 (Fridays closed). Replace with real entries.
- Advance repaid to date (BDT 10,000) is an input on the Dashboard sheet.
- Expenses are not recorded, so "available" is cash received after the advance obligation, not a bank balance.
- A corporate payment is entered on Receipts and marked Paid on Invoices, so it is counted once as cash.
