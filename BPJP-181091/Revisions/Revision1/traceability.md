# Traceability – BPJP-181091 Car Service Center Management

- Requirements: `BRD – Car Service Center Management (BPJP-181091).md`
- Requirements branch: `main` @ `429aad1a08243f3d443601e7a02195bd6154b203`
- Blueprint captured: 2026-12-08 (Summary and Data & Integrations pages)

Status key: **Covered** · **Partial** · **Missing** · **Conflicting**

## Business objectives
| ID | Requirement | Blueprint element | Status |
|---|---|---|---|
| BO-1 | No re-keying of manufacturer data | Fetch Manufacturer Data; Vehicle and Customer external objects; integration resources Vehicle and Customer | Partial: the step is not bound to a resource (G-3); the Service History fetch has no resource |
| BO-2 | No invoice while a repair is open | Wait For Repairs; Confirm Complete Repairs (rule) | Covered |
| BO-3 | Real-time visibility of overdue vehicles | Detect Service Risk; Escalate Overdue Work; Overdue monitoring indicator | Partial: no SLA rules (G-4); overdue report added |
| BO-4 | Full service history returned to the manufacturer | Post Service Record to Manufacturer; Service Record resource | Covered: Confirm Manufacturer Sync decision routes a failure to Service Exceptions |

## Case model
| ID | Blueprint element | Status |
|---|---|---|
| CM-1 | Create Repair Order step; Repair Order child | Covered |
| CM-2 | Repair Order has Vehicle and Customer fields; Receive Repair Details | Covered |
| CM-3 | Billing details (Repair Charge); Send Billing Details; Collect Repair Charges | Covered: Repair Charge is embedded data with 22 fields, including Net repair charge and Billing transmission status |
| CM-4 | Wait For Repairs | Covered |
| CM-5 | Car Service creation fields | Partial: no field is mandatory (G-10) |

## Car Service steps CS-01 … CS-31
All 31 steps are in the Blueprint with the stage and order the BRD gives. Exceptions:
| ID | Status | Note |
|---|---|---|
| CS-02 | Partial | Resource link exists only in the description (G-3) |
| CS-17 … CS-23 | Covered | Fixed (F-02): the road test now runs in the new Quality Verification stage, before Billing Fulfillment |
| CS-26 | Partial | Sync failure path added (F-01: Confirm Manufacturer Sync step and rule); resource still not bound (G-3) |
| CS-01 … CS-31, RO-01 … RO-27 (actors) | Covered | Every human step is routed to the BRD actor persona (F-06 fixed; change-log rows 9–16) |

## Repair Order steps RO-01 … RO-27
All 27 steps are present, including the two processes under Repair Execution and both alternate stages. RO-03 (Set Repair SLA) is Partial: there is no SLA configuration (G-4).

## Business rules BR-01 … BR-11
All 11 are present as named business rules on the right case type. Covered.

## Service levels (SL-1, SL-2) and notifications
| ID | Status | Note |
|---|---|---|
| SL-1 | Partial | Step SLAs set on Perform Repair Work (1d/2d) and on Conduct Road Test and Arrange Pickup Delivery (4h/8h). Case-level SLAs and the 4-hour reminder are still not configured (G-4) |
| SL-2 | Missing | No action at deadline (G-5); child deadline vs parent (G-6) |
| Notifications (10) | Covered | Each has a Send notification step |

## Integration, channels, identity
| ID | Status |
|---|---|
| INT-1 | Covered: Vehicle and Customer are external, the rest are local |
| INT-2 | Partial: sync status field exists; no failure path (G-2) |
| INT-3 | Covered: Manufacturer object fields |
| Channels (DX API, Desktop) | Covered |
| OIDC | Covered |

## Data requirements
| Item | Status |
|---|---|
| Car Service fields (27 + standard) | Covered |
| Repair Order fields (25 + standard) | Covered |
| 8 data objects | Covered |
| Customer Complaint, Vehicle Inspection, Service History, Service Charge, Repair Charge, Road Test Result | Covered: embedded data with 16, 17, 13, 10, 22 and 11 fields (checked in the Edit Field dialogs; G-7 does not apply) |
| Customer retail fields | Resolved: removed (F-11) |

## Reporting RP-1 … RP-6
The reports in the BRD are described from the Blueprint workflow details. RP-1 to RP-6 are Covered. The overdue report for BO-3 was Missing (G-8). Fixed: "Overdue Vehicles by SLA Status" was added.

## Blueprint elements with no requirement
| Element | Note |
|---|---|
| Application Control Agent persona | Blueprint default; not in the problem statement |
| Summarize Findings (AI agent step, RO-08) | Listed in the BRD but no business requirement asks for it |
| Retail fields on Customer (Average Order Value, Cart Abandonment Rate, Preferred Product Brands) | Removed (F-11) |
| Car Service field "Manufacturer" typed as Text while a Manufacturer data object exists | Duplicate or ambiguous |

## Coverage summary
| Status | Count (requirement groups) |
|---|---|
| Covered | 64 (CS 26, RO 26, BR 11, CM 1 … rolled up) |
| Partial | 12 |
| Missing | 4 |
| Conflicting | 1 (G-9) |





_Round 3 (2026-12-08):_ BO-1 service history is now backed by an inbound **Service History** resource on Manufacturer Vehicle Service System (F-10). Manufacturer is a typed reference (F-12). Damaged parts and service tasks on the embedded types are typed references to Repair Part and Service Task (F-14).

