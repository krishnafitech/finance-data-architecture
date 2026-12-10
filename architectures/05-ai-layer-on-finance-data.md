# Where AI fits in finance data architecture

AI is useful in finance where a person reviews a lot of data to find a few things that matter. It is risky where it changes official numbers without review.

## Good fits
| Use case | Data it needs | Output |
|---|---|---|
| Variance commentary drafts | Budget and actuals by account and cost center | Draft text for an analyst to edit |
| Journal and invoice review | Journal lines, invoices, supplier master | A ranked review queue with reasons |
| Driver-based forecasting | History of drivers and outcomes | A forecast range to compare with the plan |
| Mapping suggestions | Account names and types | Suggested matches with confidence |
| Plan data health checks | HR export and plan personnel data | A list of issues with cost impact |

## Architecture pattern
```mermaid
flowchart LR
  D[Governed finance data] --> C[Python calculations<br/>every number computed here]
  C --> L[LLM<br/>writes text from computed facts]
  L --> G[Guardrail<br/>numbers must match the facts]
  G --> H[Person reviews and approves]
  H --> S[EPM or report]
```

## Rules
1. Compute numbers in code. Use the LLM for language, not arithmetic.
2. Check every number in generated text against the computed facts.
3. Keep a person in the approval step for anything that reaches a plan or a report.
4. Log inputs, outputs and approvals so the result can be audited.
5. Do not send personal data (salaries, names) to an external model unless policy allows it.

Working examples are in [finance-ai-agents](https://github.com/krishnafitech/finance-ai-agents).
