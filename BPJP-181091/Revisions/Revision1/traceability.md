# Traceability – BPJP-181091 Car Service Center Management

- Revision: Revision1
- Requirement documents: BRD – Car Service Center Management (BPJP-181091).md
- Requirements: `main` @ `429aad1a08243f3d443601e7a02195bd6154b203`
- Blueprint captured: 2026-12-08 (Summary, Workflow details and Data & Integrations pages)

## Requirements
| Group | ID | Requirement | Blueprint element | Status | Note |
|---|---|---|---|---|---|
| Business objectives | BO-1 | No re-keying of manufacturer data | Fetch Manufacturer Data; Vehicle and Customer external objects; resources Vehicle, Customer, Service History | Partial | Service History resource added (F-10); steps not yet bound to the resources (G-3, US-3). |
| Business objectives | BO-2 | No invoice while a repair is open | Wait For Repairs; Confirm Complete Repairs rule | Covered | – |
| Business objectives | BO-3 | Real-time visibility of overdue vehicles | Detect Service Risk; Escalate Overdue Work; Overdue monitoring indicator; "Overdue Vehicles by SLA Status" report | Partial | Report added (F-08); case-level SLAs still to build (F-03, US-2). |
| Business objectives | BO-4 | Full service history returned to the manufacturer | Post Service Record to Manufacturer; Confirm Manufacturer Sync; Service Record resource | Covered | Failure path added (F-01); retry is build work (US-4). |
| Case model | CM-1 | Repair Order created per damaged part | Create Repair Order step; Repair Order child case | Covered | Damaged parts are typed Repair Part references (F-14). |
| Case model | CM-2 | Repair Order carries Vehicle and Customer | Repair Order fields Vehicle and Customer; Receive Repair Details | Covered | – |
| Case model | CM-3 | Billing details rolled up to the parent | Repair Charge (embedded, 22 fields); Send Billing Details; Collect Repair Charges | Covered | – |
| Case model | CM-4 | Parent waits for all repairs | Wait For Repairs | Covered | – |
| Case model | CM-5 | Vehicle and Customer captured at creation | Car Service creation fields | Partial | No field is mandatory (G-10); deferred to App Studio (F-05, US-1). |
| Car Service steps | CS-01 | Capture Customer Complaints | Capture Customer Complaints, routed to Current User | Covered | – |
| Car Service steps | CS-02 | Fetch Manufacturer Data | Fetch Manufacturer Data | Partial | Resource link only in the description (G-3, US-3). |
| Car Service steps | CS-03 … CS-25 | Car Service steps 3 to 25 | Matching steps, stages and order | Covered | CS-17 … CS-23 fixed by F-02 (Quality Verification stage); actors fixed by F-06. |
| Car Service steps | CS-26 | Post Service Record to Manufacturer | Post Service Record to Manufacturer; Confirm Manufacturer Sync | Partial | Failure path added (F-01); resource not yet bound (G-3, US-3, US-4). |
| Car Service steps | CS-27 … CS-31 | Car Service steps 27 to 31 | Matching steps in Service Exceptions | Covered | Actors fixed by F-06. |
| Repair Order steps | RO-01 … RO-02 | Repair Order steps 1 to 2 | Matching steps | Covered | RO-01 actor fixed by F-06. |
| Repair Order steps | RO-03 | Set Repair SLA | Perform Repair Work step SLA | Partial | Step SLA only; case-level SLA to build (F-03, US-2). |
| Repair Order steps | RO-04 … RO-27 | Repair Order steps 4 to 27 | Matching steps, both processes under Repair Execution, both alternate stages | Covered | RO-21 and RO-26 actors fixed by F-06. |
| Business rules | BR-01 … BR-11 | Business rules 1 to 11 | Named business rules on the right case type | Covered | – |
| Service levels | SL-1 | Goals, deadlines and 4-hour reminders | Step SLAs on Perform Repair Work, Conduct Road Test, Arrange Pickup Delivery | Partial | Case-level SLAs and the 4-hour reminder not configured (G-4, F-03, US-2). |
| Service levels | SL-2 | Escalation at the deadline | Deadline actions on three steps | Partial | No persona notification; child deadline overlaps the parent (G-5, G-6, F-09, US-2). |
| Notifications | Notifications (10) | Ten customer and staff notifications | A Send notification step for each | Covered | – |
| Integration | INT-1 | Vehicle and Customer from the manufacturer | Vehicle and Customer external; other objects local | Covered | – |
| Integration | INT-2 | Manufacturer sync status and failure handling | Manufacturer synchronization status field; Confirm Manufacturer Sync | Partial | Retry and Change Stage are build work (F-01, US-4). |
| Integration | INT-3 | Manufacturer reference data | Manufacturer data object; Car Service › Manufacturer reference | Covered | Typed reference since F-12. |
| Integration | Channels | DX API and Desktop | Channels | Covered | – |
| Integration | OIDC | Single sign-on | Identity settings | Covered | – |
| Data | Car Service fields | 27 fields plus standard | Car Service case data model | Covered | – |
| Data | Repair Order fields | 25 fields plus standard | Repair Order case data model | Covered | – |
| Data | Data objects (8) | Eight data objects | Data & Integrations › Application Data | Covered | – |
| Data | Embedded types (6) | Customer Complaint, Vehicle Inspection, Service History, Service Charge, Repair Charge, Road Test Result | Embedded data with 16, 17, 13, 10, 22 and 11 fields | Covered | G-7 does not apply (F-04 withdrawn). |
| Data | Customer fields | Customer holds service-centre data only | Customer data object (19 fields) | Covered | Retail fields removed (F-11, was G-9). |
| Reporting | RP-1 … RP-6 | Reports 1 to 6 | Reports in the Blueprint workflow details | Covered | – |

## Blueprint elements with no requirement
| Element | Note |
|---|---|
| Application Control Agent persona | Blueprint default; kept, to be confirmed with the business (F-13, US-5). |
| Summarize Findings (AI agent step, RO-08) | Listed in the BRD, but no business requirement asks for it (F-13, US-5). |

## Coverage summary
| Status | Count |
|---|---|
| Covered | 88 |
| Partial | 9 |
| Missing | 0 |
| Conflicting | 0 |
| Total | 97 |
