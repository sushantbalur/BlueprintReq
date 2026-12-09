# Analysis – BPJP-181091 Car Service Center Management

Requirements: `main` @ `429aad1` · Checklist: `review-checklist.md`

| ID | Severity | Area | Finding | Requirement ref | Proposed fix |
|---|---|---|---|---|---|
| F-01 ✅ Fixed | Critical | Case type | Write-back failure has no modelled path. "Route to Service Exceptions" is only in the step description, so a case can resolve without the manufacturer receiving the record. | BO-4, CS-26, INT-2, G-2 | Add a "Confirm Manufacturer Sync" decision step after Post Service Record to Manufacturer that routes a failure to Service Exceptions (with retry). |
| F-02 ✅ Fixed | High | Case type | Billing Fulfillment runs before Conduct Road Test. A failed road test after payment needs a refund or re-invoice, and there is no path for it. | CS-17…CS-23, BR-06, G-1 | Move the road test (Conduct Road Test, Confirm Service Outcome) to a new "Quality Verification" stage before Billing Fulfillment. |
| F-03 🟡 Partly fixed | High | SLA | Goals and deadlines (2d/3d, 1d/2d, 4-hour reminders) exist only as Application Context text. No SLA is configured. | SL-1, BO-3, RO-03, G-4 | Step dialogs have an SLA tab: configure goals and deadlines on the human steps in Blueprint, or build case-level SLA rules in App Studio. | Done in Blueprint: step SLAs on Perform Repair Work (1d + 1d) and on Conduct Road Test and Arrange Pickup Delivery (4h + 4h). Still to do: case-level SLAs and the 4-hour passed-goal reminder in App Studio. SLA actions: Perform Repair Work notifies the Manager when the goal passes, and notifies the Manager and transfers to the Service Center Supervisor at the deadline. Conduct Road Test and Arrange Pickup Delivery transfer to the Service Center Supervisor at the deadline (their Notify list offers no Manager). Old proposal:
| F-04 ❎ Withdrawn | High | Data model | The six types used as case fields (Customer Complaint, Vehicle Inspection, Service History, Service Charge, Repair Charge, Road Test Result) are **embedded data** owned by the case data model, not data objects. That is why they are not listed under Data & Integrations › Application Data. Checked in each Edit Field dialog on 2026-12-08: all six already have fields (16, 17, 13, 10, 22 and 11). Repair Charge covers parts cost, labour cost and hours, tax, discount, net repair charge and billing transmission status, so the CM-3 roll-up and the write-back payload are defined. | CM-3, G-7 | None. Keep them as embedded data; do not create data objects. See F-14 for small type gaps. |
| F-05 ➡️ App Studio | High | Data model | No creation field is mandatory, so a Car Service case can start without a Vehicle or Customer. | CM-5, G-10 | Decision (user, 2026-12-08): left to App Studio. After import, mark Vehicle (VIN) and Customer as required on the Car Service Create view. Not checked whether the Blueprint supports required fields. |
| F-06 | Medium | Personas | **Fixed.** Eight human steps were routed to a persona other than the BRD actor. They now match: change-log rows 9–16. | A-1, checklist "Personas & access" | Set Route To on each human step in Blueprint (the step dialog has this field). |
| F-07 ✅ Fixed | Medium | Security | The Service Representative both prepares and approves the invoice (Approve Invoice), so duties are not separated. | CS-18 | Route Approve Invoice to the Service Center Supervisor. |
| F-08 ✅ Fixed | Medium | Reporting | No report on overdue vehicles or SLA status. | BO-3, G-8 | Add an "Overdue Vehicles by SLA Status" report on Car Service. |
| F-09 🟡 Partly fixed | Medium | SLA | No action is defined at the deadline, and the child deadline (2 days) can use up most of the parent deadline (3 days). | SL-2, G-5, G-6 | Build item: add a deadline escalation to the Supervisor and review the child deadline. |
| F-10 ✅ Fixed | Medium | Integration | Steps are linked to REST resources only in description text. Service History has no inbound resource. | CS-02, CS-26, BO-1, G-3 | Add a "Service History" resource to the Manufacturer Vehicle Service System, and bind the connectors at build. |
| F-11 ✅ Fixed | Medium | Data model | The Customer object has retail fields (Average Order Value, Cart Abandonment Rate, Preferred Product Brands). | G-9 | Remove the three fields from Customer. |
| F-12 ✅ Fixed | Low | Data model | The Car Service field "Manufacturer" is Text, while a Manufacturer data object exists. | Data model | Change the field type to Manufacturer (Data). |
| F-13 ✅ Accepted | Low | Scope | The Application Control Agent persona and the Summarize Findings AI step are not in the business requirements. | Scope | Keep both (Blueprint default), and confirm with the business. |
| F-14 ✅ Fixed | Low | Data model | A few embedded fields are plain Text where a typed reference exists: Repair Charge › Damaged part (Text, while Repair Part exists), Service Charge › Service task (Text, while Service Task exists), Vehicle Inspection › Damaged parts identified (Text, but CS-07 creates one Repair Order per damaged part). | CM-1, CM-3 | Optional: change them to Repair Part or Service Task references, or a list of Repair Part for the inspection, so each Repair Order can be created from structured data. |

## Summary (after re-check)
- Fixed: F-01, F-02, F-06, F-07, F-08, F-10, F-11, F-12, F-14 · Partly fixed: F-03, F-09 · Withdrawn: F-04 · Accepted: F-13 · Deferred to App Studio: F-05
- Open: Critical 0 · High 2 (F-03 partly fixed; F-05 deferred to App Studio) · Medium 1 (F-09 partly fixed) · Low 0
- Correction: the step dialog has Route To and SLA tabs, so F-03 and F-06 can be fixed in the Blueprint. F-05 and F-09 remain App Studio build items.
- SLA tab detail: entering a target shows "If the goal isn't met" actions; entering a maximum (added to the target) shows "If the deadline is missed" actions. Both offer urgency increase, Notify and Transfer Assignment. F-09 (action at the deadline) can therefore be configured per step in Blueprint. The Notify list offers only relationship-based recipients ("Assignee", plus "Manager" on some steps), never personas. Persona-based Supervisor alerts and the 4-hour repeat stay App Studio items. F-09 is partly fixed: deadline actions now exist on three steps; the parent and child deadline overlap (G-6) is still open.
- F-04 correction: the Summary page and Application Data list only data objects, not the fields inside embedded data. All six embedded types were checked in their Edit Field dialogs and all have fields, so F-04 is withdrawn. BRD gap G-7 is wrong on this point and should be corrected in the BRD.










### Round 3 fixes (2026-12-08)
- **F-10:** Added the inbound resource **Service History** (13 fields: vin, serviceActivity, serviceDate, vehicleMileage, serviceActivityType, serviceCompletionStatus, performedTask, completedWorkDetails, serviceFindings, nextServiceDueDate, nextServiceDueMileage, manufacturerRecordId, serviceCenter) to Manufacturer Vehicle Service System. Binding the connectors to Fetch Manufacturer Data and Post Service Record is still an App Studio task.
- **F-11:** Removed Average Order Value, Cart Abandonment Rate and Preferred Product Brands from Customer (22 → 19 fields).
- **F-12:** Car Service › Manufacturer changed from Text to Manufacturer (Data, Single).
- **F-14:** Repair Charge › Damaged part → Repair Part (Single); Service Charge › Service task → Service Task (Single); Vehicle Inspection › Damaged parts identified → Repair Part (List). These are shared embedded types, so the change applies everywhere they are used.
- **Incident:** while making the F-14 change, the Car Service field Service charges was briefly saved as Service Task (Data, Single) by mistake. It was restored to Service Charge (Multiple) within minutes, and its subfields were intact. Check the Car Service invoice views in App Studio after import in case the Blueprint AI regenerated anything during that window.

