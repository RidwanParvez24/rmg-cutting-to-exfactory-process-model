# Process model overview

Modeled in **SAP Signavio** (BPMN 2.0). Each part below is one swimlane diagram.

## End-to-end flow

```mermaid
flowchart LR
    A[A · Stock check<br/>fabric issue<br/>relaxation] --> B[B · Marker<br/>lay & cutting]
    B --> C[C · Stickering<br/>cutting QC<br/>bundling]
    A -. Sub-contract Type 1<br/>fabric out .-> SC1((Sub-contractor))
    C -. Sub-contract Type 2<br/>panels out .-> SC2((Sub-contractor))
    C --> G1{Print or<br/>embroidery?}
    G1 -- Yes --> D[D · Embellishment<br/>print → embroidery]
    G1 -- No --> E
    D --> E[E · Sewing input<br/>sewing · wash]
    E --> F[F · Iron · finishing<br/>AQL · ex-factory]
    SC1 -. return .-> F
    SC2 -. return .-> F
    B -. fabric short .-> T[Proposed:<br/>fabric transfer<br/>between jobs]
    T --> B
```

## Notation

| Symbol | Meaning |
|---|---|
| Swimlane | One responsible section (14 in total) |
| Box with person icon | Manual task, no ERP entry |
| Box with computer icon | ERP task; yellow tag = ERP page and rule numbers |
| Diamond with ✕ | Exclusive gateway for "if applicable" steps |
| Thin / double / thick circle | Start / link to next part / end |

## Diagrams

| Part | Diagram |
|---|---|
| A · Stock check to fabric relaxation | [view](diagrams/part-a-stock-check-to-relaxation.png) |
| B · Marker, lay and cutting | [view](diagrams/part-b-marker-lay-cutting.png) |
| Proposed · Fabric transfer between jobs | [view](diagrams/proposed-fabric-transfer-between-jobs.png) |
| C · Stickering, QC, bundling, sub-contract | [view](diagrams/part-c-stickering-qc-bundling-subcontract.png) |
| D · Embellishment | [view](diagrams/part-d-embellishment.png) |
| E · Input, sewing and wash | [view](diagrams/part-e-input-sewing-wash.png) |
| F · Iron, finishing and delivery | [view](diagrams/part-f-iron-finishing-delivery.png) |

## Responsible sections (swimlanes)

Planning · Cutting · Finish Fabric Store · CAD · QC · Print · Embroidery · Input · Sewing · Wash · Iron · Finishing · Finishing Inspection · Delivery
