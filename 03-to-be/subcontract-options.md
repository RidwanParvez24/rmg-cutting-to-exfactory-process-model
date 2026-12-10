# Sub-contract options

The process model includes two sub-contract routes, each shown as an exclusive gateway ("if applicable").

| | Type 1: Fabric to sub-contractor | Type 2: Cut panels for sewing |
|---|---|---|
| **Where in the flow** | Part A, step 3, after fabric issue | Part C, step 13, after bundling |
| **What leaves the factory** | Finished fabric (instead of in-house cutting) | Cut panels, bundled by size and lot |
| **Who decides** | Planning Section with the Finish Fabric Store | Planning Section |
| **Allowed for** | Any order assigned to the sub-contractor | **Only orders without print or embroidery** |
| **ERP entry out** | Knit Finish Fabric Issue (to sub-contractor) | Cut panel issue to sub-contractor |
| **ERP entry back** | Standard Finishing entry on return | Standard Finishing entry on return |
| **Controls** | R01–R02: only approved fabric, within stock | Panels issued ≤ cutting qty; return ≤ issued |

## Why it matters

Without a modeled route, goods sent to a sub-contractor drop out of the WIP balance and come back as "new" quantity. Modeling both routes keeps sub-contracted work inside the same running totals as in-house work, so order-to-ship reconciles.

![Part A](../01-process-model/diagrams/part-a-stock-check-to-relaxation.png)
![Part C](../01-process-model/diagrams/part-c-stickering-qc-bundling-subcontract.png)
