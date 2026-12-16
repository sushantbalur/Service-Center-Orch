# Sprint1 execution plan (BPJP-181091)

**Date:** 2026-12-15
**Application:** SCOrch:01.01.01 on omnicom.pegademo.com
**Scope:** The fully implementable Sprint1 stories: US-1, US-2, US-3, US-4, US-7 and US-8. The run was started as `Sprint 1 --app SCOrch`. That was read as the folder `Sprint1` with no story number, because no folder `Sprint` exists. After the feasibility analysis the user chose "Fully buildable only". US-5, US-6, US-9 and US-10 are left for a later run.
**Pega branch:** `Sprint1-All`, to be created with `D_pxCreateBranchAndAddToTopApplication` and added to SC Orch after the user approved it. The only branch on the application was `Sprint0-All`, which is unmerged and also the branch preference. It was not used, as the branching rules say. The branch stays unmerged for team review.

## Dependencies
| Story | Needs | Kind | Reason |
|---|---|---|---|
| US-2 | US-1 | Explicit | Sprint header: "US-2 needs US-1". The service returns the US-1 manufacturer vehicle record. |
| US-3 | US-2 | Explicit | Sprint header: "US-3 needs US-2". The connector, BaseURL and authentication profile point to the US-2 service. |
| US-4 | US-3 | Explicit | Sprint header: "US-4 needs US-3 (same service package and authentication)". |
| US-9 | US-5 | Explicit | Sprint header: "US-9 needs US-5". The report goes on the Supervisor portal that US-5 sets up. |
| US-4 | US-5 | Inferred | AC2 ends with the case "assigned to the Service Center Supervisor". Testing it needs the Supervisor operator and work queue from US-5. |
| US-6 | US-8 | Inferred | AC1 shows the customer's email and phone. US-8 settles the Customer fields to one source each and fills the phone number (AC3). |
| US-7 | US-8 | Inferred | US-7 adds a Contact reference on `AxLu-SCOrch-Data-Contact`. US-8 first gives the Customer and Contact fields one source each. |
| US-10 | US-4 | Inferred | AC2 (counter reset) and AC4 (retry limit of 10 or more) change the retry check. They can only be exercised with US-4's forced-failure switch. |

No edge between US-6 and US-3. The vehicle fields US-6 shows already exist in the application's vehicle data, and they don't need the manufacturer service. No other pair shares a rule, class or result.

## Order
| Wave | Stories |
|---|---|
| 1 | US-1, US-5, US-8 |
| 2 | US-2, US-6, US-7, US-9 |
| 3 | US-3 |
| 4 | US-4 |
| 5 | US-10 |

**Final order, whole sprint:** US-1, US-5, US-8, US-2, US-6, US-7, US-9, US-3, US-4, US-10.
**Order for this run:** US-1, US-8, US-2, US-7, US-3, US-4.

## Feasibility analysis (before any change in Pega)
| Story | Verdict | Blocking criteria | Blocker | What would unblock it |
|---|---|---|---|---|
| US-1 | Fully implementable | – | The MCP can't provision the data table or add data records. The data type and the 6 seed rows are made in App Studio (Playwright). | – |
| US-2 | Fully implementable | – | Service REST, service package, service operator and access group have no Infinity Authoring rule skill, so they are built in Dev Studio (Playwright). The user types the service operator's password and runs the AC5 curl call with their own credentials. | The user signs in and types credentials. |
| US-3 | Fully implementable | – | The authentication profile, the `Data-IntegrationSystem` record and Test Connectivity are done in Dev Studio (Playwright), and the user types the credentials. Open decision on the flow order (see User choices). | Decision taken: default. |
| US-4 | Fully implementable | AC2, for testing | Same Playwright needs as US-2. AC2 needs the Supervisor work queue and operator from US-5, which is out of this run. | Build US-5. |
| US-5 | Partially implementable | AC3 | Operators, access groups, work queues, persona and portals have no MCP skill (Playwright, user-typed passwords). The GenAI licence for Summarize Findings is unconfirmed (Sprint0 US-5 open item). | Confirm the GenAI licence. |
| US-6 | Partially implementable | AC3 | Product Owner choice: set "Car service name" or remove it. | Decision (default accepted, see below). |
| US-7 | Fully implementable | – | AC2 "to be confirmed in the build": the Contact list offers only the chosen customer's contacts. | – |
| US-8 | Fully implementable | – | Find References and Guardrails (AC1, AC5) run in Dev Studio (Playwright). | – |
| US-9 | Partially implementable | AC3 | Product Owner choice: Repair Orders in or out of the report. | Decision (default accepted, see below). |
| US-10 | Partially implementable | AC2, AC3 | Product Owner choices: counter reset and reminder mechanism. | Decisions (defaults accepted, see below). |

**Risks across the sprint:**
- Sprint0 is not merged. The connectors, `VehicleIntake_Flow`, `ServiceResolution_Flow`, `ServiceExceptions_Flow` and `CreateForm_Default` exist only in `Sprint0-All`. Changes to them in `Sprint1-All` mean `Sprint0-All` must be merged first. If the platform refuses to copy a rule from one branch into another, that change is marked Blocked.
- Much of US-2, US-3 and US-4 is Dev Studio work through Playwright.

## User choices
- **Scope:** "Fully buildable only", that is US-1, US-2, US-3, US-4, US-7 and US-8. US-5, US-6, US-9 and US-10 wait for a later run. US-4 AC2 stays untestable until US-5 is built.
- **Decisions:** the user accepted all five proposed defaults. Each is recorded as an assumed decision for the Product Owner to confirm at review.
  1. US-3: Fetch Manufacturer Data runs before Capture Customer Complaints (applies to this run).
  2. US-6 AC3: Car service name is set to `<Model> – <Customer name>` (later run).
  3. US-9 AC3: Repair Orders stay out of the Overdue Vehicles report (later run).
  4. US-10 AC2: the retry counter resets when a case comes back from Service Exceptions (later run).
  5. US-10 AC3: a job scheduler sends a reminder every 4 hours between the goal and the deadline (later run).
- **Branch:** create `Sprint1-All`.

## Run 2026-12-15: US-3 (`/pega-implement-userStory Sprint1 US-3 --app ScOrch`)
- **Scope:** US-3 only; prerequisites US-1 and US-2 already Implemented.
- **Branch:** existing `Sprint1-All` (branching rules: Sprint<N>-All preferred).
- **Feasibility:** fully implementable, no blockers. The authentication profile and Test Connectivity were done in Dev Studio; the user typed the service password.
- **Decision applied:** Fetch Manufacturer Data runs before Capture Customer Complaints (default 1 above).
- **Result:** see [US-3](US-3.md).

## Run 2026-12-15: US-4 (`proceed with US-4`)
- Scope: US-4 only, branch Sprint1-All (existing). Feasibility: fully implementable; AC2's supervisor operator is US-5.
- Result: **Implemented**. Cases C-191039 (Confirmed → resolved), C-191040 (Failed → 4 posts → Service Exceptions, supervisor work queue), C-191041 (FailTimes:2 → confirmed on attempt 3).
- Fixes found during testing: optimized columns on the fully exposed record table; API role access to ServiceHistory and Pega-Setting; Rollback of the pending operator save; removal of the cached setting page in pooled service requestors.
- Switch restored to Confirmed. Details and open items: [US-4.md](US-4.md).
- Remaining in Sprint 1: US-7 (US-3 AC2 check and US-8 partial items open).

## Run 2026-12-15: US-7 (`proceed with US-7`)
- Scope: US-7 only, branch Sprint1-All. Feasibility: customers and contacts were not linked in the sample data. User choices: fill Customer links (Primary Contact / Related Contacts); AC2 shows only the customer's contacts.
- Result: **Implemented**. Case C-191042 defaulted to the primary contact; C-191043 (customer without one) stayed empty; the Contact list is filtered by customer.
- Open: Related Contacts page list is not stored by the customer table (list shows the primary contact only); two leftover rules to delete before merge. Details: [US-7.md](US-7.md).
- All Sprint 1 stories in scope (US-1, 2, 3, 4, 7, 8) have now been run; US-3 AC2 check and US-8 partial items remain open.
