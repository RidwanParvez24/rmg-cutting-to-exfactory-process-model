# ERP validation rules

Every quantity check runs on **running totals per order, color and size**, not on daily totals.

- **Block**: ERP refuses the entry.
- **Hold**: the entry is parked until the condition is met.
- **Needs approval**: a named role must approve.

| Rule | Stage | When | Check | ERP logic | If it fails | Override by | Exception route |
|---|---|---|---|---|---|---|---|
| R01 | Fabric issue | Start | Fabric is received | Fabric inspection status = approved for the roll or batch | Block | None | Send back to inspection |
| R02 | Fabric issue | Finish | Issue within stock | Sum issued <= sum received for the order | Block | None | Receive more fabric first |
| R03 | Cut/lay plan | Start | Fabric is available in cutting | Sum issued to cutting > sum already planned | Block | None | Raise a fabric issue note |
| R04 | Cut/lay plan | Finish | Fabric consumption in tolerance | Planned qty x standard consumption <= issued fabric + consumption tolerance | Block | None | Extra fabric request |
| R05 | Cutting QC entry | Start | Lay plan is closed | Lay plan status = posted and closed | Block | None | Close the lay record |
| R06 | Cutting QC entry | Finish | Cut not above plan | Sum cut qty <= sum planned qty by size | Block | None | Amend the plan first |
| R07 | Cut/lay plan | Finish | Lay weight within fabric issued to the job | Every lay entry: sum lay weight in Cut and Lay Plan Entry <= sum Knit Finish Fabric Issue for the same job and color (applies to all jobs, not only transfers) | Block | None | Issue more fabric, or return/transfer fabric to the correct job first |
| R32 | Fabric issue return (proposed) | Finish | ERP-only issue return within fabric issued and not yet laid | Return qty <= fabric issued to the job minus lay weight already entered; recorded in ERP only, fabric stays in Cutting | Block | None | Correct the return quantity |
| R33 | Fabric transfer (proposed) | Finish | Transfer within available stock | Transfer qty <= Job 2 stock in the Finish Fabric Store (received + returned − issued); transfer is recorded on Finish Fabric Transfer Entry | Block | [add approver] | Return the fabric from Cutting first |
| R08 | Bundling | Start | Cut entry is posted | Cut entry status = posted | Block | None | Post the cut entry |
| R09 | Bundling | Finish | Bundles match the cut | Sum bundle qty = sum cut qty per size; bundle ID is unique | Block | None | Reprint or correct bundle tickets |
| R10 | Cutting QC | Start | Bundle exists and is unchecked | Bundle ID found; not already checked | Block | None | Create or find the bundle |
| R11 | Cutting QC | Finish | QC within bundle qty | Pass + reject <= bundle qty | Block | None | Correct the QC entry |
| R12 | Cutting QC | Finish | Rejects are replaced | Each reject qty creates a replacement cut requirement; cut balance reopens | Block | None | Replacement cut and lay plan |
| E01 | Print input | Finish | Print input within cutting quantity | Sum issued to Print <= sum cutting quantity per order, color and size | Block | None | [add exception route] |
| E02 | Print output | Finish | Print output within print input | Sum print output <= sum print input per order, color and size | Block | None | [add exception route] |
| E03 | Embroidery input | Finish | Embroidery input within cutting quantity | Sum issued to Embroidery <= sum cutting quantity per order, color and size | Block | None | [add exception route] |
| E04 | Embroidery output | Finish | Embroidery output within embroidery input | Sum embroidery output <= sum embroidery input per order, color and size | Block | None | [add exception route] |
| R13 | Sewing input | Start | Line and trims are ready | Line assigned to style; trims and accessories issued | Hold | Sewing manager | Issue trims or assign the line |
| R14 | Sewing input | Finish | Input within cutting quantity | Sum input <= sum cutting quantity per order, color and size | Block | None | Complete the cutting entry first |
| R15 | Inline QC | Start | Sewing input is posted | Sewing input posted for the bundle | Block | None | Post sewing input |
| R16 | Inline QC | Finish | Checked within input | Sum checked <= sum sewing input; alter returns to the line and counts as pass only after recheck | Block | None | Correct the QC entry |
| R17 | Inline QC | Finish | Rejects are replaced | Each reject qty creates a replacement cut requirement | Block | None | Replacement cut and lay plan |
| R18 | Sewing output | Start | QC pass is posted | Inline QC pass qty > sum already output | Block | None | Post inline QC first |
| R19 | Sewing output | Finish | Output within sewing input | Sum output <= sum sewing input per order, color and size | Block | None | Correct the output entry |
| R20 | Wash receive | Start | Order needs wash | Wash flag = yes in pre-cost | Block | None | Update pre-cost if wash was added |
| R21 | Wash receive | Finish | Receive within sewing output | Sum wash receive <= sum sewing output | Block | None | Post sewing output first |
| R22 | Wash delivery | Finish | Delivery within receive | Sum wash delivery <= sum wash receive; loss above tolerance needs approval | Needs approval | Merchandiser | Record loss or reject |
| R23 | Iron | Start | Source is posted | Sewing output posted; wash delivery posted if wash flag = yes | Block | None | Post the earlier stage |
| R24 | Iron | Finish | Iron within source qty | Sum iron <= sum sewing output (or wash delivery if flagged) | Block | None | Correct the iron entry |
| R25 | Finishing | Finish | Finishing within iron | Sum finishing <= sum iron | Block | None | Correct the finishing entry |
| R26 | Final AQL | Start | Finishing is posted | Lot qty <= finishing qty not yet inspected | Block | None | Post finishing first |
| R27 | Final AQL | Finish | AQL result decides release | Pass releases the lot; fail sets lot status = hold until 100% recheck passes | Hold | Quality manager | 100% recheck and re-inspection |
| R28 | Delivery | Start | Lot has passed AQL | Lot AQL status = pass | Block | None | Complete final inspection |
| R29 | Delivery | Finish | Delivery within AQL pass and order | Sum delivery <= sum AQL-passed qty, and <= order qty + shipment tolerance | Needs approval | Merchandiser | Short or excess shipment note |
| R30 | All stages | Finish | Every entry is complete and in sequence | Entry has order, color, size and date; a stage cannot post before the stage before it; no back-dating after day close | Block | ERP admin | Reopen the day with approval |
| R31 | All stages | Finish | No change once used downstream | Edit or delete is blocked if a later stage has already used the qty | Block | ERP admin | Reverse the later entries first |


> Items shown as `[add …]` are still open with the process owner. See [open items](../06-open-items.md).
