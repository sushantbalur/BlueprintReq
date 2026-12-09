# Change log – BPJP-181091 (Revision1)

| # | Finding | Change | Result |
|---|---|---|---|
| 1 | F-02 | Car Service: added a primary stage "Quality Verification" and moved it before Billing Fulfillment. Moved the steps Conduct Road Test and Confirm Service Outcome into it from Service Resolution. | Applied. After a reload the Summary shows the order … Repair Consolidation → Quality Verification → Billing Fulfillment → Service Resolution. |
| 2 | F-07 | Car Service › Billing Fulfillment › Approve Invoice: Route To changed from Service Representative to Service Center Supervisor. | Applied. After a reload the step dialog shows Route To = Service Center Supervisor. |
| 3 | F-08 | Car Service › Reports: added "Overdue Vehicles by SLA Status" (count of open cases with Overdue monitoring indicator = true, by SLA status and stage). | Applied. The report is listed on the Reports tab after a reload. |
| 4 | F-01 | Car Service › Service Resolution: added the Decision step "Confirm Manufacturer Sync" after Post Service Record to Manufacturer. Its description: on success, resolve; on failure, retry up to 3 times, then go to Service Exceptions and notify the Supervisor. Added the matching business rule "Confirm Manufacturer Sync" and linked it to the step. | Applied. After a reload the Summary shows the step as the last one in Service Resolution, and the rule appears in Business Rules. |
| 5 | F-04 | No change. Opened Case Data Model › field Actions › Edit (read-only, then Cancel) for all six embedded types: Customer Complaint 16 fields, Vehicle Inspection 17, Service History 13, Service Charge 10, Repair Charge 22, Road Test Result 11. | Finding withdrawn as a false positive: the Summary page and Application Data do not show embedded data. |
| 6 | F-03 (partial) | Step SLAs. In the SLA tab, the maximum time is added to the target ("<target> + <value>"). Repair Order › Perform Repair Work: target 1 day + 1 day = 2-day deadline. Car Service › Conduct Road Test and Arrange Pickup Delivery: target 4 hours + 4 hours = 8-hour deadline each. The "If the goal isn't met" and "If the deadline is missed" actions (urgency, Notify, Transfer Assignment) were left at None. | Applied. After a reload each SLA tab shows the values: Perform Repair Work 1 Days + 1 Days; Conduct Road Test and Arrange Pickup Delivery 4 Hours + 4 Hours. |
| 7 | F-03 / F-09 (SLA actions) | Repair Order › Perform Repair Work: goal not met → Notify Manager; deadline missed → Notify Manager and Transfer Assignment to Service Center Supervisor. | Applied. After a reload the SLA tab shows Manager selected and deadline Transfer = Service Center Supervisor. |
| 8 | F-03 / F-09 (SLA actions) | Car Service › Conduct Road Test and Arrange Pickup Delivery: deadline missed → Transfer Assignment to Service Center Supervisor. No Notify, because the Notify list on these steps offers only "Assignee", not "Manager" (tried twice). The user chose transfer only. | Applied. After a reload both SLA tabs show deadline Transfer = Service Center Supervisor, Notify empty, goal Transfer None. |
| 9 | F-06 (routing) | Repair Order › Receive Repair Details: Route To Current User → Technician (RO-01). | Applied. Read back as Technician after a reload. |
| 10 | F-06 (routing) | Repair Order › Request Correction: Technician → Service Center Supervisor (RO-21). | Applied. Read back after a reload. |
| 11 | F-06 (routing) | Repair Order › Review Recovery Plan: Current User's Manager → Service Center Supervisor (RO-26). | Applied. Read back after a reload. |
| 12 | F-06 (routing) | Car Service › Conduct Road Test: Technician → Service Representative (CS-22). | Applied. Read back after a reload. |
| 13 | F-06 (routing) | Car Service › Arrange Pickup Delivery: Customer → Service Representative (CS-24). | Applied. Read back after a reload. |
| 14 | F-06 (routing) | Car Service › Assess Exception: Service Center Supervisor → Service Representative (CS-27). | Applied. Read back after a reload. |
| 15 | F-06 (routing) | Car Service › Correct Service Issue: Technician → Service Representative (CS-29). | Applied. Read back after a reload. |
| 16 | F-06 (routing) | Car Service › Approve Exception: Current User's Manager → Service Center Supervisor (CS-30). | Applied. Read back after a reload. Capture Customer Complaints stays Current User: the Service Rep who creates the case (CS-01). |
| 17 | F-05 | No change in the Blueprint. The user decided to leave it to App Studio: make Vehicle (VIN) and Customer required on the Car Service Create view after import. | Deferred to the App Studio build. |
| 18 | F-13 | No change in the Blueprint. The user accepted the recommendation to keep the Application Control Agent persona and the Summarize Findings AI step. | Kept; confirm with the business before build. |
| 19 | F-10 | Data & Integrations › Manufacturer Vehicle Service System: added resource Service History (13 fields, generated from sample JSON). | Applied; verified after reload. |
| 20 | F-11 | Data & Integrations › Customer: deleted Average Order Value, Cart Abandonment Rate, Preferred Product Brands (22 → 19 fields). | Applied; verified after reload. |
| 21 | F-12 | Car Service › Case Data Model › Manufacturer: Text → Manufacturer (Data, Single). | Applied; verified after reload. |
| 22 | F-14 | Embedded Repair Charge › Damaged part: Text → Repair Part (Single). | Applied; verified after reload. |
| 23 | (error) | Car Service › Service charges accidentally saved as Service Task (Data, Single) during F-14. | Reverted in row 24. |
| 24 | (revert) + F-14 | Car Service › Service charges restored to Service Charge (Multiple); embedded Service Charge › Service task: Text → Service Task (Single). | Applied; verified after reload. |
| 25 | F-14 | Embedded Vehicle Inspection › Damaged parts identified: Text → Repair Part (List). | Applied; verified after reload. |

Side effect: the new stage took over the "wait for a user action" flag from Service Resolution. The Summary now shows that flag on Quality Verification, which is reasonable because the road test is a user action.

Note on F-01: the Blueprint records the routing as a decision step and a business rule. The retry, and the actual change to the Service Exceptions stage, still have to be built in App Studio as a Change Stage action and a retry on the Connect-REST call.

Note on F-03: Blueprint SLAs apply to single steps only. The case-level SLAs (Car Service 2d/3d, Repair Order 1d/2d) and the passed-goal reminder to the Supervisor every 4 hours remain App Studio build items. The step SLA dialog offers goal and deadline actions (urgency increase, Notify, Transfer Assignment); they were left unset pending a decision.

- F-06 note: the Route To list shows "Technician" twice, once as a persona and once as a user-reference field of the same name. The persona entry was picked each time.
