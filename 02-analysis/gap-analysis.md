# Gap analysis: as-is vs to-be

## Summary of the as-is process

| Finding | What it meant on the floor |
|---|---|
| **Many steps were manual only** | Requisition, inspection, relaxation, marker hand-over, lay sheet, numbering, bundling, embellishment QC and recut, input challan: all on paper, with no ERP record. |
| **No validation between input and output** | Every section could post any quantity. Nothing stopped a section from recording more output than it received, or more input than the previous section had released. |
| **No sequence control** | A later stage could be posted before the earlier stage, and entries could be edited after the next stage had used them. |
| **Fabric not linked to cutting** | ERP never compared lay weight with fabric issued, so fabric over-use stayed hidden. |
| **Job-to-job fabric swaps outside ERP** | Fabric was issued under one job and cut for another. Job records no longer matched actual cutting. |
| **Rejects not tracked to replacement** | QC, print and embroidery rejects were recut from extra plies, but ERP did not open a replacement-cut requirement. |
| **Sub-contract flows unclear** | Fabric or cut panels sent outside left no consistent control trail in the WIP flow. |

## Gap by stage

| # | Stage | As-is (before) | Gap | To-be (proposed) | Rules |
|---|---|---|---|---|---|
| 1 | Stock check & requisition | Manual requisition to store | No link between requisition and stock | Stock checked in ERP first, then requisition | (open) |
| 2 | Fabric issue | Issued without inspection gate | Unapproved or over-issued fabric | Issue only approved fabric, within stock | R01–R02 |
| 3 | Cut & lay plan | Lay recorded without fabric check | Lay weight could exceed fabric issued | Lay weight ≤ fabric issued; consumption within tolerance | R03–R04, R07 |
| 4 | Fabric transfer between jobs | Manual swap; issued under Job 2, cut for Job 1 | Job records ≠ actual cutting | ERP-only issue return + transfer entry; cut for the correct job | R32–R33 |
| 5 | Bundling & stickering | Bundles not reconciled to cut | Lost or duplicate bundles | Bundle qty = cut qty per size; unique bundle ID | R08–R09 |
| 6 | Cutting QC | QC qty entered freely | QC > bundle qty; rejects not replaced | Pass + reject ≤ bundle qty; reject opens a replacement cut | R05–R06, R10–R12 |
| 7 | Print / embroidery | Issue and output not checked | Output > input; input > cutting | Input ≤ cutting qty; output ≤ input | E01–E04 |
| 8 | Sewing input | Line input without readiness check | Input > cut qty; line without trims | Input ≤ cutting qty; line and trims ready first | R13–R14 |
| 9 | Inline QC & sewing output | Output not tied to QC | Output > input; alters double-counted | Output ≤ input; alter counts only after recheck | R15–R19 |
| 10 | Wash | Received even if not a wash order | Unplanned wash; hidden wash loss | Wash only if flagged; loss above tolerance needs approval | R20–R22 |
| 11 | Iron & finishing | Posted without source stage | Iron > sewing output | Iron ≤ source qty; finishing ≤ iron | R23–R25 |
| 12 | Final inspection | Lot released without AQL gate | Failed lots shipped | AQL pass releases; fail holds for 100% recheck | R26–R27 |
| 13 | Ex-factory delivery | Delivery not tied to AQL or order | Short or excess shipment unnoticed | Delivery ≤ AQL-passed qty and ≤ order + tolerance | R28–R29 |
| 14 | All stages | Back-dating and edits allowed | Numbers changed after use | Entries complete, in sequence, locked once used | R30–R31 |

## The design principle

> **Every stage may only receive what the previous stage has released, and may only release what it has received.**

This one rule, applied at every input and output, closes most of the gaps above.
