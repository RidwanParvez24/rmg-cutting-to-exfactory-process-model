# UAT test cases

Each rule is tested by trying to **break** it. The test passes only if the ERP reacts as designed.

| ID | Rule | Test: try to… | Expected result | Result |
|---|---|---|---|---|
| UAT-01 | R01 | Post a fabric issue entry that breaks: *Fabric is received* | **Block**, message shown; route: Send back to inspection | ☐ Pass ☐ Fail |
| UAT-02 | R02 | Post a fabric issue entry that breaks: *Issue within stock* | **Block**, message shown; route: Receive more fabric first | ☐ Pass ☐ Fail |
| UAT-03 | R03 | Post a cut/lay plan entry that breaks: *Fabric is available in cutting* | **Block**, message shown; route: Raise a fabric issue note | ☐ Pass ☐ Fail |
| UAT-04 | R04 | Post a cut/lay plan entry that breaks: *Fabric consumption in tolerance* | **Block**, message shown; route: Extra fabric request | ☐ Pass ☐ Fail |
| UAT-05 | R05 | Post a cutting qc entry entry that breaks: *Lay plan is closed* | **Block**, message shown; route: Close the lay record | ☐ Pass ☐ Fail |
| UAT-06 | R06 | Post a cutting qc entry entry that breaks: *Cut not above plan* | **Block**, message shown; route: Amend the plan first | ☐ Pass ☐ Fail |
| UAT-07 | R07 | Post a cut/lay plan entry that breaks: *Lay weight within fabric issued to the job* | **Block**, message shown; route: Issue more fabric, or return/transfer fabric to the correct job first | ☐ Pass ☐ Fail |
| UAT-08 | R32 | Post a fabric issue return (proposed) entry that breaks: *ERP-only issue return within fabric issued and not yet laid* | **Block**, message shown; route: Correct the return quantity | ☐ Pass ☐ Fail |
| UAT-09 | R33 | Post a fabric transfer (proposed) entry that breaks: *Transfer within available stock* | **Block**, message shown; route: Return the fabric from Cutting first | ☐ Pass ☐ Fail |
| UAT-10 | R08 | Post a bundling entry that breaks: *Cut entry is posted* | **Block**, message shown; route: Post the cut entry | ☐ Pass ☐ Fail |
| UAT-11 | R09 | Post a bundling entry that breaks: *Bundles match the cut* | **Block**, message shown; route: Reprint or correct bundle tickets | ☐ Pass ☐ Fail |
| UAT-12 | R10 | Post a cutting qc entry that breaks: *Bundle exists and is unchecked* | **Block**, message shown; route: Create or find the bundle | ☐ Pass ☐ Fail |
| UAT-13 | R11 | Post a cutting qc entry that breaks: *QC within bundle qty* | **Block**, message shown; route: Correct the QC entry | ☐ Pass ☐ Fail |
| UAT-14 | R12 | Post a cutting qc entry that breaks: *Rejects are replaced* | **Block**, message shown; route: Replacement cut and lay plan | ☐ Pass ☐ Fail |
| UAT-15 | E01 | Post a print input entry that breaks: *Print input within cutting quantity* | **Block**, message shown; route: [add exception route] | ☐ Pass ☐ Fail |
| UAT-16 | E02 | Post a print output entry that breaks: *Print output within print input* | **Block**, message shown; route: [add exception route] | ☐ Pass ☐ Fail |
| UAT-17 | E03 | Post a embroidery input entry that breaks: *Embroidery input within cutting quantity* | **Block**, message shown; route: [add exception route] | ☐ Pass ☐ Fail |
| UAT-18 | E04 | Post a embroidery output entry that breaks: *Embroidery output within embroidery input* | **Block**, message shown; route: [add exception route] | ☐ Pass ☐ Fail |
| UAT-19 | R13 | Post a sewing input entry that breaks: *Line and trims are ready* | **Hold**, message shown; route: Issue trims or assign the line | ☐ Pass ☐ Fail |
| UAT-20 | R14 | Post a sewing input entry that breaks: *Input within cutting quantity* | **Block**, message shown; route: Complete the cutting entry first | ☐ Pass ☐ Fail |
| UAT-21 | R15 | Post a inline qc entry that breaks: *Sewing input is posted* | **Block**, message shown; route: Post sewing input | ☐ Pass ☐ Fail |
| UAT-22 | R16 | Post a inline qc entry that breaks: *Checked within input* | **Block**, message shown; route: Correct the QC entry | ☐ Pass ☐ Fail |
| UAT-23 | R17 | Post a inline qc entry that breaks: *Rejects are replaced* | **Block**, message shown; route: Replacement cut and lay plan | ☐ Pass ☐ Fail |
| UAT-24 | R18 | Post a sewing output entry that breaks: *QC pass is posted* | **Block**, message shown; route: Post inline QC first | ☐ Pass ☐ Fail |
| UAT-25 | R19 | Post a sewing output entry that breaks: *Output within sewing input* | **Block**, message shown; route: Correct the output entry | ☐ Pass ☐ Fail |
| UAT-26 | R20 | Post a wash receive entry that breaks: *Order needs wash* | **Block**, message shown; route: Update pre-cost if wash was added | ☐ Pass ☐ Fail |
| UAT-27 | R21 | Post a wash receive entry that breaks: *Receive within sewing output* | **Block**, message shown; route: Post sewing output first | ☐ Pass ☐ Fail |
| UAT-28 | R22 | Post a wash delivery entry that breaks: *Delivery within receive* | **Needs approval**, message shown; route: Record loss or reject | ☐ Pass ☐ Fail |
| UAT-29 | R23 | Post a iron entry that breaks: *Source is posted* | **Block**, message shown; route: Post the earlier stage | ☐ Pass ☐ Fail |
| UAT-30 | R24 | Post a iron entry that breaks: *Iron within source qty* | **Block**, message shown; route: Correct the iron entry | ☐ Pass ☐ Fail |
| UAT-31 | R25 | Post a finishing entry that breaks: *Finishing within iron* | **Block**, message shown; route: Correct the finishing entry | ☐ Pass ☐ Fail |
| UAT-32 | R26 | Post a final aql entry that breaks: *Finishing is posted* | **Block**, message shown; route: Post finishing first | ☐ Pass ☐ Fail |
| UAT-33 | R27 | Post a final aql entry that breaks: *AQL result decides release* | **Hold**, message shown; route: 100% recheck and re-inspection | ☐ Pass ☐ Fail |
| UAT-34 | R28 | Post a delivery entry that breaks: *Lot has passed AQL* | **Block**, message shown; route: Complete final inspection | ☐ Pass ☐ Fail |
| UAT-35 | R29 | Post a delivery entry that breaks: *Delivery within AQL pass and order* | **Needs approval**, message shown; route: Short or excess shipment note | ☐ Pass ☐ Fail |
| UAT-36 | R30 | Post a all stages entry that breaks: *Every entry is complete and in sequence* | **Block**, message shown; route: Reopen the day with approval | ☐ Pass ☐ Fail |
| UAT-37 | R31 | Post a all stages entry that breaks: *No change once used downstream* | **Block**, message shown; route: Reverse the later entries first | ☐ Pass ☐ Fail |

**Positive tests:** for each stage, also post a valid entry and confirm it saves and that the next stage's balance updates.
