# US-2 implementation: Offer "Denting and Painting" in the Vehicle Intake service task list

**Status:** Implemented
**Branch:** Sprint2-All (existing, approved), unmerged, waiting for review and merge
**Application:** SCOrch:01.01.01 on omnicom.pegademo.com
**Date:** 2026-12-22
**Story:** [US-2](../User%20Stories.md) in Sprint2

## Acceptance criteria
| AC | Criterion (short) | Status | Rules created or changed | How |
|---|---|---|---|---|
| AC1 | Denting and Painting appears with existing service tasks | Done | Local data instance: Denting and Painting (AxLu-SCOrch-Data-ServiceTask) | D_ServiceTaskList returns six records, including the new record. |
| AC2 | Record has description, TaskType, Requested status and zero defaults | Done | Property: TaskType (AxLu-SCOrch-Data-ServiceTask); local data instance | TaskType prompt list and D_ServiceTaskList readbacks confirm the requested values. |
| AC3 | Selection saves on the case and appears in Service tasks | Done | Existing ServiceTasks selection uses D_ServiceTaskList and .pyGUID | Smoke-tested Car Service C-194074: selected the record, submitted Capture Customer Complaints, and verified it in the Service tasks tab. |
| AC4 | New record is packaged for deployment | Done | Existing Product rule: SCOrch 01.01.01 | Full rule readback confirms pyIncludeDataTableInstances=true for the application. |

## Rules changed
| Rule type | Name | Class | Ruleset | Action |
|---|---|---|---|---|
| Property | TaskType | AxLu-SCOrch-Data-ServiceTask | SCOrch_Branch_Sprint2-All:01-01-01 | Updated; added prompt-list value "Denting and Painting". |
| Data instance | Denting and Painting | AxLu-SCOrch-Data-ServiceTask | Local data table | Created; pyGUID `9a7ea654-48df-4097-a4db-e951dfa2c8ba`. |

## Playwright steps
- In App Studio's Service Task record editor, used the visible `+ Add record` action on the populated draft row to persist the record. Verified the sixth row through `D_ServiceTaskList`.
- In the SCOrch Work Portal, created smoke-test case `C-194074` with VIN `KMHEC4A46EU547892` and customer Hiroshi Tanaka, selected Denting and Painting in Capture Customer Complaints, and submitted. The case advanced to Record Inspection Findings; the Service tasks tab showed one row with the expected name, zero charge, Requested status, and Task type.

## Decisions
- Used the story's example description, `Repair dents and repaint damaged body panels`.
- ServiceCharge and EstimatedDuration remain `0` as specified in the story until business values are confirmed.
- The existing SCOrch 01.01.01 Product rule includes data-table instances (`pyIncludeDataTableInstances=true`), so no Product rule change was required for deployment packaging.

## Open items
- Run the documented US-2 test cases after the Pega branch is merged. Smoke-test case `C-194074` remains open at Record Inspection Findings; the team may close or complete it as appropriate.

## PegaUnit tests
No PegaUnit tests were found for `AxLu-SCOrch-Data-ServiceTask`; none were run.

## Testing
The focused smoke test above was run. Run the documented US-2 test cases in [TestCases.md](../TestCases.md) after the branch is merged.
