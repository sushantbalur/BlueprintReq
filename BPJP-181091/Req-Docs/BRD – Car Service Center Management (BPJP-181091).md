# BRD – Car Service Center Management

Dec 7, 2026 · @Sushant Balur

Reverse-engineered from Pega Blueprint BPJP-181091 (Toyota Motor Corp., Japan). The application manages a car service visit end to end with exactly two case types: Car Service (parent) and Repair Order (child, one per damaged part).

## 1. Business context

| Item | Value |
| --- | --- |
| Source | Pega Blueprint BPJP-181091, "Car Service Center Management" |
| Organization | Toyota Motor Corp. |
| Location / region | Japan / JP |
| Industry | Consumer Services – Retail |
| Language | English |
| Identity | OpenID Connect (OIDC) |

**Problem.** A multi-bay service center runs on paper job cards, phone calls and spreadsheets. Representatives re-key vehicle and owner data that already exists in the manufacturer's system. Repairs are tracked apart from the main service, so invoices are raised before repairs finish or miss repair charges. Supervisors cannot see overdue vehicles, and service history rarely reaches the manufacturer.

**Business objectives**

- BO-1: No re-keying of manufacturer data (vehicle, owner, service history fetched by VIN).
- BO-2: No invoice raised while any repair is open.
- BO-3: Full, real-time visibility of overdue vehicles for supervisors.
- BO-4: Complete service history returned to the manufacturer for every visit.

**In scope:** intake and complaints, inspection, routine service tasks (oil change, greasing, washing, feature add-ons), per-part repair orders, consolidated invoicing, billing and payment, road test, pickup or delivery, manufacturer data fetch and write-back, SLA monitoring and escalation.

**Out of scope:** any case type other than Car Service and Repair Order.

## 2. Personas

| Persona | Responsibilities | Case type |
| --- | --- | --- |
| Service Representative | Receives vehicles, records complaints, retrieves manufacturer data, inspects, performs routine service tasks, prepares invoices, coordinates payment and pickup or delivery | Car Service |
| Technician | Diagnoses and repairs the damaged part, records parts and labour, confirms repair completion | Repair Order |
| Service Center Supervisor | Monitors service and repair cases, reviews overdue vehicles, manages escalations, receives recurring status notifications after goals are exceeded | Both |
| Customer | Owns or is authorized to collect the vehicle; reports concerns, reviews completed work, completes payment and pickup or delivery | Both (external) |
| Application Control Agent | Always-on autonomous agent across the application; interprets requests and orchestrates work (Blueprint default) | Both |

## 3. Case model

| Case type | Role | Instances | Purpose |
| --- | --- | --- | --- |
| Car Service | Top-level parent | One per service visit | Intake through invoicing, payment, road test, release and manufacturer write-back |
| Repair Order | Child of Car Service (only child type) | One per damaged part, created at run time | Diagnosis, parts, labour, repair cost and billing details for one part |

- CM-1: Car Service creates one Repair Order per damaged part identified at inspection (step "Create Repair Order").
- CM-2: Each Repair Order receives the parent's Vehicle and Customer for correlation.
- CM-3: Each Repair Order returns its billing details (Repair Charge) to the parent on resolution; the parent rolls them into Repair charges and Total repair amount.
- CM-4: The parent waits until every Repair Order is resolved before invoicing (step "Wait For Repairs").
- CM-5: Car Service creation fields (none mandatory): Car service name, Vehicle, Customer, Contact, Customer complaints, Vehicle inspection, Service tasks, Vehicle release method, Pickup or delivery date.

## 4. Functional requirements – Car Service

Six primary stages run in order; Service Exceptions is an alternate stage. Service Resolution waits for a user action. Actor column is inferred from persona descriptions (see section 11).

| ID | Stage | Step | Type | Requirement | Actor |
| --- | --- | --- | --- | --- | --- |
| CS-01 | Vehicle Intake | Capture Customer Complaints | Collect information | Record each reported complaint (multiple) | Service Rep |
| CS-02 | Vehicle Intake | Fetch Manufacturer Data | Automation | Fetch vehicle, owner and previous service history by VIN over REST | System |
| CS-03 | Vehicle Intake | Correlate Vehicle Record | Decision | Match fetched data to the case and confirm completeness (BR-01) | System |
| CS-04 | Vehicle Intake | Acknowledge Service | Send notification | Confirm service intake to the customer | System |
| CS-05 | Vehicle Assessment | Record Inspection Findings | Collect information | Record inspection findings and damaged components | Service Rep |
| CS-06 | Vehicle Assessment | Identify Repair Needs | Decision | Decide per finding whether a Repair Order is needed (BR-02) | System |
| CS-07 | Vehicle Assessment | Create Repair Order | Create case | Create one Repair Order child per damaged part, passing Vehicle and Customer | System |
| CS-08 | Vehicle Assessment | Notify Repair Team | Send notification | Notify technicians of new repair work | System |
| CS-09 | Service Coordination | Complete Service Tasks | Collect information | Perform and record routine tasks and add-ons with charges | Service Rep |
| CS-10 | Service Coordination | Monitor Repair Orders | Automation | Track open Repair Orders and their status | System |
| CS-11 | Service Coordination | Detect Service Risk | Decision | Flag cases or repairs past goal or near deadline (BR-03) | System |
| CS-12 | Service Coordination | Escalate Overdue Work | Send notification | Notify the Supervisor of overdue work | System |
| CS-13 | Repair Consolidation | Wait For Repairs | Wait | Hold until all Repair Order children resolve | System |
| CS-14 | Repair Consolidation | Collect Repair Charges | Automation | Roll child billing details into the parent | System |
| CS-15 | Repair Consolidation | Confirm Complete Repairs | Decision | Verify no Repair Order is open before invoicing (BR-04) | System |
| CS-16 | Repair Consolidation | Notify Completion | Send notification | Notify that repairs are complete | System |
| CS-17 | Billing Fulfillment | Generate Consolidated Invoice | Generate document | One invoice covering service and all repair charges | System |
| CS-18 | Billing Fulfillment | Approve Invoice | Approve/Reject | Approve or reject the invoice | Service Rep |
| CS-19 | Billing Fulfillment | Record Payment | Collect information | Record the customer payment | Service Rep |
| CS-20 | Billing Fulfillment | Confirm Payment | Decision | Decide paid in full vs follow-up needed (BR-05) | System |
| CS-21 | Billing Fulfillment | Send Payment Receipt | Send notification | Send receipt to the customer | System |
| CS-22 | Service Resolution | Conduct Road Test | Collect information | Record road test result against each complaint | Service Rep |
| CS-23 | Service Resolution | Confirm Service Outcome | Decision | Confirm road test passed and all work complete (BR-06) | System |
| CS-24 | Service Resolution | Arrange Pickup Delivery | Collect information | Record release method and pickup or delivery date | Service Rep |
| CS-25 | Service Resolution | Notify Customer | Send notification | Inform customer the vehicle is ready | System |
| CS-26 | Service Resolution | Post Service Record to Manufacturer | Automation | POST the Service Record over REST, store sync status and manufacturer record ID, then resolve; on sync failure route to Service Exceptions | System |
| CS-27 | Service Exceptions (alt.) | Assess Exception | Collect information | Capture the exception | Service Rep |
| CS-28 | Service Exceptions (alt.) | Escalate Supervisor | Send notification | Notify the Supervisor | System |
| CS-29 | Service Exceptions (alt.) | Correct Service Issue | Collect information | Record the correction | Service Rep |
| CS-30 | Service Exceptions (alt.) | Approve Exception | Approve/Reject | Supervisor approves or rejects the handling | Supervisor |
| CS-31 | Service Exceptions (alt.) | Confirm Resolution | Decision | Confirm the exception is resolved | System |

## 5. Functional requirements – Repair Order

Four primary stages run in order; Repair Rework and Repair Escalation are alternate stages. Billing Handoff waits for a user action. Repair Execution has two processes: Plan Repair and Complete Repair.

| ID | Stage | Step | Type | Requirement | Actor |
| --- | --- | --- | --- | --- | --- |
| RO-01 | Repair Intake | Receive Repair Details | Collect information | Receive part, vehicle and owner details from the parent | Technician |
| RO-02 | Repair Intake | Create Repair Record | Automation | Create the repair record | System |
| RO-03 | Repair Intake | Set Repair SLA | Automation | Apply the Repair Order SLA (goal 1 day, deadline 2 days) | System |
| RO-04 | Repair Intake | Confirm Repair Intake | Send notification | Confirm the repair has been taken on | System |
| RO-05 | Damage Diagnosis | Inspect Damaged Part | Collect information | Inspect the damaged part | Technician |
| RO-06 | Damage Diagnosis | Record Diagnosis | Collect information | Record fault, damage and recommended action | Technician |
| RO-07 | Damage Diagnosis | Assess Repair Scope | Decision | Judge whether proposed scope is complete and feasible (BR-07) | System |
| RO-08 | Damage Diagnosis | Summarize Findings | AI Agent | Summarize diagnosis findings | AI agent |
| RO-09 | Repair Execution – Plan Repair | Identify Required Parts | Collect information | Record parts with quantity and price | Technician |
| RO-10 | Repair Execution – Plan Repair | Estimate Labor Cost | Automation | Calculate labour cost from hours and rate | System |
| RO-11 | Repair Execution – Plan Repair | Approve Repair Scope | Approve/Reject | Approve or reject the repair scope | Supervisor |
| RO-12 | Repair Execution – Complete Repair | Perform Repair Work | Collect information | Perform and record the repair | Technician |
| RO-13 | Repair Execution – Complete Repair | Record Actual Charges | Collect information | Record actual parts and labour charges | Technician |
| RO-14 | Repair Execution – Complete Repair | Verify Repair Completion | Decision | Confirm repair done and charges complete (BR-08) | System |
| RO-15 | Repair Execution – Complete Repair | Update Repair Record | Automation | Update the repair record | System |
| RO-16 | Billing Handoff | Calculate Repair Charges | Automation | Repair cost = parts cost + labour cost | System |
| RO-17 | Billing Handoff | Generate Billing Details | Generate document | Produce billing details (Repair Charge) | System |
| RO-18 | Billing Handoff | Send Billing Details | Send notification | Send billing details to the parent case | System |
| RO-19 | Billing Handoff | Resolve Repair Order | Automation | Resolve the child, releasing the parent's wait | System |
| RO-20 | Repair Rework (alt.) | Identify Repair Gap | Decision | Classify the gap: diagnosis, parts, labour, quality or billing (BR-09) | System |
| RO-21 | Repair Rework (alt.) | Request Correction | Collect information | Request the correction | Supervisor |
| RO-22 | Repair Rework (alt.) | Reperform Repair | Collect information | Redo the repair | Technician |
| RO-23 | Repair Rework (alt.) | Recheck Repair Details | Decision | Confirm corrected repair and billing are complete (BR-10) | System |
| RO-24 | Repair Escalation (alt.) | Detect SLA Breach | Decision | Detect goal or deadline passed without resolution (BR-11) | System |
| RO-25 | Repair Escalation (alt.) | Notify Supervisor | Send notification | Notify the Supervisor | System |
| RO-26 | Repair Escalation (alt.) | Review Recovery Plan | Approve/Reject | Supervisor approves or rejects the recovery plan | Supervisor |
| RO-27 | Repair Escalation (alt.) | Monitor Resolution | Wait | Wait until the repair is resolved | System |

## 6. Business rules

| ID | Case type | Rule | Logic |
| --- | --- | --- | --- |
| BR-01 | Car Service | Correlate Vehicle Record | Match manufacturer data to the case and confirm the record is complete |
| BR-02 | Car Service | Identify Repair Needs | Each inspection finding that needs repair gets its own Repair Order |
| BR-03 | Car Service | Detect Service Risk | Car Service or any Repair Order past its goal or approaching its deadline is at risk |
| BR-04 | Car Service | Confirm Complete Repairs | No Repair Order may be open before invoicing |
| BR-05 | Car Service | Confirm Payment | Invoice is fully paid, or needs payment follow-up |
| BR-06 | Car Service | Confirm Service Outcome | Road test passed and all requested work complete |
| BR-07 | Repair Order | Assess Repair Scope | Diagnosis supports a complete and feasible repair scope |
| BR-08 | Repair Order | Verify Repair Completion | Part repaired and recorded charges complete |
| BR-09 | Repair Order | Identify Repair Gap | Gap is in diagnosis, parts, labour, repair quality or billing |
| BR-10 | Repair Order | Recheck Repair Details | Corrected repair and billing details are complete and accurate |
| BR-11 | Repair Order | Detect SLA Breach | Repair Order passed goal or deadline without resolution |

Derived calculations from the data model: labour cost = labour hours × labour rate; repair cost = parts cost + labour cost; consolidated invoice amount = service charges + repair charges; invoice total = subtotal − discount + tax (Japanese tax rules).

## 7. Service levels and notifications

| Case type | Goal | Deadline | After goal passes |
| --- | --- | --- | --- |
| Car Service (end to end) | 2 days | 3 days | Notify Service Center Supervisor of case status every 4 hours until resolved |
| Repair Order | 1 day | 2 days | Notify Service Center Supervisor of case status every 4 hours until resolved |

- SL-1: SLAs are stated in the application context and enforced through steps CS-11, CS-12, RO-03 and RO-24 to RO-27. Blueprint has no SLA configuration screen; the timers must be built as SLA rules in Pega.
- SL-2: No action is defined for when a deadline passes (see section 11).

**Notifications**

| Trigger | Recipient | Step |
| --- | --- | --- |
| Intake acknowledged | Customer | CS-04 |
| Repair Orders created | Technicians | CS-08 |
| Overdue work | Supervisor | CS-12 |
| All repairs complete | Service Rep | CS-16 |
| Payment received | Customer (receipt) | CS-21 |
| Vehicle ready | Customer | CS-25 |
| Exception raised | Supervisor | CS-28 |
| Repair intake confirmed | Service Rep | RO-04 |
| Billing details ready | Parent case | RO-18 |
| Repair SLA breached | Supervisor | RO-25 |

Customer messages go to the case's customer notification email; recipients other than the Customer and Supervisor are inferred.

## 8. Integration, channels and identity

**Manufacturer Vehicle Service System** (custom REST API) is the system of record for vehicles, owners and service history.

| Resource | Direction | Used in | Fields | Content |
| --- | --- | --- | --- | --- |
| Vehicle | Inbound (GET by VIN) | CS-02 | 26 | Full Vehicle data object (section 9) |
| Customer | Inbound (GET) | CS-02 | 22 | Full Customer data object (section 9) |
| Service Record | Outbound (POST) | CS-26 | 13 | VIN, Service Case ID, Service Date, Mileage At Service, Service Tasks Performed, Repair Orders Summary, Total Service Amount, Total Repair Amount, Consolidated Invoice Amount (currency), Road Test Passed, Complaints Resolved, Sync Status, Manufacturer Record ID |

- INT-1: Vehicle and Customer data objects are external, sourced from this system; all other data objects are local to Pega.
- INT-2: The POST response returns a sync status and a manufacturer record ID; the outcome is stored in Manufacturer synchronization status.
- INT-3: The Manufacturer data object holds the connection metadata: endpoint URL, authentication method, sync frequency, data scope, retention period, enable flags for vehicle, owner and history exchange, last sync result and error details.

**Inbound channels:** Pega DX API and Pega Desktop (always on, detailed). File, email, MCP service, inbound API, A2A, Kafka, JMS and Google Pub/Sub are listed at idea level only.

**Identity:** OpenID Connect (OIDC).

## 9. Data requirements

Field types are Text unless stated. † = list (multiple). Both case types also carry the standard Pega fields: Case Label, Case ID, Work Status, Urgency, Description, Created by/date-time, Resolved by/date-time.

**Case data**

| Case type | Primary fields | Other fields |
| --- | --- | --- |
| Car Service | Car service name; Vehicle (Vehicle); Customer (Customer) | Repair orders created (Integer); Open repair orders (Integer); Repair completion status; Contact (Contact); Manufacturer; Customer complaints (Customer Complaint†); Vehicle inspection (Vehicle Inspection); Previous service history (Service History†); Service tasks (Service Task); Repair parts (Repair Part); Service charges (Service Charge†); Repair charges (Repair Charge†); Invoice (Invoice); Payment (Payment); Road test result (Road Test Result); Vehicle release method; Manufacturer synchronization status; Total service amount, Total repair amount, Consolidated invoice amount (Currency); Payment completion status; Overdue monitoring indicator (Boolean); Customer notification email (Email); Pickup or delivery date (Date) |
| Repair Order | Repair order name; Vehicle (Vehicle); Customer (Customer); Damaged part (Repair Part) | Diagnosis; Repair action; Repair type; Repair status; Required parts (Repair Part); Parts cost, Labor rate, Labor cost, Repair cost (Currency); Labor hours (Decimal); Estimated and Actual completion date (Date); Technician (User); Parts availability; Repair completion percentage (Percentage); Billing details (Repair Charge); Repair completion confirmation (Boolean); Quality check result; Customer approval required (Boolean); Customer approval status; Repair notes |

**Data objects**

| Data object | Source · detail · fields | Primary fields | Other fields |
| --- | --- | --- | --- |
| Vehicle | Manufacturer system · In-progress · 26 | Vehicle identification number; Vehicle name; Registration number (Japan) | Color; Current mileage (Integer); Engine specification; Estimated next service mileage (Integer); Fuel type; Manufacture date (Date); Manufacturer (Manufacturer); Manufacturer data retrieval status; Manufacturer record identifier; Manufacturer record last synchronized (DateTime); Mileage unit; Model; Model year (Integer); Owner (Customer); Service frequency (Integer); Service frequency unit; Service history (Service History†); Transmission type; Vehicle active status (Boolean); Vehicle inspection (Vehicle Inspection); Vehicle risk indicator (Prediction); Vehicle type; Warranty expiry date (Date) |
| Customer | Manufacturer system · In-progress · 22 | Customer ID; Customer name | Account type; Address; Average Order Value (Currency); Cart Abandonment Rate (Percentage); Communication preferences; Credit Profile; Customer Since Date (Date); Email Address (Email); Geographic region; Last interaction date (Date); Loyalty Program Status; Nationality; Phone Number (Phone); Preferred Product Brands; Primary Contact (Contact); Primary language; Related Agreements; Related Contacts (Contact); Relationship type; Tax Identification Number |
| Contact | Pega · Detailed · 12 | Full Name; Contact ID | Communication Preferences; Email Address (Email); Favorability Rating (Decimal); Geographic Region; Last interaction date (Date); Nationality; Phone Number (Phone); Primary language; Related Agreements; Related Customer Accounts |
| Manufacturer | Pega · Detailed · 29 | Manufacturer name; Manufacturer identifier | Authentication method; Contact (Contact); Customer (Customer); Customer complaint (†); Data privacy contact (Email); Data retention period (Integer); Data synchronization frequency; Default country; Default language; Integration endpoint (URL); Integration status; Last successful synchronization (DateTime); Last synchronization result; Manufacturer type; Owner data retrieval enabled (Boolean); Repair charge (†); Repair part (Repair Part); Road test result (†); Service charge (†); Service history (†); Service history exchange enabled (Boolean); Service task (Service Task); Supported data scope; Synchronization error details; Vehicle (Vehicle); Vehicle data retrieval enabled (Boolean); Vehicle inspection (†) |
| Service Task | Pega · Detailed · 17 | Service task name; Service charge (Currency); Task status; Task type (oil change, greasing, washing, feature add-on) | Actual duration (Decimal); Assigned technician (User); Completed date (DateTime); Completion notes; Customer approval obtained (Boolean); Estimated duration (Decimal); Quality check passed (Boolean); Requested by customer (Boolean); Scheduled start date (DateTime); Service charge details (Service Charge); Task description; Tax amount (Currency); Vehicle (Vehicle) |
| Repair Part | Pega · Detailed · 24 | Repair part name; Part diagnosis; Repair action (repair, replace, adjust) | Actual completion date (Date); Customer (Customer); Estimated completion date (Date); Labor hours (Decimal); Labor rate, Labor total amount (Currency); Manufacturer (Manufacturer); Part condition; Part description; Part number; Part total amount, Part unit price (Currency); Parts availability status; Quantity required (Integer); Repair charge (Repair Charge); Repair completion status; Repair notes; Repair total amount (Currency); Technician (User); Vehicle (Vehicle) |
| Invoice | Pega · Detailed · 21 | Invoice number; Customer (Customer); Invoice date (Date); Vehicle (Vehicle) | Amount paid, Balance due, Discount amount (Currency); Billing notes; Currency; Invoice status; Payment (Payment); Payment due date (Date); Repair charges (Repair Charge†); Repair charges subtotal (Currency); Service charges (Service Charge†); Service charges subtotal, Subtotal amount, Tax amount (Japanese tax), Total invoice amount (Currency); Service visit identifier |
| Payment | Pega · Detailed · 19 | Payment name; Payment amount (Currency); Payment method; Payment status | Amount applied, Outstanding amount, Payment processing fee, Refund amount (Currency); Authorization code; Currency; Payment date, Refund date, Settlement date (Date); Payment failure reason; Payment received (Boolean); Settlement status; Transaction identifier; Customer (Customer); Invoice (Invoice) |

Reports are defined at case-type level (section 10). Customer Complaint, Vehicle Inspection, Service History, Service Charge, Repair Charge and Road Test Result are referenced as field types but have no field definitions in the Blueprint.

## 10. Reporting

| ID | Case type | Report | Chart | Measure × dimension | Purpose |
| --- | --- | --- | --- | --- | --- |
| RP-1 | Car Service | Consolidated Invoice Value by Payment Status | Column | Sum of consolidated invoice amount × payment completion status | Show money awaiting collection; focus payment follow-up |
| RP-2 | Car Service | Manufacturer Sync Status Breakdown | Pie | Count of cases × manufacturer synchronization status | Find failed write-backs before history gaps appear (BO-4) |
| RP-3 | Car Service | Repair Orders Created Versus Open | Clustered bar | Sum of repair orders created and open repair orders × repair completion status | Show repair work still blocking billing (BO-2) |
| RP-4 | Repair Order | Total Repair Cost by Repair Type | Column | Sum of repair cost × repair type | Identify costliest repair types for budgeting |
| RP-5 | Repair Order | Repair Volume by Repair Status | Donut | Count of cases × repair status | Spot repair bottlenecks and balance workload |
| RP-6 | Repair Order | Monthly Repair Volume and Cost Trend | Multi-line | Count of cases and sum of repair cost × month created | Plan staffing, parts ordering and budget |

No report covers overdue vehicles by SLA status, although BO-3 calls for it; the Overdue monitoring indicator field exists but nothing reports on it.

## 11. Gaps, assumptions and open issues

The gaps below are defects in the Blueprint as built. Each needs a decision before build.

| ID | Gap | Impact | Proposed resolution |
| --- | --- | --- | --- |
| G-1 | Billing Fulfillment runs before the road test | Customer pays before a failed road test is found; refund or re-invoice needed | Move Billing Fulfillment after Confirm Service Outcome, or add a re-invoice path |
| G-2 | Write-back failure has no modelled path; "route to Service Exceptions" exists only in the step description | Case can resolve while the manufacturer never receives the record (breaks BO-4) | Add a retry and an explicit transition to Service Exceptions on sync failure |
| G-3 | Step-to-resource links (CS-02, CS-26) exist only as description text | Build team must infer which connector each step calls | Bind Connect-REST rules to the steps in App Studio |
| G-4 | SLAs are stated in text only; no SLA rules configured | Goals, deadlines and 4-hour reminders are not enforced | Create SLA rules for both case types with a 4-hour passed-goal escalation |
| G-5 | No action defined at deadline | Overdue cases keep notifying but nobody is forced to act | Define deadline action: reassign to Supervisor or raise to Service Exceptions |
| G-6 | Child deadline (2 days) can consume most of the parent deadline (3 days) | One late Repair Order makes the parent miss its deadline | Tighten child deadline or extend parent deadline when repairs exist |
| G-7 | Six embedded types (Customer Complaint, Vehicle Inspection, Service History, Service Charge, Repair Charge, Road Test Result) have no fields | Billing roll-up (CM-3) and the write-back payload are undefined | Define these structures, Repair Charge first |
| G-8 | No overdue-vehicle report (BO-3) | Supervisor visibility relies on notifications only | Add a report on Overdue monitoring indicator and SLA status |
| G-9 | Customer data object carries retail fields (Average Order Value, Cart Abandonment Rate, Preferred Product Brands) | Noise in a manufacturer-sourced record | Remove, or confirm the manufacturer API returns them |
| G-10 | No case creation field is mandatory | Cases can start without a vehicle or customer | Make Vehicle and Customer required at creation |

**Assumptions**

- A-1: Step actors in sections 4 and 5 are inferred from persona descriptions; the Blueprint assigns no step to a persona.
- A-2: Notification recipients other than Customer and Supervisor are inferred from step names.
- A-3: SLA values come from the application context text, not from configuration.
- A-4: Inbound channels at idea level are not committed scope.
