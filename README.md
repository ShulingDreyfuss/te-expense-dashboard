# Travel & Expense (T&E) Dashboard — Power BI

A two-page Power BI dashboard for **Travel & Expense** reporting: how much the company spends, how fast reports are submitted and paid, and **which expenses break the travel policy**.

> **100% synthetic data.** All names, IDs and amounts are made up for practice.

![Overview page](overview.png)

![Exceptions page](exceptions.png)

---

## Pages

| Page | What it answers |
| --- | --- |
| **Overview** | How much do we spend, where, and how fast are reports submitted and paid? |
| **Exceptions** | Which expenses break the policy, and who should we follow up with first? |

Both pages filter by **Department**, and the Overview page also filters by **Trip Month**. A **Clear filters** button resets the slicers.

---

## Data model

| Table | Rows | Description |
| --- | --- | --- |
| employees | 23 | employee, department, manager |
| expense_reports | 55 | one row per trip report: trip dates, submit date, approver, paid date, status |
| expense_lines | 497 | one row per expense: date, category, merchant, amount, receipt Y/N, payment type |
| policy_caps | 5 | Airfare $600/trip, Hotel $250/night, Meals $75/day, Ground Transport $100/ride, Entertainment $150/event; receipt required over $25 |

Relationships: `employees` → `expense_reports` → `expense_lines`, and `policy_caps` → `expense_lines` (by category).
Data as of Nov 30, 2026.

---

## KPIs (Overview)

| KPI | Result | DAX idea |
| --- | --- | --- |
| Total T&E | $65.37K | `SUM(expense_lines[amount])` |
| Missing receipt % | 2.74% | lines with no receipt ÷ lines **over $25** (only lines that need a receipt) |
| Over cap $ | $1.68K | `SUMX(expense_lines, MAX(0, amount - RELATED(policy_caps[cap])))`, line by line |
| Avg submit days | 13.0 days | trip end → report submitted, per report |
| Late reports | 3 | submitted more than 30 days after the trip |
| Avg reimburse days | 8.7 days | submitted → paid, paid reports only |

Charts: spend by department, by category, by month, and top 5 employees by spend.

---

## Exception rules (Exceptions page)

| Exception | Rule | Found |
| --- | --- | --- |
| Duplicate claim | same employee + date + merchant + amount | 2 pairs |
| Split charge | meals at the same merchant on the same day, each line under the $75/day cap, but the total is over it | 2 |
| Missing receipt | no receipt on a line over $25 | 11 lines |
| Over cap | amount above the category cap | 23 lines ($1.68K over) |
| Self-approval | the approver is the employee | 2 reports |

Each expense line gets **one** exception type with `SWITCH(TRUE(), …)`, ranked by risk (duplicate → split charge → missing receipt → over cap), so the counts add up: **42 flagged lines**.

```DAX
exception_type =
SWITCH( TRUE(),
    expense_lines[dup_count] > 1, "Duplicate",
    expense_lines[split_flag] = "Split charge", "Split charge",
    expense_lines[receipt] = "N" && expense_lines[amount] > 25, "Missing receipt",
    expense_lines[amount] > RELATED( policy_caps[cap] ), "Over cap",
    BLANK()
)
```

The page shows exceptions by type, the top 5 employees by number of exceptions, and a detail table of every flagged line.

![Exceptions page filtered to Sales](exceptions_sales.png)

---

## Key findings

- **Hotel and airfare are about 80% of T&E**, and most over-cap spend is hotel nights in an expensive city. Preferred hotel rates would be the first place to save.
- **Duplicates hide across different reports.** Both duplicate pairs were claimed in two separate reports, each with a receipt, so a reviewer checking one report at a time would miss them.
- **Some policy breaks only show up in groups.** Each split-charge line is under the meal cap, but each day's total is almost double the cap.
- **Sales has 24 of the 42 flagged lines**, so policy training would start there.
- **The most recent month looks low** because some trips aren't submitted yet. Months should be compared after the 30-day submission window closes.

---

## Data cleaning (Power Query)

- Category had hidden spaces and mixed capitals ("hotel ", "HOTEL") → **Trim** + **Capitalize Each Word**, so every line matches its policy cap
- Dates loaded as numbers → changed to **Date** type
- Employees table headers were stuck in the first row → **Use First Row as Headers**

## Validation

Every KPI and exception count was checked against an answer key calculated separately before the charts were built.

---

## Files

| File | Description |
| --- | --- |
| `te_dashboard.pbix` | Power BI report |
| `TE_Practice_Data.xlsx` | synthetic data (4 tables) |
| `overview.png`, `exceptions.png`, `exceptions_sales.png` | screenshots |

**Tools:** Power BI Desktop, Power Query, DAX
