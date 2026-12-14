# US-4 implementation: Retry a failed manufacturer sync and send the case to Service Exceptions

**Status:** Partially implemented
**Branch:** Sprint0-All (created, approved), unmerged, waiting for review and merge
**Application:** SC Orch (SCOrch:01.01.01) on omnicom.pegademo.com
**Date:** 2026-12-14
**Story:** [US-4](../User%20Stories.md) in Sprint0

## Acceptance criteria
| AC | Criterion (short) | Status | Rules created or changed | How |
|---|---|---|---|---|
| AC1 | A sync status other than success makes Confirm Manufacturer Sync retry the post a configured number of times | Done | Application Setting: SCOrch-ManufacturerVehicleServiceSystem MaxSyncRetries; Properties: ManufacturerSyncAttempts, ManufacturerSyncRetryAllowed; Data Transform: PostServiceRecordToManufacturer; Decision Table: ConfirmManufacturerSync; Flow: ServiceResolution_Flow | MCP |
| AC2 | When the retries are used up, the case changes stage to Service Exceptions and is assigned to the Service Center Supervisor | Done | Decision Table: ConfirmManufacturerSync; Flow: ServiceResolution_Flow (Change to Service Exceptions); Flow: ServiceExceptions_Flow (Assess Exception routing) | MCP |
| AC3 | A successful sync continues the case to resolution | Partly | Decision Table: ConfirmManufacturerSync; Flow: ServiceResolution_Flow | MCP |

What each criterion now does:
- **AC1:** each run of Post Service Record to Manufacturer (`PostServiceRecordToManufacturer`) adds 1 to `.ManufacturerSyncAttempts`. It then posts through `D_ManufacturerServiceRecordPost[ServiceCaseID, Attempt]`, so every attempt makes a new call, and sets `.ManufacturerSyncRetryAllowed` = attempts ≤ application setting `SCOrch-ManufacturerVehicleServiceSystem!MaxSyncRetries`. The setting is 3 in all five tiers, read with `D_pxGetApplicationSettingValue`, and the read was checked (returned "3"). `ConfirmManufacturerSync` returns **Retry** for any status other than Confirmed while a retry is allowed, and the Retry connector loops back to the Post step. With the default of 3, the record is posted at most 4 times: the first try plus 3 retries.
- **AC2:** when a retry is no longer allowed, the table returns its default **Exception**, and the ELSE connector runs the new step "Change to Service Exceptions" (`pxChangeToSpecifiedStage`, target `ALT1`). In that stage, `ServiceExceptions_Flow` starts with Assess Exception, now routed to the `SCOrch:ServiceCenterSupervisor` work queue (it was routed to Service Representative). The work queue exists, and the stage's existing Escalate Supervisor notification and Approve Exception step are unchanged.
- **AC3:** status **Confirmed** returns **Success** and the flow goes to its end, which completes Service Resolution, the resolution stage. It can only be seen working once the manufacturer endpoint exists (US-3 open items). Until then every post fails, and after the retries the case goes to Service Exceptions.

## Rules changed
| Rule type | Name | Class | Ruleset | Action |
|---|---|---|---|---|
| Application Setting | SCOrch-ManufacturerVehicleServiceSystem MaxSyncRetries | (application setting) | SCOrch_Branch_Sprint0-All:01-01-01 | Created |
| Property | ManufacturerSyncAttempts (Integer) | AxLu-SCOrch-Work-CarService | SCOrch_Branch_Sprint0-All:01-01-01 | Created |
| Property | ManufacturerSyncRetryAllowed (TrueFalse) | AxLu-SCOrch-Work-CarService | SCOrch_Branch_Sprint0-All:01-01-01 | Created |
| Data Transform | PostServiceRecordToManufacturer | AxLu-SCOrch-Work-CarService | SCOrch_Branch_Sprint0-All:01-01-01 | Updated (US-3 rule) |
| Decision Table | ConfirmManufacturerSync | AxLu-SCOrch-Work-CarService | SCOrch_Branch_Sprint0-All:01-01-01 | Updated (branch copy; the Blueprint had no rows) |
| Flow | ServiceResolution_Flow | AxLu-SCOrch-Work-CarService | SCOrch_Branch_Sprint0-All:01-01-01 | Updated (Decision1 branches, new Utility3 and END53) |
| Flow | ServiceExceptions_Flow | AxLu-SCOrch-Work-CarService | SCOrch_Branch_Sprint0-All:01-01-01 | Updated (branch copy; Assess Exception routing) |

Every save compiled. The flow was read back (Decision1: Success → END52, Retry → Utility2, ELSE → Utility3 → END53), and so was the decision table (2 rows, default Exception). The first flow update dropped the Success branch: the delete sentinel and the new entry shared one JSON key, so the delete won. A second update restored it, and the read-back confirms all three branches. The stale "may not be blank" warning on the Post step was cleared. The decision table update warns about a parameter type that was already in the Blueprint rule: "pyParametersParamType: does not have a value in the enumeration", which doesn't block anything.

## Playwright steps
None. All work went through the MCP.

## Decisions
- **What counts as success:** only status **Confirmed**, the manufacturer's acknowledgement. Pending, Sent and Failed are all retried. The Blueprint rule text says "Success and a manufacturer record ID is present". The record ID is not a column: if a record ID is needed with Confirmed, add a second condition.
- **Configurable count:** "a set number of times" is the number of **retries**, held in an application setting so each environment can change it without a rule change.
- **Retry immediately:** the Retry branch loops straight back to the Post step, with no wait. The story asks for no delay, and a timed retry would need a wait step or a queue processor.
- **Supervisor assignment:** the first Service Exceptions step (Assess Exception) goes to the supervisor work queue, as AC2 asks. Correct Service Issue still goes to Service Representative, as the Blueprint generated it.

## Open items
- **End-to-end test needs the endpoint:** until the BaseURL and authentication (US-3) are set, every post fails, so in dev every case reaches Service Exceptions after 4 attempts.
- **Type of the retry check:** `.ManufacturerSyncRetryAllowed` compares the integer attempt count with the setting's text value. It compiled and works for one-digit values. If the setting ever needs 10 or more, check the comparison, or read the setting into an Integer property first.
- **Status vocabulary:** confirm with the manufacturer which status means success (US-3 open item). If the API returns "Success", add it to row 1 or map it to Confirmed in `ManufacturerServiceRecord_Response`.
- **Draft mode:** `ServiceResolution_Flow` (and `VehicleIntake_Flow`) are still in draft mode, as the Blueprint generated them. Take them out of draft before testing outside dev.
- **Counter reset:** `ManufacturerSyncAttempts` is not reset when a case comes back from Service Exceptions into Service Resolution, so a re-post after correction goes straight to Exception if it fails again. Decide whether the exception path should reset it.

## PegaUnit tests
None exist (`run-pegaunits` for Sprint0-All: 0 passed, 0 failed).

## Testing
Manual test cases are not run by this skill. Run the US-4 test cases in [TestCases.md](../TestCases.md) after the branch is merged.
