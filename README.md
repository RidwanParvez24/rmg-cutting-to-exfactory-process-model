# 37 ERP controls that stop quantity leakage from cutting to ex-factory

### Process modeling and ERP validation design for a knit garment factory, from fabric issue to shipment

**Insight Edge Analytics** · Ridwan Parvez, Business Analyst · Data Analyst
*Modeled in SAP Signavio (BPMN 2.0) · Implemented in the factory ERP*

![Part E: input, sewing and wash](01-process-model/diagrams/part-e-input-sewing-wash.png)

---

## 1. The result

| | |
|---|---|
| **24 process steps** | modeled end to end, from fabric stock check to ex-factory delivery |
| **14 sections** | each with its own swimlane and clear ownership |
| **7 BPMN diagrams** | 6 process parts plus 1 proposed redesign |
| **37 validation rules** | at every input and output, so no section can post more than it received |
| **2 sub-contract routes** | modeled, so outside work stays inside the WIP balance |
| **1 redesign** | of job-to-job fabric transfer, so job records match actual cutting |

---

## 2. Context

A **vertically integrated knit garment (RMG) manufacturer**. Goods move through 14 sections: Planning, Cutting, Finish Fabric Store, CAD, QC, Print, Embroidery, Input, Sewing, Wash, Iron, Finishing, Finishing Inspection and Delivery. Some orders also go to sub-contractors for cutting or sewing.

Each section records its own work in the ERP or on paper.

*Client name, buyers and quantities are kept confidential.*

---

## 3. The problem

In the process owner's words:

> *"Sewing says it received more than cutting ever cut. Nobody can tell which number is right."*

> *"We issue fabric under one job and cut it for another. At closing, the job records make no sense."*

What we found on the floor:
- **Many steps were manual only:** requisition, inspection, relaxation, lay sheet, bundling, embellishment QC and recut left no ERP record.
- **No validation between input and output:** any section could post any quantity, even more output than input.
- **No sequence control:** later stages could be posted first, and entries could be changed after the next stage had used them.
- **Fabric not linked to cutting:** lay weight was never checked against fabric issued.
- **Sub-contracted goods** dropped out of the WIP balance and came back as "new" quantity.

---

## 4. My approach

| Step | What I did |
|---|---|
| **1. Process walk-throughs** | Walked the floor with each section from fabric store to delivery and recorded every physical hand-over. |
| **2. As-is process mapping** | Modeled the current flow in **SAP Signavio (BPMN 2.0)** with 14 swimlanes, marking every task as manual or ERP. |
| **3. Gap analysis** | Compared each stage's input and output with what the ERP recorded and checked. Found missing records, missing checks and broken sequences. → [gap analysis](02-analysis/gap-analysis.md) |
| **4. Requirements & rules** | Turned every gap into a testable rule: stage, check, ERP logic, fail action, override and exception route. |
| **5. To-be design** | Redesigned the flow with ERP gates at each hand-over, the sub-contract routes, and the job-to-job fabric transfer. |
| **6. ERP implementation** | Mapped each BPMN task to an ERP page, section, start gate and quantity limit, and handed this over to the ERP team. |
| **7. UAT** | Wrote one negative test per rule: try to break it, and expect the ERP to block. |

---

## 5. The solution

**A complete BPMN model** in 6 parts, with links between them:

| Part | Scope |
|---|---|
| A | Stock check, fabric issue, sub-contract Type 1, inspection, relaxation |
| B | Marker, lay & spreading, cutting |
| C | Numbering, cutting QC, bundling, input lane, sub-contract Type 2 |
| D | Embellishment: print → embroidery, recipe, QC and recut |
| E | Sewing input, sewing, wash |
| F | Iron, finishing, final inspection, ex-factory delivery |

→ [Process overview with all diagrams](01-process-model/overview.md)

**One design principle, applied everywhere:**
> Every stage may only receive what the previous stage released, and may only release what it received.

**37 ERP validation rules** turn that principle into checks. All quantity checks run on running totals per order, color and size. For example:

| Rule | Check |
|---|---|
| R07 | Lay weight ≤ fabric issued to the job |
| R09 | Bundle qty = cut qty per size; bundle ID unique |
| E01–E04 | Print and embroidery input ≤ cutting qty; output ≤ input |
| R14 | Sewing input ≤ cutting qty |
| R19 | Sewing output ≤ sewing input |
| R22 | Wash loss above tolerance needs merchandiser approval |
| R27 | Failed AQL puts the lot on hold until 100% recheck |
| R29 | Delivery ≤ AQL-passed qty and ≤ order qty + tolerance |
| R30–R31 | Entries complete, in sequence, locked once used downstream |

→ [All 37 rules](04-erp-implementation/validation-rules.md) · [Process-to-ERP mapping](04-erp-implementation/process-erp-mapping.md)

**Sub-contract options:** fabric out (Type 1) or cut panels out for sewing (Type 2, only for orders without embellishment). Both return through the standard finishing entry. → [details](03-to-be/subcontract-options.md)

**Fabric transfer redesign:** ERP-only issue return plus a transfer entry, so fabric is always cut under the job it is recorded against. → [proposal](03-to-be/fabric-transfer-proposal.md)

![Proposed fabric transfer between jobs](01-process-model/diagrams/proposed-fabric-transfer-between-jobs.png)

---

## 6. Results

- **Every input and output is now checked.** 37 rules cover all hand-overs from fabric issue to delivery.
- **No section can post more than it received.** Over-posting is blocked at entry, not found at closing.
- **Rejects are traced:** every QC, print or embroidery reject opens a replacement cut requirement.
- **Fabric is tied to the job:** lay weight can never exceed fabric issued.
- **Sub-contracted goods stay in the WIP balance.**
- **Sequence is enforced:** no back-dating and no edits after downstream use.

> *Add measured before/after figures here once available, for example the number of quantity mismatches at order closing, or the closing time per order.*

---

## 7. Lesson

> **Model the physical flow first, then make the ERP refuse anything the floor cannot physically do.**

Most ERP data problems are not data problems. They are hand-overs nobody defined. Once each hand-over has an owner, a gate and a quantity limit, the numbers start to agree on their own.

---

## 8. Free 30-minute process review

**Do your sections' numbers disagree with each other? Does order closing take days of reconciling?**

Book a **free 30-minute process review**. I'll walk through one of your flows with you and show where quantities leak and which controls would stop it.

**Insight Edge Analytics**
*I analyse your business, then build the solution, proven with data.*
Ridwan Parvez · Business Analyst · Data Analyst
**[Add your email / WhatsApp / LinkedIn / booking link here]**

---

## Repo contents

```
├── README.md                          ← this case study
├── 01-process-model/
│   ├── overview.md                    ← end-to-end flow (Mermaid), notation, swimlanes
│   └── diagrams/                      ← 7 BPMN diagrams from SAP Signavio
├── 02-analysis/gap-analysis.md        ← as-is vs to-be by stage
├── 03-to-be/
│   ├── fabric-transfer-proposal.md
│   └── subcontract-options.md
├── 04-erp-implementation/
│   ├── process-erp-mapping.md         ← BPMN task → ERP page → section → gate → limit
│   └── validation-rules.md            ← all 37 rules
├── 05-uat/test-cases.md               ← one negative test per rule
└── 06-open-items.md                   ← items still open with the process owner
```

Related project: [Order Closing Statement for RMG](https://github.com/RidwanParvez24/order-closing-statement-rmg). The closing report measures the results that this process model controls.
