# US-3 implementation: Connect Fetch Manufacturer Data to the local manufacturer service

**Status:** Partially implemented (AC1, AC3, AC4, AC5 Done; AC2 built, edit-and-recheck test not yet run)
**Branch:** Sprint1-All, unmerged, waiting for review and merge
**Application:** SCOrch:01.01.01 on omnicom.pegademo.com
**Date:** 2026-12-15
**Story:** [US-3](../User%20Stories.md) in Sprint1

## Feasibility (before any change)
Fully implementable; prerequisites US-1 and US-2 Implemented. Integration system `ManufacturerVehicleServiceSystem` already existed. Authentication profile and Test Connectivity needed Dev Studio (Playwright); the user typed the service password. Decision taken earlier (execution-plan default 1): Fetch Manufacturer Data runs before Capture Customer Complaints.

## Acceptance criteria
| AC | Criterion (short) | Status | Evidence |
|---|---|---|---|
| AC1 | Vehicle filled from the service, status Retrieved, time of last sync | Done | Case C-191035 (VIN WBADT43452G297186): Vehicle has `pySourceType: Connector`, `pyIsSimulated: false`, all 18 fields, status Retrieved. After blocking the constant declare expression, `D_Vehicle` returns the real sync time (e.g. 2026-12-15 13:15:09 GMT). |
| AC2 | Edited manufacturer record shows on a new case | Partly | Built: `D_Vehicle` reloads once per interaction and the Fetch step re-reads it, so every case calls the service (shown by the connector source on the case). The edit-a-record-then-new-case check was not run; run it with test case US-3 after merge. |
| AC3 | Unknown VIN (404) → "Not found", case continues, error in history | Done | Case C-191037 (VIN JHMCM56557C000000): history "Fetch Manufacturer Data: Not found for VIN JHMCM56557C000000. HTTP 404: …"; case at Capture Customer Complaints. |
| AC4 | Unreachable / refused → "Failed", logged in history, case keeps an assignment | Done | BaseURL pointed at an unreachable host for one test, then restored. Case C-191038: history "Fetch Manufacturer Data: Failed … UnknownHostException …"; case at Capture Customer Complaints. A wrong password gives 401, which takes the same "Failed" branch. |
| AC5 | Test Connectivity succeeds against the US-2 URL | Done | Dev Studio, GetManufacturerVehicle › Test connectivity: Status Good, HTTP 200, URL `https://omnicom.pegademo.com/prweb/api/ManufacturerAPI/v1/vehicle`, authentication step Success. |

## Rules changed (branch Sprint1-All)
| Rule type | Name | Class | Action |
|---|---|---|---|
| Application Setting | SCOrch-ManufacturerVehicleServiceSystem BaseURL | – | All 5 tiers = `https://omnicom.pegademo.com/prweb/api/ManufacturerAPI/v1` |
| Authentication Profile (data) | ManufacturerVehicleServiceBasic | – | Created (Dev Studio): Basic, user ManufacturerAPIService, preemptive; password typed by the user, not recorded |
| Connect-REST | GetManufacturerVehicle | AxLu-SCOrch-Data-Vehicle | POST `{BaseURL}/vehicle`, body `.ManufacturerRequestBody`, JSON headers, auth profile, integration system |
| Connect-REST | GetManufacturerCustomer, GetManufacturerServiceHistory, PostManufacturerServiceRecord | Customer / ServiceHistory | Auth profile and integration system added (paths unchanged) |
| Property | ManufacturerRequestBody, ManufacturerRetrievalMessage | AxLu-SCOrch-Data-Vehicle | Created (Text) |
| Data Transform (JSON) | ManufacturerVehicleRequest_JSON | AxLu-SCOrch-Data-Vehicle | Created: `{"vin"}` |
| Data Transform (JSON) | ManufacturerVehicleResponse_JSON | AxLu-SCOrch-Data-Vehicle | Created: 18 camelCase keys of the US-2 response → Vehicle fields |
| Data Transform | ManufacturerVehicle_Request | AxLu-SCOrch-Data-Vehicle | Created: builds the request body |
| Data Transform | ManufacturerVehicle_Response | AxLu-SCOrch-Data-Vehicle | Updated: Retrieved / Not found (404) / Failed, sync time, error text, clears page messages |
| Data Page | D_Vehicle | AxLu-SCOrch-Data-Vehicle | Connector source (POST) active, simulation off, local lookup moved to disabled source, reload once per interaction |
| Declare Expression | .Manufacturerrecordlastsynchronized | AxLu-SCOrch-Data-Vehicle | Branch copy **Blocked** (Dev Studio); it set a constant date |
| Data Transform | FetchManufacturerData | AxLu-SCOrch-Work-CarService | Updated: first reloads `.Vehicle` from `D_Vehicle` |
| Activity | FetchManufacturerVehicle | AxLu-SCOrch-Work-CarService | Created: run the DT, keep the VIN and status on an error response, History-Add on Not found / Failed, clear messages |
| Flow | VehicleIntake_Flow | AxLu-SCOrch-Work-CarService | Fetch (activity) first: Start → Fetch → Correlate → Capture Customer Complaints → Acknowledge → End |

## Playwright steps
1. Created the authentication profile (Create › Security › Authentication Profile); the user typed the password, because the profile stores a credential.
2. Checked out the declare expression to the branch, set it to Withdrawn, then **Blocked** (see Problems), and checked it in.
3. Ran Test Connectivity on GetManufacturerVehicle (AC5).

## Problems found and fixed
- **Existing JSON mapping couldn't be patched** (the MCP schema rejected legacy fields), so a new mapping `ManufacturerVehicleResponse_JSON` replaces `ManufacturerVehicle_JSON` in the response DT. The old rule is now unused.
- **Withdrawn didn't hide the constant declare expression:** the base rule is version 01-01-02 and the branch copy is 01-01-01, and Withdrawn only masks lower versions of the same ruleset. Blocked stops resolution at the branch. **The same applies to US-8's withdrawn `.Lastinteractiondate`** (the case still shows 2026-12-10), which should also be set to Blocked.
- **Error response emptied `.Vehicle`:** on a 404 or failure the data page copy came back empty, so the VIN was lost. The activity now restores the VIN and reads status and message from the data page.
- **History memo blank:** History-Add takes `HistoryMemo` (not `Memo`).

## Open items
- AC2 edit-and-recheck test (team test case).
- `D_Vehicle` is also the Vehicle data object's single-record source, so opening a local Vehicle record now calls the service (the list `D_VehicleList` is still local).
- The Customer and Service History connector paths (`/customers/{id}`, `/vehicles/{VIN}/service-history`) don't exist on the US-2 service; `D_ManufacturerServiceHistory` returns an error (empty list) as before.
- BaseURL is the same in all tiers; set it per environment.
- Old `ManufacturerVehicle_JSON` (automap) is unused; delete at review if wanted.
- Through the DX API, `D_Vehicle` for an unknown VIN still answers "Dataview has error"; inside the case flow it's handled.

## PegaUnit tests
None exist for these rules; none created.

## Manual test cases
US-3 cases in `TestCases.md` are for the team to run after the branch is merged.
