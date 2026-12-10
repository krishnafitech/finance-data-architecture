# Chart of accounts mapping for ERP migration and EPM

Mapping a legacy chart of accounts to a new ERP or EPM chart is one of the longest tasks in an ERP migration. Most of the effort is spent on the last 20 percent of accounts.

## Approach
1. **Extract** the legacy chart with names, types, balances and activity for the last 12 months.
2. **Remove** accounts with no balance and no activity. They often make up a large part of the chart.
3. **Group** by account type (asset, liability, equity, revenue, expense) so matches stay within the right type.
4. **Suggest matches** with text similarity on account names, then rank by confidence. See lab 39 in [financeaidata](https://github.com/krishnafitech/financeaidata), which compares word overlap, TF-IDF and fuzzy matching.
5. **Review** low-confidence matches with accountants. Never auto-accept below an agreed confidence.
6. **Test** by mapping a full trial balance and checking totals by type and entity.

```mermaid
flowchart LR
  A[Legacy chart] --> B[Remove inactive accounts]
  B --> C[Group by account type]
  C --> D[Suggest matches<br/>text similarity]
  D --> E{Confidence}
  E -->|high| F[Accept with sample check]
  E -->|low| G[Accountant review]
  F --> H[Map trial balance and tie out]
  G --> H
```

## Mapping table columns
`Legacy_Account, Legacy_Name, Legacy_Type, New_Account, New_Name, Match_Method, Confidence, Reviewed_By, Review_Date, Notes`

## Common traps
- One legacy account that splits into several new accounts based on cost center or project. Model this as a rule, not a 1:1 row.
- Different sign conventions between the old and new systems.
- Statistical accounts (headcount, square feet) mixed into the financial chart.
