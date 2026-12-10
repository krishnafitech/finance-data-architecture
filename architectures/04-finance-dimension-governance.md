# Finance dimension governance

Finance dimensions are accounts, entities, cost centers, projects, products and regions. When each system keeps its own version, every report starts with a reconciliation.

## Who owns what
| Dimension | System of record | Business owner | Consumers |
|---|---|---|---|
| Ledger accounts | ERP | Controller | EPM, BI |
| Legal entities | ERP | Group reporting | EPM, HCM, BI |
| Cost centers | ERP or HCM (agree one) | FP&A | EPM, HCM, BI |
| Projects | ERP or PPM | PMO | EPM, BI |
| Products | ERP or product master | Product finance | EPM, CRM, BI |

## Change process
```mermaid
flowchart LR
  R[Request new or changed value] --> A[Owner approves]
  A --> S[Create in system of record]
  S --> P[Propagate to EPM and BI<br/>mapping updated]
  P --> V[Validate next load]
```

## Rules
- Create new values in the system of record first, never in EPM first.
- Each new value needs a parent in every hierarchy that uses it.
- Inactivate values instead of deleting them, so history still reports.
- Keep a monthly list of new and changed values, and check that each one is mapped downstream.
