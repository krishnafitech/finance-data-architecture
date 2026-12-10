# Actuals load design: ERP to EPM

```mermaid
sequenceDiagram
  participant GL as ERP general ledger
  participant X as Extract
  participant M as Mapping
  participant E as EPM actuals
  participant R as Reconciliation
  GL->>X: Trial balance by entity, account, cost center, period
  X->>M: Raw rows
  M->>M: Map account, entity, cost center. Flag unmapped rows.
  M->>E: Load mapped rows for the open periods
  E->>R: EPM actuals export
  GL->>R: Same trial balance
  R-->>M: Breaks and unmapped values to fix
```

## Design decisions
| Decision | Options | Guidance |
|---|---|---|
| Balance or activity | Period activity, or ending balance | P&L as activity, balance sheet as ending balance, unless the EPM tool expects otherwise |
| Periods per run | Open period only, or open plus prior | Open plus prior catches late journals |
| Grain | Natural account, or rolled-up account | Load at the grain the EPM model plans and reports |
| Mapping method | Exact, ranges, or rules by attribute | Exact or ranges, kept in a table finance can read |
| Unmapped rows | Fail the load, or load to a suspense account | Load to suspense and alert, so totals still tie |
| Currency | Load local, reporting, or both | Load local currency, translate in EPM, unless group reporting is done in the ERP |

## Control checks after each load
- Total by entity and period equals the trial balance.
- Count of unmapped rows and their amount.
- Suspense account balance is zero after mapping fixes.
- Latest loaded period matches the close calendar.
