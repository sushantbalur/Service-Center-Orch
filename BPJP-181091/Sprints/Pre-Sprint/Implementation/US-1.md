# US-1 implementation: Require Vehicle and Customer when a Car Service case is created

**Status:** Blocked
**Change request:** None. No rule was changed, so no branch was created; the application's rules are in branch BP-51 (created by the Blueprint import).
**Application:** SCOrch:01.01.01 on omnicom.pegademo.com
**Date:** 2026-12-14
**Story:** [US-1](../User%20Stories.md) in Pre-Sprint

## Acceptance criteria
| AC | Criterion (short) | Status | Rules created or changed | How |
|---|---|---|---|---|
| AC1 | No Vehicle: required-field error, no case created | Partly | None. View `CaptureCustomerComplaints` (AxLu-SCOrch-Work-CarService) already has Vehicle `required: always` | MCP (read only) |
| AC2 | No Customer: required-field error, no case created | Partly | None. Same view already has Customer `required: always` | MCP (read only) |
| AC3 | VIN and Customer given: case created, Fetch Manufacturer Data runs with that VIN | Blocked | None | MCP (read only) |

## Rules changed
| Rule type | Name | Class | Ruleset | Action |
|---|---|---|---|---|
| – | None | – | – | – |

Rules read: case type `pyDefault`, flow `VehicleIntake_Flow` (label Receive Vehicle), view `CaptureCustomerComplaints`, harness `pyCreate`, all in AxLu-SCOrch-Work-CarService, ruleset SCOrch_Branch_BP-51.

## Playwright steps
None. All work went through the MCP.

## Decisions
- **The story's Pega context does not match the application.** It names "Create stage › Create view". Car Service has no Create stage and no Create view: `pyCreateCaseView` is the default `pyCreate` harness, and the first stage, Vehicle Intake, is the initialization stage. Its first step, the "Capture Customer Complaints" assignment, is where Vehicle and Customer are entered.
- **The required-field part is already met.** On that view both fields are `required: true` (`pyRequiredOption: always`), so submitting without either shows a required-field error. No change was needed.
- **"No case is created" was not built.** The case is created before the first form opens, so an empty submit cannot prevent creation in the current design. Meeting this needs a Create stage with a creation view collecting Vehicle and Customer before the case is saved. That restructures the Blueprint-generated lifecycle, so it was left for a decision rather than built on the skill's own judgment.
- **AC3 was not built.** It depends on US-3: the "Fetch Manufacturer Data" utility shape (`Utility1` in `VehicleIntake_Flow`) runs `pzRunDataTransform` with no data transform set (rule warning "This field may not be blank"), so it cannot pass the VIN anywhere yet. US-1 does not list this dependency.

## Open items
- Decide: add a Create stage and creation view to Car Service (Vehicle and Customer required, case saved only on submit), or change AC1/AC2 to "the first form shows a required-field error and the case cannot proceed". Then re-run `/implement-user-story Pre-Sprint 1`.
- Add "Depends on US-3" to US-1 in `User Stories.md` (AC3 needs the manufacturer connector and data transform).
- Branch to use for builds: the application rules sit in branch BP-51. Confirm whether story work goes into BP-51 or a new branch per story.
- `VehicleIntake_Flow` is still in draft mode (rule warning "Flow in draft mode").

## Testing
Not done by this skill. Run the US-1 test cases in [TestCases.md](../TestCases.md) once the open items are resolved and the change is in place.
