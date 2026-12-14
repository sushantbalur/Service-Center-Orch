# US-1 implementation: Require Vehicle and Customer when a Car Service case is created

**Status:** Partially implemented
**Branch:** Sprint0-All (created, approved), unmerged, waiting for review and merge. AC1 and AC2 were built earlier in branch BP-51, which is already merged into SCOrch 01-01-02.
**Application:** SC Orch (SCOrch:01.01.01) on omnicom.pegademo.com
**Date:** 2026-12-14
**Story:** [US-1](../User%20Stories.md) in Sprint0

## Acceptance criteria
| AC | Criterion (short) | Status | Rules created or changed | How |
|---|---|---|---|---|
| AC1 | Submitting the Create view without a Vehicle shows a required-field error | Done | View: Create (AxLu-SCOrch-Work-CarService), in base SCOrch 01-01-02 | MCP (earlier, branch BP-51, merged) |
| AC2 | Submitting the Create view without a Customer shows a required-field error | Done | View: Create (AxLu-SCOrch-Work-CarService), in base SCOrch 01-01-02 | MCP (earlier, branch BP-51, merged) |
| AC3 | With a VIN and a Customer, the case is created and Fetch Manufacturer Data runs with that VIN | Partly | Flow: VehicleIntake_Flow; Data Transform: FetchManufacturerData (both under US-3) | MCP (US-3) |

What each criterion now does:
- **AC1 / AC2:** the Car Service `Create` view has two `ObjectReference` fields, Vehicle (`D_VehicleList`, shows the VIN) and Customer (`D_CustomerList`, shows the customer name), both with `required: true`. Read back from the base rule (`get-rule`, full), and no branch change was needed.
- **AC3:** the step that runs Fetch Manufacturer Data (`VehicleIntake_Flow`, Utility1) now calls `FetchManufacturerData` with `.Vehicle.VehicleIdentificationNumber` (see [US-3](US-3.md)). In the Blueprint's flow it runs **after** the first intake step (Capture Customer Complaints), not right at creation. It returns no data until the manufacturer endpoint is set (US-3 open items).

## Rules changed
None in this run. The Create view changes for AC1 and AC2 are already in base SCOrch 01-01-02 (from branch BP-51). The AC3 wiring is listed in [US-3](US-3.md).

## Playwright steps
None.

## Decisions
- The intake order (Capture Customer Complaints, then Fetch Manufacturer Data) was left as the Blueprint generated it. Moving the fetch to right after creation changes the process, which is outside this story's scope.

## Open items
- **AC3 timing:** if Fetch Manufacturer Data should run before the first intake step, so the representative sees manufacturer data while capturing complaints, move Utility1 ahead of AssignmentSF1 in `VehicleIntake_Flow`. That is a business decision.
- **AC3 data:** depends on the US-3 open items (endpoint URL, authentication profile, live D_Vehicle and D_Customer).
- The required checks run on the Constellation client and in DX API validation of the Create view. Run TestCases.md US-1 to confirm that no case is created.

## PegaUnit tests
None exist (`run-pegaunits` for Sprint0-All: 0 passed, 0 failed).

## Testing
Manual test cases are not run by this skill. Run the US-1 test cases in [TestCases.md](../TestCases.md) after the branch is merged.

## Defect fix (2026-12-14): Create stage not shown, intake incomplete
**Cause:** the Create stage flow `CreateForm_Default` went straight from Start to End with no step, so the Create view (required Vehicle and Customer) was never shown. Cases went into Vehicle Intake with no VIN or Customer, and Fetch Manufacturer Data had nothing to look up. Separately, `VehicleIntake_Flow` was still in draft mode.

| Rule | Branch key | Change |
|---|---|---|
| Flow CreateForm_Default | `#20261214T142401.262 GMT` | Added the "Create" step (flow action `Create`, Create view): Start → Create → End |
| Flow VehicleIntake_Flow | `#20261214T110022.494 GMT` | Draft mode off; blank parameter holder on Fetch Manufacturer Data filled in |

**Checked with test case C-191029 (through the DX API):**
- Create showed Vehicle and Customer, both required.
- Submitted with VIN WBADT43452G297186 and Customer CUS-847291 → Vehicle Intake → Capture Customer Complaints.
- Fetch Manufacturer Data loaded the full Vehicle (Camry, 2019) and Customer (`pyFullName`, `pyEmail1`, `pyTIN`, `pyHomeStreet` filled) → Vehicle Assessment.
- Observation: `pyPhoneNumber` is empty for the Customer test data; the source column holds no phone numbers.
