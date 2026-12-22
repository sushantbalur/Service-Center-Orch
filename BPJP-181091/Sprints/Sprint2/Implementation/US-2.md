# US-2 implementation: Offer "Denting and Painting" in the Vehicle Intake service task list

**Status:** Blocked
**Branch:** Sprint2-All (existing, approved), unmerged, waiting for review and merge
**Application:** SCOrch:01.01.01 on omnicom.pegademo.com
**Date:** 2026-12-22
**Story:** [US-2](../User%20Stories.md) in Sprint2

## Acceptance criteria
| AC | Criterion (short) | Status | Rules created or changed | How |
|---|---|---|---|---|
| AC1 | Denting and Painting appears with existing service tasks | Blocked | None | No Pega record was added; the list remains unchanged. |
| AC2 | Record has description, TaskType, Requested status and zero defaults | Blocked | None | TaskType and the local service-task record were not changed. |
| AC3 | Selection saves on the case and appears in Service tasks | Blocked | None | The item is not available to select. |
| AC4 | New record is packaged for deployment | Blocked | None | No record was created or included in a product rule. |

## Rules changed
| Rule type | Name | Class | Ruleset | Action |
|---|---|---|---|---|
| None | – | – | – | No application changes were made. |

## Playwright steps
None. App Studio was opened and the Service Task data object was inspected read-only. The authoring write was denied before any application change.

## Decisions
- Planned record values: description `Repair dents and repaint damaged body panels`, TaskType `Denting and Painting`, TaskStatus `Requested`, ServiceCharge `0`, EstimatedDuration `0`.
- Use the existing `Sprint2-All` Pega branch, as approved by the user.

## Open items
- The `TaskType` branch update was denied with: “Permission denied because no interactive user response was available. Retry in an interactive session so the user can approve it, or try an alternative that does not require this permission.”
- In an interactive session, add the TaskType prompt-list value and local data record, then verify the list and deployment packaging before marking the criteria done.

## PegaUnit tests
No PegaUnit tests were found for `AxLu-SCOrch-Data-ServiceTask`; none were run because the write was denied.

## Testing
Manual test cases are not run by this skill. Run the US-2 test cases in [TestCases.md](../TestCases.md) after the branch is merged.
