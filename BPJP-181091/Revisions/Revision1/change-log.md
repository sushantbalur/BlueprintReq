# Change log – BPJP-181091 (Revision1)

## Changes
| # | Finding | Change | Result |
|---|---|---|---|
| 1 | F-02 | Car Service: added a primary stage "Quality Verification" before Billing Fulfillment, and moved Conduct Road Test and Confirm Service Outcome into it from Service Resolution. | Applied. After a reload the Summary shows … Repair Consolidation → Quality Verification → Billing Fulfillment → Service Resolution. |
| 2 | F-07 | Car Service › Billing Fulfillment › Approve Invoice: Route To Service Representative → Service Center Supervisor. | Applied. Read back as Service Center Supervisor after a reload. |
| 3 | F-08 | Car Service › Reports: added "Overdue Vehicles by SLA Status" (count of open cases with Overdue monitoring indicator = true, by SLA status and stage). | Applied. Listed on the Reports tab after a reload. |
| 4 | F-01 | Car Service › Service Resolution: added the Decision step "Confirm Manufacturer Sync" after Post Service Record to Manufacturer (success → resolve; failure → retry up to 3 times, then Service Exceptions and notify the Supervisor), plus a matching business rule linked to the step. | Applied. After a reload the step is the last one in Service Resolution and the rule is in Business Rules. |
| 5 | F-04 | Case Data Model › field Actions › Edit (read-only, then Cancel) for all six embedded types: Customer Complaint 16 fields, Vehicle Inspection 17, Service History 13, Service Charge 10, Repair Charge 22, Road Test Result 11. | No change. Finding withdrawn as a false positive. |
| 6 | F-03 | Step SLAs: Repair Order › Perform Repair Work 1 day + 1 day; Car Service › Conduct Road Test and Arrange Pickup Delivery 4 hours + 4 hours each. Goal and deadline actions left at None. | Applied. After a reload each SLA tab shows these values. |
| 7 | F-03 / F-09 | Repair Order › Perform Repair Work: goal not met → Notify Manager; deadline missed → Notify Manager and Transfer Assignment to Service Center Supervisor. | Applied. After a reload the SLA tab shows Manager and deadline Transfer = Service Center Supervisor. |
| 8 | F-03 / F-09 | Car Service › Conduct Road Test and Arrange Pickup Delivery: deadline missed → Transfer Assignment to Service Center Supervisor. No Notify, because these steps offer only "Assignee" (tried twice); the user chose transfer only. | Applied. After a reload both SLA tabs show deadline Transfer = Service Center Supervisor. |
| 9 | F-06 | Repair Order › Receive Repair Details: Route To Current User → Technician (RO-01). | Applied. Read back after a reload. |
| 10 | F-06 | Repair Order › Request Correction: Route To Technician → Service Center Supervisor (RO-21). | Applied. Read back after a reload. |
| 11 | F-06 | Repair Order › Review Recovery Plan: Route To Current User's Manager → Service Center Supervisor (RO-26). | Applied. Read back after a reload. |
| 12 | F-06 | Car Service › Conduct Road Test: Route To Technician → Service Representative (CS-22). | Applied. Read back after a reload. |
| 13 | F-06 | Car Service › Arrange Pickup Delivery: Route To Customer → Service Representative (CS-24). | Applied. Read back after a reload. |
| 14 | F-06 | Car Service › Assess Exception: Route To Service Center Supervisor → Service Representative (CS-27). | Applied. Read back after a reload. |
| 15 | F-06 | Car Service › Correct Service Issue: Route To Technician → Service Representative (CS-29). | Applied. Read back after a reload. |
| 16 | F-06 | Car Service › Approve Exception: Route To Current User's Manager → Service Center Supervisor (CS-30). | Applied. Read back after a reload. |
| 17 | F-05 | None in the Blueprint. The user decided to make Vehicle (VIN) and Customer required on the Car Service Create view in App Studio. | Deferred. Planned as US-1. |
| 18 | F-13 | None in the Blueprint. The user accepted keeping the Application Control Agent persona and the Summarize Findings AI step. | No change. To be confirmed with the business (US-5). |
| 19 | F-10 | Data & Integrations › Manufacturer Vehicle Service System: added resource Service History (13 fields, generated from sample JSON). | Applied. Verified after a reload. |
| 20 | F-11 | Data & Integrations › Customer: deleted Average Order Value, Cart Abandonment Rate and Preferred Product Brands (22 → 19 fields). | Applied. Verified after a reload. |
| 21 | F-12 | Car Service › Case Data Model › Manufacturer: Text → Manufacturer (Data, Single). | Applied. Verified after a reload. |
| 22 | F-14 | Embedded Repair Charge › Damaged part: Text → Repair Part (Single). | Applied. Verified after a reload. |
| 23 | (error) | Car Service › Service charges accidentally saved as Service Task (Data, Single) while making the F-14 change. | Reverted. Restored in row 24. |
| 24 | (revert) / F-14 | Car Service › Service charges restored to Service Charge (Multiple); embedded Service Charge › Service task: Text → Service Task (Single). | Applied. Verified after a reload; subfields intact. |
| 25 | F-14 | Embedded Vehicle Inspection › Damaged parts identified: Text → Repair Part (List). | Applied. Verified after a reload. |

## Notes
- **F-01:** The Blueprint records the routing as a decision step and a business rule. The retry and the change to the Service Exceptions stage must be built in App Studio as a retry on the Connect-REST call and a Change Stage action.
- **F-02:** Side effect: the new stage took over the "wait for a user action" flag from Service Resolution. That is reasonable, because the road test is a user action.
- **F-03:** Blueprint SLAs apply to single steps only. Case-level SLAs (Car Service 2d/3d, Repair Order 1d/2d) and the 4-hour reminder to the Supervisor remain App Studio build items.
- **F-06:** The Route To list shows "Technician" twice, once as a persona and once as a user-reference field. The persona entry was picked each time. Capture Customer Complaints stays Current User, the Service Representative who creates the case (CS-01).
- **F-14:** After import, check the Car Service invoice and charges views in case the Blueprint AI regenerated anything while Service charges had the wrong type (rows 23–24).
