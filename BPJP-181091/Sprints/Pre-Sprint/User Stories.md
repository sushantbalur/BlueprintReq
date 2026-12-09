# Pre-Sprint user stories: BPJP-181091 Car Service Center Management

- **Source review:** Revision1 ([analysis](../../Revisions/Revision1/analysis.md), [change log](../../Revisions/Revision1/change-log.md), [traceability](../../Revisions/Revision1/traceability.md))
- **Review date:** 2026-12-09 (the blueprint was approved for import)
- **Requirements:** branch `main` @ `429aad1a08243f3d443601e7a02195bd6154b203`

These stories cover every finding the Blueprint review left open: fixes the Blueprint UI can't make, and decisions that still need build work or business confirmation. They are planned for App Studio after the import.

| Story ID | Title | Priority | Area | Source findings |
|---|---|---|---|---|
| US-1 | Require Vehicle and Customer when a Car Service case is created | Should | Data model / views | F-05 |
| US-2 | Case-level SLAs, reminders and Supervisor escalation | Should | SLA | F-03, F-09 |
| US-3 | Connect the manufacturer REST resources to the integration steps | Could | Integration | F-10 (build part) |
| US-4 | Retry a failed manufacturer sync and send the case to Service Exceptions | Must | Case type | F-01 (build part) |
| US-5 | Confirm the Application Control Agent persona and the Summarize Findings AI step | Won't (this release) | Scope | F-13 |
| US-6 | Check the Car Service charge and invoice views after the type change | Could | Views | Review incident (change log rows 23–24) |

---

### US-1: Require Vehicle and Customer when a Car Service case is created
**User story:** As a Service Representative, I want Vehicle (VIN) and Customer to be required when I create a Car Service case, so that the manufacturer lookup, customer notices and child Repair Orders always have the data they need.

**Priority:** Should. F-05 is High.

**Source:** F-05. Requirements CM-5, G-10, BO-1.

**Pega context:** Car Service case type › Create stage › Create view. The fields are `Vehicle` (Vehicle data reference, with VIN) and `Customer` (Customer data reference).

**Acceptance criteria:**
1. **Given** a Service Representative on the Car Service Create view, **when** they submit without a Vehicle, **then** the form shows a required-field error and no case is created.
2. **Given** the same view, **when** they submit without a Customer, **then** the form shows a required-field error and no case is created.
3. **Given** a VIN and a Customer have been entered, **when** the case is submitted, **then** the case is created and Fetch Manufacturer Data runs with that VIN.

**Notes:** You chose to do this in App Studio. The review didn't check whether the Blueprint can mark creation fields as required.

---

### US-2: Case-level SLAs, reminders and Supervisor escalation
**User story:** As a Service Center Supervisor, I want overdue Car Service and Repair Order cases to remind the assignee and escalate to me, so that vehicles are returned within the agreed time.

**Priority:** Should. F-03 is High and F-09 is Medium.

**Source:** F-03 and F-09. Requirements SL-1, SL-2, BO-3, RO-03, G-4, G-5, G-6.

**Pega context:**
- Case-level service levels on Car Service (goal 2 days, deadline 3 days) and Repair Order (goal 1 day, deadline 2 days).
- The Blueprint already has step SLAs on Perform Repair Work, Conduct Road Test and Arrange Pickup Delivery.
- The persona to notify is Service Center Supervisor.

**Acceptance criteria:**
1. **Given** a Car Service case that is still open at its 2-day goal, **when** the goal passes, **then** the case urgency rises and the assignee is reminded every 4 hours until the case is resolved or reaches its deadline.
2. **Given** a Car Service or Repair Order case that reaches its deadline, **when** the deadline passes, **then** the Service Center Supervisor (by persona, not only "Manager") is notified and can see the case in the overdue report.
3. **Given** a Repair Order created under a Car Service, **when** its deadline is set, **then** it ends at least 1 day before the parent Car Service deadline. Alternatively, the parent deadline is adjusted to fit, and that rule is documented.

**Notes:**
- The Blueprint has no case-level SLA or repeat interval.
- The Notify options on a step don't include personas.
- This story depends on the "Overdue Vehicles by SLA Status" report (F-08, already in the Blueprint).

---

### US-3: Connect the manufacturer REST resources to the integration steps
**User story:** As a Service Representative, I want vehicle, owner and service history data loaded automatically from the manufacturer, and the finished service record posted back, so that I don't re-key manufacturer data.

**Priority:** Could. F-10 is Medium, and the resource part is already fixed.

**Source:** F-10 (build part). Requirements BO-1, BO-4, CS-02, CS-26, G-3.

**Pega context:** The Manufacturer Vehicle Service System has four resources: Vehicle, Customer, Service History (added in this review) and Service Record. Two Car Service steps use them:
- **Fetch Manufacturer Data:** GET Vehicle, Customer and Service History.
- **Post Service Record to Manufacturer:** POST Service Record.

**Acceptance criteria:**
1. **Given** a Car Service case with a VIN, **when** Fetch Manufacturer Data runs, **then** Vehicle, Customer and Previous service history are filled in from the connector responses.
2. **Given** a completed service, **when** Post Service Record to Manufacturer runs, **then** the record is sent and Manufacturer synchronization status shows the response.
3. **Given** the manufacturer API returns an error, **when** either step runs, **then** the error is logged and the case follows the failure path in US-4.

**Notes:** The Blueprint only defines the resources. It links steps to them in description text only, so the connectors and data pages must be built in App Studio.

---

### US-4: Retry a failed manufacturer sync and send the case to Service Exceptions
**User story:** As a Service Center Supervisor, I want a failed write-back to the manufacturer to be retried and then sent to Service Exceptions, so that no Car Service case resolves without the manufacturer getting the service record.

**Priority:** Must. F-01 is Critical; the decision step was added in the Blueprint.

**Source:** F-01 (build part). Requirements BO-4, CS-26, INT-2, G-2.

**Pega context:**
- Car Service case type › the "Confirm Manufacturer Sync" Decision step, after Post Service Record to Manufacturer.
- Its business rule is in the Blueprint.
- The case moves to the Service Exceptions stage.

**Acceptance criteria:**
1. **Given** Manufacturer synchronization status is not "Success", **when** Confirm Manufacturer Sync runs, **then** the post is retried a set number of times. The number is set in configuration.
2. **Given** the retries are used up, **when** the decision runs again, **then** the case changes stage to Service Exceptions and is assigned to the Service Center Supervisor.
3. **Given** the sync succeeds, **when** the decision runs, **then** the case continues to resolution.

**Notes:** The Blueprint can't model the retry loop or the Change Stage action. This story depends on US-3.

---

### US-5: Confirm the Application Control Agent persona and the Summarize Findings AI step
**User story:** As the product owner, I want to confirm with the business whether the Application Control Agent persona and the Summarize Findings AI step are wanted, so that scope and licensing are clear before the build.

**Priority:** Won't (this release) unless the business confirms. F-13 is Low.

**Source:** F-13 (scope).

**Pega context:**
- The Application Control Agent persona is a Blueprint default.
- Summarize Findings is an AI agent step in the Repair Order case type.

**Acceptance criteria:**
1. **Given** the business has reviewed the scope, **when** they decide, **then** the decision (keep or remove each item) is recorded in the requirements repo.
2. **Given** an item is removed, **when** the application is built, **then** that persona or step isn't in the application.

**Notes:** The review accepted keeping both for now.

---

### US-6: Check the Car Service charge and invoice views after the type change
**User story:** As a Service Representative, I want the charges and invoice screens to show service charges correctly, so that customers are billed correctly.

**Priority:** Could.

**Source:** A review incident, change log rows 23–24. Related finding F-14.

**Pega context:**
- Car Service › the `Service charges` field: Service Charge, embedded, Multiple.
- The views that show charges and the consolidated invoice.

**Acceptance criteria:**
1. **Given** the imported application, **when** the Car Service charge and invoice views are opened, **then** Service charges appears as a list of Service Charge rows with their subfields, including Service task as a Service Task reference.
2. **Given** a case with several service charges, **when** the invoice is calculated, **then** Consolidated invoice amount includes every service charge and every resolved repair charge.

**Notes:** During the review, `Service charges` was briefly saved as a single Service Task reference and then reverted. The Blueprint AI may have regenerated views in that window.
