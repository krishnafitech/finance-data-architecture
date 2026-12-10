# Reference architecture: ERP, EPM and BI

How finance data moves from transactions to plans to reports, and who owns each step.

```mermaid
flowchart LR
  subgraph Sources
    HR[HCM<br/>workers, positions, pay]
    ERP[ERP<br/>GL, AP, AR, assets, projects]
    CRM[CRM<br/>pipeline, bookings]
    OPS[Operational systems<br/>usage, tickets, volumes]
  end
  subgraph Integration
    INT[Extracts and loads<br/>reports, APIs, files]
    MAP[Mapping and master data<br/>accounts, entities, cost centers]
  end
  subgraph Planning
    EPM[EPM<br/>budget, forecast, workforce, consolidation]
  end
  subgraph Analytics
    DW[Data platform<br/>warehouse or lakehouse]
    BI[BI dashboards]
    AI[AI and ML<br/>forecasts, anomalies, agents]
  end
  HR --> INT
  ERP --> INT
  CRM --> INT
  OPS --> INT
  INT --> MAP --> EPM
  ERP --> DW
  EPM --> DW
  DW --> BI
  DW --> AI
  AI -.suggestions.-> EPM
```

## Roles of each layer
| Layer | Owns | Does not own |
|---|---|---|
| ERP | Transactions, the official ledger, legal entity books | Plans and forecasts |
| HCM | Workers, positions, compensation | Cost allocation logic |
| EPM | Budgets, forecasts, scenarios, consolidation and management reporting | Transactions |
| Data platform | History, joins across systems, detail EPM does not need | The official numbers |
| BI | Visuals and self-service analysis | Business logic that should live upstream |
| AI and ML | Suggestions: forecasts, flags, draft commentary | Final numbers or approvals |

## Principles
1. **One system of record per data type.** Actuals come from the ERP. Workers come from HCM. Plans come from EPM.
2. **Map once.** Account, entity and cost center mapping lives in one maintained place, used by every load.
3. **Plan at the grain people decide at.** EPM does not need every invoice. Keep detail in the ERP or data platform and drill to it when needed.
4. **Reconcile every hop.** Each load ends with a control total check.
5. **AI suggests, people approve.** AI outputs go back as suggestions or draft text, never as silent overwrites of plan numbers.
