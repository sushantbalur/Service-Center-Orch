# US-4 implementation: Local manufacturer service-record endpoint with a forced-failure switch

**Status:** Implemented (AC1–AC5 Done; AC2's named supervisor operator comes from US-5)
**Branch:** Sprint1-All, unmerged, waiting for review and merge
**Application:** SCOrch:01.01.01 on omnicom.pegademo.com
**Date:** 2026-12-15
**Story:** [US-4](../User%20Stories.md) in Sprint1

## Feasibility (before any change)
Fully implementable; prerequisite US-3 (auth profile, BaseURL, integration system) done. AC2's "assigned to the Service Center Supervisor" is checked as far as the `SCOrch:ServiceCenterSupervisor` work queue; the supervisor operator belongs to US-5.

## Acceptance criteria
| AC | Criterion (short) | Status | Evidence |
|---|---|---|---|
| AC1 | Confirmed → record stored, case Confirmed and resolved | Done | Switch Confirmed. Case C-191039: one record `C-191039-1`, `ManufacturerSynchronizationStatus` Confirmed, `ManufacturerRecordID` MFR-SR-C-191039-1, status Resolved-Unspecified. |
| AC2 | Failed → retries, then Service Exceptions, Assess Exception for the supervisor | Done (queue) | Switch Failed. Case C-191040: records `C-191040-1`…`-4` (1 + 3 retries, MaxSyncRetries 3), stage Service Exceptions, Assess Exception in work queue `SCOrch:ServiceCenterSupervisor`. |
| AC3 | FailTimes:N → confirms on attempt N+1 | Done | Switch FailTimes:2. Case C-191041: records `-1`, `-2` (Failed) and `-3` (Confirmed); `ManufacturerSyncAttempts` 3, case resolved. |
| AC4 | Status is exactly Confirmed or Failed | Done | Endpoint returns only `Confirmed` or `Failed` in `syncStatus`; seen on all three cases and direct posts. |
| AC5 | Stored record shows case ID, VIN, date/time and sent fields | Done | `D_MfrServiceRecord` pyGUID `C-191041-3`: ServiceCaseID, VIN WBADT43452G297186, ReceivedAt, Attempt 3, SyncStatus, ManufacturerRecordID, `RequestBody` (all 14 sent fields as JSON), `ResponseBody`. |

The switch was restored to **Confirmed** on all tiers after testing.

## Rules changed (branch Sprint1-All)
| Rule type | Name | Class | Action |
|---|---|---|---|
| Application Setting | SCOrch-ManufacturerAPI SimulatedSyncResult | – | Created; values Confirmed / Failed / FailTimes:N; all tiers Confirmed |
| Class + table | AxLu-SCOrch-Data-MfrServiceRecord (`pr_axlu_scorch_data_mfrservice`) | – | Data type with local storage; key pyGUID = `<caseID>-<attempt>` |
| Property (optimized columns) | RequestBody (4000), ResponseBody (1000), ServiceCaseID (64), ManufacturerRecordID (100), Attempt, ReceivedAt, SyncStatus, VIN | AxLu-SCOrch-Data-MfrServiceRecord | Created; optimized for reporting (the table is fully exposed, no BLOB) |
| Data Page | D_MfrServiceRecord (savable, lookup by pyGUID), D_MfrServiceRecordList | AxLu-SCOrch-Data-MfrServiceRecord | Created |
| Data Transform | ProcessServiceRecord | AxLu-SCOrch-Data-MfrServiceRecord | Created: parse body, apply switch, set status / record ID / time, build reply |
| Data Transform (JSON) | ServiceRecordPayload_JSON, ServiceRecordAck_JSON | AxLu-SCOrch-Data-MfrServiceRecord | Created |
| Activity | ReceiveServiceRecord | AxLu-SCOrch-Data-MfrServiceRecord | Created: Rollback → Page-Remove setting page → ProcessServiceRecord → Property-Remove .Payload → Obj-Save → Commit |
| Service REST | ManufacturerAPI v1 servicerecord | – | Created (Dev Studio): POST, body as text to `.RequestBody`, reply from `.ResponseBody`, HTTP 200 |
| Access of Role to Object | SCOrch:ManufacturerAPIReader on MfrServiceRecord, ServiceHistory, Pega-Setting, Data-Admin-Operator-ID | – | Created (Dev Studio) |
| Connect-REST | PostManufacturerServiceRecord | – | Resource path `servicerecord` |
| Property / DT | SyncAttempt, ManufacturerSyncMessage, ManufacturerServiceRecord_Request/_Response | – | Created / updated so case ID and attempt are sent and `syncStatus` is mapped exactly |

## PegaUnit
No PegaUnit tests exist for the changed rules; none created.

## Open items
- **Supervisor operator (US-5):** Assess Exception reaches the work queue; no named supervisor operator exists yet.
- **Counter reset (US-10):** `ManufacturerSyncAttempts` is not reset when a case returns from Service Exceptions.
- **Access rule on Data-Admin-Operator-ID:** added while diagnosing; the Rollback step probably makes it unnecessary. Review and remove if confirmed.
- **Setting cache:** `D_pxGetApplicationSettingValue` is thread-scoped and never refreshes in pooled service requestors; the activity removes the parameterised page before reading. Keep this step if the activity is reworked.
- **Payload not stored as a page:** the table has no BLOB, so the parsed payload is dropped; `RequestBody` holds every sent field.
- **List page columns:** `D_MfrServiceRecordList` returns only the record ID; add the other fields to its report for testers.
- **Record editor:** App Studio's record editor for the class was not generated (error at class setup).
- **Test data:** test records (`C-TEST1-12`, `C-FT2*`, `C-FAIL-9`, `C-SIM-1`, `C-19103x`) and cases C-191039…C-191041 remain.
- **From US-3/US-8:** set the Withdrawn copy of `.Lastinteractiondate` to Blocked.

## Test cases
The US-4 test cases in `TestCases.md` are the team's to run after the branch is merged.
