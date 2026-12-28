# Accounts Payable Ageing & Payment Priority

> **SAMPLE / SYNTHETIC PORTFOLIO PROJECT** — built to demonstrate method and
> skills. All data is invented; no real clients, employers or results.

**Author:** Kabilan Ramachandran — FP&A Analyst / Senior Accountant | MSc Business Analysis | CIMA in progress (Management Case Study level) | Dubai/UAE & Sri Lanka finance experience
**Category:** AP/AR, Working Capital & Treasury · **Tools:** Python, pandas

## Problem
Paying invoices in arrival order strains cash and supplier relationships at the same time.

## What this project does
AP ageing buckets with amount-x-days priority so payment runs target the right invoices.

## Method
1. Bucket open items by days overdue.
2. Estimate provision by bucket policy rates.
3. Prioritise by amount x days so effort goes where cash is.

## How to run
```bash
pip install -r requirements.txt
python accounts_payable_ageing_automation.py
```
Outputs are written to `outputs/results.md` and `outputs/summary.csv`.
The committed outputs were produced by actually running this code on the
sample dataset — re-running reproduces them exactly (deterministic data).

## Sample data
`data/sample_data.csv` (80 rows) is fully synthetic and labelled as
such in `data/SAMPLE-DATA-NOTICE.txt`. Amounts are in AED where stated,
reflecting a UAE finance context; entities and counterparties are invented.

## Files
- `accounts_payable_ageing_automation.py` — analysis code (runnable)
- `data/sample_data.csv` — synthetic sample dataset
- `outputs/results.md` — computed headline metrics and interpretation
- `outputs/summary.csv` — full computed detail

## Skills shown
Working capital, AP/AR management, Treasury, Cash-flow management · Python, pandas

## Limitations
Sample data and simplified rules: thresholds, rates and weights are documented
in the code and must be replaced with live policy/ERP data before any real
decision. Tax projects are estimators, not tax advice.

## Sample results (synthetic data, verified by running the code)

- Open items: 80
- Total outstanding (AED): 8727748.27
- Overdue amount (AED): 6437864.79
- Overdue share %: 73.76
- 90+ days amount (AED): 1203943.81
- Estimated provision (AED): 882073.02

Full results: `outputs/results.md`.
