# Invoice Triage Report

- Input: invoice_triage_input.csv
- Rows total: 9
- Clean (approved, non-duplicate): 4
- Duplicates excluded: 2
- Missing approval excluded: 2
- Invalid excluded: 1

## Exported rows (4)

| doc_id | date | party | direction | amount |
|---|---|---|---|---|
| INV-EX-003 | 2026-12-02 | Brightline IT | payable | -320.00 |
| INV-EX-005 | 2026-12-04 | Acme Retail LLC | receivable | 2500.00 |
| INV-EX-006 | 2026-12-05 | Acme Retail LLC | receivable | 1800.00 |
| INV-EX-008 | 2026-12-07 | Blue Ocean Marketing | payable | -475.25 |

## Duplicates excluded (2)

| doc_id | party | invoice_number | reason |
|---|---|---|---|
| INV-EX-002 | Northwind Supplies | NW-2291 | same invoice_number as INV-EX-001 |
| INV-EX-007 | Northwind Supplies | NW-2291B | same party+amount+date as INV-EX-001 |

## Missing approval excluded (2)

| doc_id | party | invoice_number | amount |
|---|---|---|---|
| INV-EX-001 | Northwind Supplies | NW-2291 | -1240.50 |
| INV-EX-004 | City Power Co | CP-1190 | -88.75 |

## Invalid excluded (1)

| doc_id | reason |
|---|---|
| INV-EX-009 | amount invalid |
