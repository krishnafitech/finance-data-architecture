# Finance Data Architecture

Reference architectures and design notes for finance data across ERP, EPM, BI and AI. Covers how actuals, workforce data and master data move between systems such as Workday Financials, Workday HCM, Workday Adaptive Planning, OneStream and Oracle EPM Cloud, and where AI fits.

## Contents
| # | Topic | What it covers |
|---|---|---|
| 01 | [ERP, EPM and BI reference architecture](architectures/01-erp-epm-bi-reference.md) | Layers, ownership and principles |
| 02 | [Actuals load design](architectures/02-actuals-load-design.md) | Grain, periods, mapping, unmapped rows, currency and control checks |
| 03 | [Chart of accounts mapping](architectures/03-chart-of-accounts-mapping.md) | Approach for ERP migration and EPM mapping, with common traps |
| 04 | [Finance dimension governance](architectures/04-finance-dimension-governance.md) | Systems of record, owners and the change process |
| 05 | [Where AI fits](architectures/05-ai-layer-on-finance-data.md) | Good use cases and a guardrail pattern for LLMs on finance data |
| | [Glossary](glossary.md) | Plain definitions of common terms |

Diagrams are written in Mermaid, so GitHub renders them directly.

## Who this is for
Finance systems architects, FP&A leads, ERP and EPM consultants, and data engineers who work with finance teams.

## Notes
- The patterns are vendor-neutral where possible. Product names are used only as examples.
- No client architectures or data are included.

## Related
- [financeaidata](https://github.com/krishnafitech/financeaidata): 40 Python ML labs for ERP, EPM and FP&A
- [finance-ai-agents](https://github.com/krishnafitech/finance-ai-agents)
- [adaptive-planning-toolkit](https://github.com/krishnafitech/adaptive-planning-toolkit)
- [workday-integration-patterns](https://github.com/krishnafitech/workday-integration-patterns)

## License

MIT. Copyright (c) 2026 Krishna Singh. You may use, change and share this code if you keep the copyright notice. See [LICENSE](LICENSE).
