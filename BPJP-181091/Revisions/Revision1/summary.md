# Blueprint review: BPJP-181091 Car Service Center Management (Revision1)

**Status: 🚀 Imported.**

- Requirements: `BPJP-181091/Req-Docs` on `main` @ `429aad1`
- Blueprint: https://www.pega.com/blueprint/BPJP-181091/summary
- Review branch: `blueprint-review/BPJP-181091-Revision1-20261209-142853`
- Blueprint files: `BPJP-181091-Revision1.pdf`, `BPJP-181091-Revision1.blueprint`
- Reviewed: 2026-12-09
- Imported: 2026-12-10 into SC Orch (https://omnicom.pegademo.com/prweb), import-result2.md

## Outcome
| Result | Findings |
|---|---|
| Fixed in the Blueprint | F-01, F-02, F-06, F-07, F-08, F-10, F-11, F-12, F-14 |
| Partly fixed (rest in App Studio) | F-03, F-09 |
| Deferred to App Studio | F-05 |
| Accepted as is | F-13 |
| Withdrawn | F-04 |
| Still open | – |

Open by severity: Critical 0 · High 2 · Medium 1 · Low 0

## Changes made in the Blueprint
- **F-01:** "Confirm Manufacturer Sync" Decision step and business rule.
- **F-02:** Quality Verification stage before Billing Fulfillment.
- **F-03:** Step SLAs, plus goal and deadline actions, on three steps.
- **F-06:** Route To fixed on eight human steps to match the BRD actors.
- **F-07:** Approve Invoice routed to the Service Center Supervisor.
- **F-08:** "Overdue Vehicles by SLA Status" report.
- **F-09:** Deadline escalation to the Service Center Supervisor on three steps.
- **F-10:** Service History resource added to the Manufacturer Vehicle Service System.
- **F-11:** Three retail fields removed from Customer.
- **F-12:** Manufacturer is now a typed reference.
- **F-14:** Typed references on the Repair Charge, Service Charge and Vehicle Inspection subfields.

25 changes in total are listed in `change-log.md`, including one mistaken save that was reverted.

## App Studio work after import
- **F-05 (US-1):** Make Vehicle (VIN) and Customer required on the Car Service Create view.
- **F-03 / F-09 (US-2):** Case-level SLAs, the 4-hour reminder and Supervisor notification by persona.
- **F-10 (US-3):** Bind the REST connectors to Fetch Manufacturer Data and Post Service Record.
- **F-01 (US-4):** Retry the manufacturer sync, and change stage to Service Exceptions when it fails.
- **F-13 (US-5):** Confirm with the business that the Application Control Agent persona and the Summarize Findings AI step are wanted.
- **F-14 (US-6):** Check the Car Service charges and invoice views (change-log rows 23–24).

## Files
| File | Content |
|---|---|
| `analysis.md` | Findings, severity and status |
| `traceability.md` | Requirement coverage |
| `change-log.md` | Every change made in the Blueprint |
| `review-status.json` | Approval and open findings (read by pega-blueprint-import) |
| `summary.md` | This file |
| [`Sprints/Sprint0/User Stories.md`](../../Sprints/Sprint0/User%20Stories.md) | 6 user stories (US-1 to US-6) for open findings |

Transient working files (blueprint snapshot, raw page text, screenshots) were removed after the review and are not committed.

🤖 Generated with [Claude Code](https://claude.com/claude-code)
