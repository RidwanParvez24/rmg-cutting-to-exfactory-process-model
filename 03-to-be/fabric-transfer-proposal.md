# Proposed: fabric transfer between jobs

## Present practice
When **Job 1** (earlier TOD) is short of fabric and **Job 2** fabric is in the store:
1. The store issues the fabric in ERP **under Job 2**.
2. Cutting cuts it **for Job 1** (manual adjustment).
3. When Job 1 fabric arrives, it is issued under Job 1 and cut for Job 2.

ERP never checks lay weight against fabric issued, so **job records do not match actual cutting**. Consumption, leftover and closing figures are wrong for both jobs.

## Proposed process

| Step | Who | Action | ERP page | Rule |
|---|---|---|---|---|
| P1 | Finish Fabric Store | Confirm Job 1 shortage, Job 2 stock and TOD priority | (manual) | |
| P2 | Cutting | If Job 2 fabric is already in Cutting, record an **issue return in ERP only**. The fabric stays where it is. | Finish Fabric Issue Return | R32 |
| P3 | Finish Fabric Store | Transfer the fabric from Job 2 to Job 1 | Finish Fabric Transfer Entry | R33 |
| P4 | Finish Fabric Store | Issue the fabric to Cutting **under Job 1** | Knit Finish Fabric Issue | R01–R02 |
| P5 | Cutting | Lay and cut for Job 1 only; lay weight ≤ fabric issued to Job 1 | Cut and Lay Plan Entry | R03–R04, R07 |
| P6 | Finish Fabric Store | When Job 2 fabric arrives, issue it under Job 2 as normal | Knit Finish Fabric Issue | R01–R02 |

**Result:** every kilogram is recorded against the job it was cut for, and rule R07 stops any lay that uses more fabric than the job was issued.

![Proposed fabric transfer](../01-process-model/diagrams/proposed-fabric-transfer-between-jobs.png)
