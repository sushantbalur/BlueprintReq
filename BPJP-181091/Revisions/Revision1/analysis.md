# Analysis – BPJP-181091 Car Service Center Management

- Revision: Revision1
- Requirements: `main` @ `429aad1`
- Checklist: `references/review-checklist.md`
- Analysed: 2026-12-08

## Findings
| ID | Severity | Status | Area | Finding | Requirement ref | Proposed fix |
|---|---|---|---|---|---|---|
| F-01 | Critical | Fixed | Case type | Write-back failure has no modelled path. "Route to Service Exceptions" is only in the step description, so a case can resolve without the manufacturer receiving the record. | BO-4, CS-26, INT-2, G-2 | Add a "Confirm Manufacturer Sync" decision step after Post Service Record to Manufacturer that routes a failure to Service Exceptions (with retry). |
| F-02 | High | Fixed | Case type | Billing Fulfillment runs before Conduct Road Test. A failed road test after payment needs a refund or re-invoice, and there is no path for it. | CS-17 … CS-23, BR-06, G-1 | Move the road test (Conduct Road Test, Confirm Service Outcome) to a new "Quality Verification" stage before Billing Fulfillment. |
| F-03 | High | Partly fixed | SLA | Goals and deadlines (2d/3d, 1d/2d, 4-hour reminders) exist only as Application Context text. No SLA is configured. | SL-1, BO-3, RO-03, G-4 | Configure goals and deadlines on the human steps in the step SLA tab; build case-level SLAs and the 4-hour reminder in App Studio. |
| F-04 | High | Withdrawn | Data model | The six embedded types used as case fields (Customer Complaint, Vehicle Inspection, Service History, Service Charge, Repair Charge, Road Test Result) seemed to have no fields, because the Summary page and Application Data list only data objects. | CM-3, G-7 | None. Keep them as embedded data; do not create data objects. |
| F-05 | High | Deferred to App Studio | Data model | No creation field is mandatory, so a Car Service case can start without a Vehicle or Customer. | CM-5, G-10 | After import, mark Vehicle (VIN) and Customer as required on the Car Service Create view. |
| F-06 | Medium | Fixed | Personas | Eight human steps were routed to a persona other than the BRD actor. | A-1, checklist "Personas & access" | Set Route To on each human step in the step dialog. |
| F-07 | Medium | Fixed | Security | The Service Representative both prepares and approves the invoice (Approve Invoice), so duties are not separated. | CS-18 | Route Approve Invoice to the Service Center Supervisor. |
| F-08 | Medium | Fixed | Reporting | No report on overdue vehicles or SLA status. | BO-3, G-8 | Add an "Overdue Vehicles by SLA Status" report on Car Service. |
| F-09 | Medium | Partly fixed | SLA | No action is defined at the deadline, and the child deadline (2 days) can use up most of the parent deadline (3 days). | SL-2, G-5, G-6 | Add deadline actions (escalation to the Supervisor) and review the child deadline against the parent. |
| F-10 | Medium | Fixed | Integration | Steps are linked to REST resources only in description text. Service History has no inbound resource. | CS-02, CS-26, BO-1, G-3 | Add a "Service History" resource to the Manufacturer Vehicle Service System, and bind the connectors at build. |
| F-11 | Medium | Fixed | Data model | The Customer object has retail fields (Average Order Value, Cart Abandonment Rate, Preferred Product Brands). | G-9 | Remove the three fields from Customer. |
| F-12 | Low | Fixed | Data model | The Car Service field "Manufacturer" is Text, while a Manufacturer data object exists. | checklist "Data model" | Change the field type to Manufacturer (Data). |
| F-13 | Low | Accepted | Scope | The Application Control Agent persona and the Summarize Findings AI step are not in the business requirements. | checklist "Scope" | Keep both (Blueprint default), and confirm with the business. |
| F-14 | Low | Fixed | Data model | A few embedded fields are plain Text where a typed reference exists: Repair Charge › Damaged part, Service Charge › Service task, Vehicle Inspection › Damaged parts identified. | CM-1, CM-3 | Change them to Repair Part or Service Task references, and a list of Repair Part for the inspection. |

## Status summary
| Status | Findings |
|---|---|
| Fixed | F-01, F-02, F-06, F-07, F-08, F-10, F-11, F-12, F-14 |
| Partly fixed | F-03, F-09 |
| Deferred to App Studio | F-05 |
| Accepted | F-13 |
| Withdrawn | F-04 |
| Open | – |

Open by severity: Critical 0 · High 2 · Medium 1 · Low 0

## Notes
- **F-01:** Fixed in the Blueprint as a decision step and business rule (change-log row 4). The retry and the Change Stage to Service Exceptions are App Studio build work (US-4).
- **F-03:** Step SLAs set on Perform Repair Work (1d + 1d) and on Conduct Road Test and Arrange Pickup Delivery (4h + 4h), with goal and deadline actions (change-log rows 6–8). Case-level SLAs, the 4-hour passed-goal reminder and persona-based Supervisor alerts stay in App Studio (US-2).
- **F-04:** Withdrawn as a false positive. Each Edit Field dialog was checked on 2026-12-08: the six types have 16, 17, 13, 10, 22 and 11 fields. BRD gap G-7 is wrong on this point and should be corrected in the BRD.
- **F-05:** The user decided on 2026-12-08 to leave this to App Studio (US-1). Not checked whether the Blueprint supports required fields.
- **F-06:** The step dialog has a Route To field, so this was fixed in the Blueprint (change-log rows 9–16).
- **F-09:** Deadline actions now exist on three steps. The step Notify list offers only relationship-based recipients ("Assignee", sometimes "Manager"), never personas. The parent and child deadline overlap (G-6) is still open (US-2).
- **F-10:** Resource added (change-log row 19). Binding the connectors to Fetch Manufacturer Data and Post Service Record is App Studio build work (US-3).
- **F-14:** These are shared embedded types, so the change applies everywhere they are used. During this change, Car Service › Service charges was briefly saved with the wrong type and then restored (change-log rows 23–24, US-6).
