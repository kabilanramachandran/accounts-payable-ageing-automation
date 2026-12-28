# Results — Accounts Payable Ageing & Payment Priority

> SAMPLE / SYNTHETIC DATA — computed by running the code on the
> invented dataset in `data/sample_data.csv`. Not real company results.

## Headline metrics

- **Open items:** 80
- **Total outstanding (AED):** 8727748.27
- **Overdue amount (AED):** 6437864.79
- **Overdue share %:** 73.76
- **90+ days amount (AED):** 1203943.81
- **Estimated provision (AED):** 882073.02
- **Counterparties:** 6
- **Top priority counterparty:** Supplier Alpha
- **Top priority amount (AED):** 170661.77
- **Top priority days:** 132

## Interpretation

- Overdue exposure is AED 6,437,865 (73.8% of the ledger); 90+ days needs escalation first.
- Priority score = amount x days overdue, so large-and-old items surface above small-and-ancient ones.
- Provision rates by bucket (0/1/5/15/40%) are sample policy inputs — replace with IFRS 9 expected-credit-loss rates in live use.

Full detail: `outputs/summary.csv`.
