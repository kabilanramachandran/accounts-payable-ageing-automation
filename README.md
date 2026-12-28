# Accounts Payable Ageing & Payment Priority

**AP ageing buckets with amount-x-days priority so payment runs target the right invoices.**

By **Kabilan Ramachandran** — FP&A Analyst / Senior Accountant · MSc Business Analysis · CIMA in progress (Management Case Study level) · 7+ years UAE & Sri Lanka finance
Category: AP/AR, Working Capital & Treasury · Tools: Python, pandas

> The friendly version first — full detail underneath.

![Accounts Payable Ageing & Payment Priority — dashboard summary from sample data](outputs/dashboard.png)
*A visual summary computed from synthetic sample data.*

![Accounts Payable Ageing & Payment Priority — chart from sample data](outputs/chart.png)
*Chart computed from this project's synthetic sample data by running the code — not real company results.*

## Key numbers from the sample run

| Metric | Sample value |
|---|---:|
| Open items | 80 |
| Total outstanding (AED) | 8,727,748 |
| Overdue amount (AED) | 6,437,865 |
| Overdue share % | 73.76% |
| 90+ days amount (AED) | 1,203,944 |
| Estimated provision (AED) | 882,073 |

> **Insight:** Overdue exposure is AED 6,437,865 (73.8% of the ledger); 90+ days needs escalation first.

## The problem it solves
Paying invoices in arrival order strains cash and supplier relationships at the same time.

## Approach
1. Bucket open items by days overdue.
2. Estimate provision by bucket policy rates.
3. Prioritise by amount x days so effort goes where cash is.

## Skills on show — hire me for
This project demonstrates AP/AR ageing and collections prioritisation — and working-capital days analysis that frees cash without new borrowing. The method transfers directly to live ERP/reporting data; the sample dataset is only there so you can verify the logic yourself.

Available for freelance/consulting engagements in this area: **[https://kabilanramachandran.github.io/](https://kabilanramachandran.github.io/)**

## Run it yourself
```bash
pip install -r requirements.txt
python accounts_payable_ageing_automation.py
```
Outputs are written to `outputs/results.md` and `outputs/summary.csv`.
The committed outputs were produced by actually running this code on the
sample dataset — re-running reproduces them exactly (deterministic data).

## Sample data & honesty note
> **Sample / synthetic portfolio project.** `data/sample_data.csv` (80 rows) is invented and labelled in `data/SAMPLE-DATA-NOTICE.txt`; every number above was produced by actually running this code on that dataset. No real clients, employers or results are claimed. Amounts are in AED where stated, reflecting a UAE finance context.

## Files
- `accounts_payable_ageing_automation.py` — analysis code (runnable)
- `data/sample_data.csv` — synthetic sample dataset
- `outputs/results.md` — computed headline metrics and interpretation
- `outputs/summary.csv` — full computed detail
- `outputs/chart.png` — chart rendered from the computed sample outputs

## Skills shown
Working capital, AP/AR management, Treasury, Cash-flow management · Python, pandas

## Limitations
Rules and rates here are documented sample inputs, not your company's policy. Nothing in this repo is tax, audit or investment advice.

---
Related projects: [accounts-receivable-collections-prioritiser](https://github.com/kabilanramachandran/accounts-receivable-collections-prioritiser) · [working-capital-optimisation-analysis](https://github.com/kabilanramachandran/working-capital-optimisation-analysis)
