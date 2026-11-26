# Banking Customer Analytics — SQL → Python → Power BI

End-to-end analysis of a 3,000-client retail banking portfolio, from raw CSV
through SQL storage and exploratory analysis to a four-page interactive
dashboard.

**Stack:** MySQL · Python (pandas, seaborn, matplotlib) · Power BI · DAX

---

## Dashboard

| Page | Preview |
|---|---|
| **Home** — portfolio KPIs and navigation | ![Home](images/home.png) |
| **Loan Analysis** — lending by relationship, occupation, income band | ![Loan Analysis](images/loan-analysis.png) |
| **Deposit Analysis** — deposits across the same dimensions | ![Deposit Analysis](images/deposit-analysis.png) |
| **Summary** — loans vs deposits, growth over time, relationship table | ![Summary](images/summary.png) |

> Download [`Banking_Dashboard_2026.pbix`](powerbi/Banking_Dashboard_2026.pbix)
> to explore interactively (requires Power BI Desktop), or view
> [the PDF export](docs/dashboard.pdf).

---

## Headline figures

| Metric | Value |
|---|---|
| Clients | 3,000 |
| Total lending | 4.38bn |
| Total deposits | 3.77bn |
| Relationship value | 8.15bn |
| Loan-to-deposit ratio | 116.4% |

---

## Key findings

**The bank lends more than it holds.** A loan-to-deposit ratio of 116.4% means
lending exceeds the deposit base — the defining metric of the portfolio, and
stable across every segment (1.10–1.19).

**Client acquisition tripled from 2019.** Roughly 110 new clients a year for two
decades, then 187 in 2019, 248 in 2020 and 194 in 2021.

**Risk Weighting is the only attribute that separates customers.** Median
deposits climb monotonically across its five tiers (274k → 849k, Kruskal-Wallis
p ≈ 3e-73). Loyalty Classification (p = 0.087), Fee Structure (p = 0.34),
Nationality (p = 0.87), Gender (p = 0.74) and Properties Owned (p = 0.54) show
no significant differences at all.

**"Risk Weighting" actually measures wealth, not risk.** It correlates 0.67 with
Estimated Income; income, deposits, loans and card balances all rise together
across its tiers. It should be read as an exposure band.

**The loyalty tiering is not aligned with value.** Jade (1,331 clients) records
the highest median deposits at 491k; Platinum (317 clients) the lowest at 435k.

**Deposits are concentrated.** The top 10% of clients hold 32.4% of all deposits;
the top 20% hold 51.5%.

**Estimated Income is a weak predictor.** It correlates only 0.26 with Bank
Deposits — reported income explains little of actual balances held.

Full analysis in [`notebooks/BankEDA.ipynb`](notebooks/BankEDA.ipynb).

---

## Data quality notes

Two issues found during EDA and documented rather than silently patched:

1. **`Client ID` is not unique.** 60 records share an ID with a record of a
   different name and age (e.g. `IND15088` appears as both a 42-year-old and a
   56-year-old). It cannot serve as a primary key.
2. **Zeros that look like missing values.** 34 clients show exactly 0.00 across
   Bank Deposits, Checking and Saving simultaneously while carrying six-figure
   loans and non-zero foreign currency balances.

All financial variables are right-skewed (skew 0.71–2.19), so medians are
reported throughout rather than means.

---

## DAX measures

```dax
Total Clients   = COUNTROWS('Banking')

Total Loan      = SUM('Banking'[Bank Loans])
                + SUM('Banking'[Business Lending])
                + SUM('Banking'[Credit Card Balance])

Total Deposit   = SUM('Banking'[Bank Deposits])
                + SUM('Banking'[Saving Accounts])
                + SUM('Banking'[Checking Accounts])
                + SUM('Banking'[Foreign Currency Account])

Relationship Value = [Total Loan] + [Total Deposit]

Loan to Deposit Ratio = DIVIDE([Total Loan], [Total Deposit])

Avg Relationship per Client = DIVIDE([Relationship Value], [Total Clients])
```

---

## Repository structure

```
.
├── data/        Banking.csv — 3,000 rows, 25 columns
├── sql/         schema and import scripts
├── notebooks/   BankEDA.ipynb — exploratory analysis
├── powerbi/     Banking_Dashboard_2026.pbix
├── images/      dashboard page screenshots
└── docs/        dashboard.pdf
```

## Reproducing

1. Create the database and load the data:
   ```sql
   CREATE DATABASE banking_case;
   USE banking_case;
   ```
   Then import `data/Banking.csv` into a `customer` table.
2. Run `notebooks/BankEDA.ipynb` for the exploratory analysis.
3. Open the `.pbix` in Power BI Desktop and point the source at your copy
   of `Banking.csv`.

---

*Dataset is synthetic, used for learning purposes. No real customer data.*
