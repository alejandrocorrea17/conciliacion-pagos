# Payment Reconciliation

UiPath process that reconciles customer payments in a bank statement against the payment tickets registered by the support team, to find payments that match, are missing or have a different amount.

> This repository uses fictitious data only. It contains no real customer, payment or credential information.

## Business case

A finance team receives a daily bank statement and has to confirm, one by one, that each payment matches a ticket in the support system before closing it. The process automates that comparison and leaves only the differences for a person to review.

## Flow

```
Main.xaml
 └── LeerFuentes.xaml        reads extracto.csv and pagos_tickets.csv
      └── ValidarFuentes.xaml   validates each source
 └── Conciliar               (in progress) match by Referencia and compare Monto
 └── Reporte                 (planned) output file with matched and unmatched payments
```

## Inputs

| File | Columns |
|---|---|
| `Data/Input/extracto.csv` | Fecha, Referencia, Descripcion, Monto |
| `Data/Input/pagos_tickets.csv` | Ticket, Referencia, Monto, Estado |

## Validation and exception handling

Bad input data stops the process with a `BusinessRuleException`, so it is reported as a business error and not retried as a system failure:

- Source file does not exist
- Source file has no rows
- Required columns are missing (lists which ones)
- Amounts that cannot be parsed as decimal (lists the row numbers)

Amounts are converted to `Decimal` with invariant culture, so the result does not depend on the regional settings of the robot machine.

## Status

| Step | State |
|---|---|
| Read sources | Done |
| Validate sources | Done |
| Reconcile by reference and amount | In progress |
| Output report | Planned |

## Development workflow

- One feature branch per change, merged through pull requests
- [PR template](PULL_REQUEST_TEMPLATE.md) with a checklist: Workflow Analyzer clean, no hardcoded values, no credentials or customer data in logs, business and system exceptions separated, argument naming (`in_`, `out_`, `io_`)
- Passwords excluded from logs in the project runtime settings
- Built with Claude Code and the UiPath `uip` CLI; [AGENTS.md](AGENTS.md) defines the rules the agent follows (validate and build after every change, never publish without approval)

## Run

Requirements: UiPath Studio 26.10 on Windows.

1. Open `project.json` in Studio
2. Run `Main.xaml`

## Stack

UiPath Studio 26.10 · VB.NET expressions · LINQ over DataTables · Invoke Code
