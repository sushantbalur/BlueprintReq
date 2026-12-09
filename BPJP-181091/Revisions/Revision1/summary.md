# Blueprint review: BPJP-181091 Car Service Center Management (Revision 1)

**Status: ✅ Approved for import.**
Requirements: `BPJP-181091/Req-Docs` on `main` @ `429aad1`.
Blueprint: https://www.pega.com/blueprint/BPJP-181091/summary

## Outcome
| Result | Findings |
|---|---|
| Fixed in the Blueprint | F-01, F-02, F-06, F-07, F-08, F-10, F-11, F-12, F-14 |
| Partly fixed (rest in App Studio) | F-03, F-09 |
| Deferred to App Studio | F-05 |
| Accepted as is | F-13 |
| Withdrawn | F-04 |

No Critical findings are open.

## Changes made in the Blueprint
- **F-01:** "Confirm Manufacturer Sync" Decision step and business rule.
- **F-02:** Quality Verification stage.
- **F-03:** step timers, plus goal and deadline actions on three steps.
- **F-06:** Route To fixed on eight human steps to match the BRD actors.
- **F-07:** Approve Invoice routed to the Service Center Supervisor.
- **F-08:** "Overdue Vehicles by SLA Status" report.
- **F-10:** Service History resource added to the Manufacturer Vehicle Service System.
- **F-11:** three retail fields removed from Customer.
- **F-12:** Manufacturer is now a typed reference.
- **F-14:** typed references on the Repair Charge, Service Charge and Vehicle Inspection subfields.

All 25 changes, one of them a mistaken save that was reverted, are listed in `change-log.md`. Each App Studio item below is also a user story in `Sprints/Pre-Sprint/User Stories.md`.

## App Studio work after import
- **F-03 / F-09:** case-level SLAs, the 4-hour reminder, and Supervisor notification by persona.
- **F-05:** make Vehicle (VIN) and Customer required on the Car Service Create view.
- **F-01:** retry the manufacturer sync, and add a Change Stage path when it fails.
- **F-10:** bind the REST connectors (Vehicle, Customer, Service History, Service Record) to Fetch Manufacturer Data and Post Service Record.
- **F-13:** confirm with the business that the Application Control Agent persona and the Summarize Findings AI step are wanted.
- **Check:** the Car Service invoice and charges views. The Service charges field was briefly the wrong type during review, then reverted; see change-log rows 23–24.

## Files
`analysis.md` · `traceability.md` · `change-log.md` · `review-status.json` · `summary.md` (this file)

Open findings as user stories: [`Sprints/Pre-Sprint/User Stories.md`](../../Sprints/Pre-Sprint/User%20Stories.md), 6 stories (US-1 to US-6) covering F-01 (build part), F-03, F-05, F-09, F-10 (build part), F-13 and the Service charges view check.

Transient working files (blueprint snapshot, raw page text, screenshots) were removed after the review and are not committed.

🤖 Generated with [Claude Code](https://claude.com/claude-code)

