# US-2 implementation: Case-level SLAs, reminders and Supervisor escalation

**Status:** Partially implemented
**Branch:** Sprint0-All (created, approved), unmerged, waiting for review and merge
**Application:** SC Orch (SCOrch:01.01.01) on omnicom.pegademo.com
**Date:** 2026-12-14
**Story:** [US-2](../User%20Stories.md) in Sprint0

## Acceptance criteria
| AC | Criterion (short) | Status | Rules created or changed | How |
|---|---|---|---|---|
| AC1 | Car Service open at its 2-day goal: urgency rises and the assignee is reminded every 4 hours until resolved or deadline | Partly | Service Level: pyCaseTypeDefault (CarService); Data Transform: pyDefault (CarService); Notification: CaseGoalReminder (CarService); Field Value: pyNotificationMessage CaseGoalReminder (CarService); Report Definition: WorklistAssigneesForCase (Assign-Worklist); Data Page: D_WorklistAssigneesForCase | MCP |
| AC2 | At the deadline the Service Center Supervisor (by persona) is notified and sees the case in the overdue report | Partly | Notifications: EscalateOverdueWork_0, EscalateSupervisor_0 (CarService), NotifySupervisor_0 (RepairOrder); Report Definition: OperatorsForAccessGroup (Data-Admin-Operator-ID); Data Page: D_OperatorsForAccessGroup; Report Definition: OverdueVehiclesBySLAStatus (CarService); Data Page: D_OverdueVehicles | MCP |
| AC3 | A Repair Order's deadline ends at least 1 day before the parent Car Service deadline | Done | Service Level: pyCaseTypeDefault (RepairOrder); Data Transforms: pyDefault, SetRepairSLAFromParent (RepairOrder); Properties: RepairSLAGoal, RepairSLADeadline (RepairOrder); Flow: VehicleAssessment_Flow (CarService) | MCP |

What each criterion now does:
- **AC1:** the Car Service case SLA (goal 2 days, deadline 3 days, from case start) adds +10 urgency at the goal and sends the in-app reminder `CaseGoalReminder` to every operator with an open worklist assignment on the case. After the deadline the reminder repeats every 4 hours (with +5 urgency each time, up to 42 times = 7 days). A repeat every 4 hours *between* goal and deadline is not built: see Open items.
- **AC2:** at the deadline (+20 urgency) the case SLA sends `EscalateOverdueWork_0` (Car Service) or `NotifySupervisor_0` (Repair Order), whose recipients are now the operators of access group `SCOrch:ServiceCenterSupervisor`, the access group of persona Service Center Supervisor. Both repeat every 4 hours after the deadline. The overdue report `OverdueVehiclesBySLAStatus` lists open Car Service cases whose SLA deadline lies before `AsOf`, most overdue first; `D_OverdueVehicles[AsOf]` serves it.
- **AC3:** the Repair Order case SLA takes its times from properties. `pyDefault` sets goal = now + 1 day and deadline = now + 2 days; `SetRepairSLAFromParent`, applied by the Create Repair Order step, lowers the deadline to the parent's `pySLADeadline` minus 1 day when that is earlier, and keeps the goal no later than the deadline.

## Rules changed
| Rule type | Name | Class | Ruleset | Action |
|---|---|---|---|---|
| Service Level | pyCaseTypeDefault | AxLu-SCOrch-Work-CarService | SCOrch_Branch_Sprint0-All:01-01-01 | Created |
| Data Transform | pyDefault | AxLu-SCOrch-Work-CarService | SCOrch_Branch_Sprint0-All:01-01-01 | Created |
| Notification | CaseGoalReminder | AxLu-SCOrch-Work-CarService | SCOrch_Branch_Sprint0-All:01-01-01 | Created |
| Field Value | pyNotificationMessage CaseGoalReminder | AxLu-SCOrch-Work-CarService | SCOrch_Branch_Sprint0-All:01-01-01 | Created |
| Notification | EscalateOverdueWork_0 | AxLu-SCOrch-Work-CarService | SCOrch_Branch_Sprint0-All:01-01-01 | Updated (recipients) |
| Notification | EscalateSupervisor_0 | AxLu-SCOrch-Work-CarService | SCOrch_Branch_Sprint0-All:01-01-01 | Updated (recipients) |
| Report Definition | OverdueVehiclesBySLAStatus | AxLu-SCOrch-Work-CarService | SCOrch_Branch_Sprint0-All:01-01-01 | Created |
| Data Page | D_OverdueVehicles | AxLu-SCOrch-Work-CarService | SCOrch_Branch_Sprint0-All:01-01-01 | Created |
| Flow | VehicleAssessment_Flow (Create Repair Order step: DataTransform) | AxLu-SCOrch-Work-CarService | SCOrch_Branch_Sprint0-All:01-01-01 | Updated |
| Service Level | pyCaseTypeDefault | AxLu-SCOrch-Work-RepairOrder | SCOrch_Branch_Sprint0-All:01-01-01 | Created |
| Data Transform | pyDefault | AxLu-SCOrch-Work-RepairOrder | SCOrch_Branch_Sprint0-All:01-01-01 | Created |
| Data Transform | SetRepairSLAFromParent | AxLu-SCOrch-Work-RepairOrder | SCOrch_Branch_Sprint0-All:01-01-01 | Created |
| Property | RepairSLAGoal | AxLu-SCOrch-Work-RepairOrder | SCOrch_Branch_Sprint0-All:01-01-01 | Created |
| Property | RepairSLADeadline | AxLu-SCOrch-Work-RepairOrder | SCOrch_Branch_Sprint0-All:01-01-01 | Created |
| Notification | CaseGoalReminder | AxLu-SCOrch-Work-RepairOrder | SCOrch_Branch_Sprint0-All:01-01-01 | Created |
| Field Value | pyNotificationMessage CaseGoalReminder | AxLu-SCOrch-Work-RepairOrder | SCOrch_Branch_Sprint0-All:01-01-01 | Created |
| Notification | NotifySupervisor_0 | AxLu-SCOrch-Work-RepairOrder | SCOrch_Branch_Sprint0-All:01-01-01 | Updated (recipients) |
| Report Definition | OperatorsForAccessGroup | Data-Admin-Operator-ID | SCOrch_Branch_Sprint0-All:01-01-01 | Created |
| Data Page | D_OperatorsForAccessGroup | Data-Admin-Operator-ID | SCOrch_Branch_Sprint0-All:01-01-01 | Created |
| Report Definition | WorklistAssigneesForCase | Assign-Worklist | SCOrch_Branch_Sprint0-All:01-01-01 | Created |
| Data Page | D_WorklistAssigneesForCase | Assign-Worklist | SCOrch_Branch_Sprint0-All:01-01-01 | Created |

Every write was read back with `get-rule` (full). Data pages checked with `run-data-page`: `D_OperatorsForAccessGroup` (SCOrch:Authors returns 1 operator; SCOrch:ServiceCenterSupervisor returns 0), `D_WorklistAssigneesForCase` (case C-191020 returns its assignee), `D_OverdueVehicles` (runs; 0 rows, as no existing case has a case-level SLA yet).

## Playwright steps
None. All work went through the MCP.

## Decisions
- **Case-level SLA convention:** each case type gets a `pyCaseTypeDefault` service level, and its `pyDefault` sets `.pySLAName = "pyCaseTypeDefault"`. This is the platform's own convention (`pzSaveSLAandDT`, `PegaSample-Work-ServiceRequest.pyDefault`).
- **Persona as recipient:** a notification can't address a persona directly, so the supervisor notifications use a data-page recipient: `D_OperatorsForAccessGroup` with the access group of persona Service Center Supervisor (`SCOrch:ServiceCenterSupervisor`).
- **Assignee reminder:** the built-in "notify assignee" escalation would reach only the hidden case-SLA assignment, so the reminder `CaseGoalReminder` goes to the operators of the case's open worklist assignments (`D_WorklistAssigneesForCase`). It is in-app only (Gadget); e-mail and push are off.
- **AC3, first option (Repair Order fits the parent):** the parent deadline is not adjusted; instead the Repair Order deadline is capped at the parent deadline minus 1 day. If that cap is earlier than now + 2 days, the Repair Order gets the shorter deadline. If a Repair Order is created less than a day before the parent deadline, its deadline lies in the past and escalates at once.
- **Overdue report:** the story says F-08 "Overdue Vehicles by SLA Status" is in the Blueprint, but it was not in the imported application, so it was built here. A report filter can't compare with "now" (function values are rejected), so the report takes the moment as parameter `AsOf`.
- **Repeat limit:** passed-deadline escalations repeat up to 42 times (every 4 hours for 7 days) so the supervisor isn't notified indefinitely.

## Open items
- **AC1 gap:** Pega SLAs repeat only after the deadline. A reminder every 4 hours between the 2-day goal and the 3-day deadline needs a custom mechanism (for example a job scheduler or a timed wait loop). It needs a business decision on whether the reminder at the goal, plus the 4-hourly reminders after the deadline, is enough.
- **No supervisors yet:** no operator holds access group `SCOrch:ServiceCenterSupervisor`, so deadline notifications have no recipients until supervisors are set up.
- **Overdue report not on a portal:** `OverdueVehiclesBySLAStatus` / `D_OverdueVehicles[AsOf]` exist but are not yet placed in the Supervisor's portal or Explore Data, and the caller must pass the current date/time as `AsOf`.
- **Repair Order overdue cases** are not in the "Overdue Vehicles" report (Car Service only, as named); add them if the Supervisor needs them.
- **Fragile wiring:** the Create Repair Order step in `VehicleAssessment_Flow` now names `DataTransform = SetRepairSLAFromParent`. If that step is re-saved in App Studio, check the setting is kept. The transform reads the parent as `pyWorkPage`.
- **Offline validation:** `pyDefault` and `SetRepairSLAFromParent` (RepairOrder) show "Invalid value specified in source" on their date-function steps. The platform's own `Work-Cover-Task.pzSetSLA` shows the same message for the same call; both rules saved and compiled. Check this at the first run.
- **Out of scope:** other Blueprint notifications (AcknowledgeService_0, ConfirmRepairIntake_0, NotifyCompletion_0, NotifyCustomer_0, NotifyRepairTeam_0, SendBillingDetails_0, SendPaymentReceipt_0) still have no recipients.
- The step SLAs from the Blueprint (Perform Repair Work, Conduct Road Test, Arrange Pickup Delivery) are unchanged.

## PegaUnit tests
None exist (`run-pegaunits` for Sprint0-All: 0 passed, 0 failed).

## Testing
Manual test cases are not run by this skill. Run the US-2 test cases in [TestCases.md](../TestCases.md) after the branch is merged.
