# US-2 implementation: Manufacturer Vehicle Service (REST lookup by VIN)

**Status:** Implemented
**Branch:** Sprint1-All, unmerged, waiting for review and merge
**Application:** SCOrch:01.01.01 on omnicom.pegademo.com
**Date:** 2026-12-15
**Story:** [US-2](../User%20Stories.md) in Sprint1

## Endpoint
`POST https://omnicom.pegademo.com/prweb/api/ManufacturerAPI/v1/vehicle`, Basic authentication, body `{"vin":"<17 characters>"}`.

## Acceptance criteria
| AC | Criterion (short) | Status | Evidence |
|---|---|---|---|
| AC1 | Known VIN returns 200 with the full vehicle record | Done | `JHMCM56557C404453` returns 200 with all 18 fields (camelCase JSON). Lower case and surrounding spaces are normalised. |
| AC2 | Unknown VIN returns 404 with an error body | Done | `JHMCM56557C000000` returns 404 `{"errorCode":"VIN_NOT_FOUND","message":"No vehicle with VIN ... is known to the manufacturer."}` |
| AC3 | Missing or malformed VIN, or a body that is not JSON, returns 400 | Done | `{"vin":"ABC"}` and `{}` return 400 `INVALID_VIN`; `not json` returns 400 `INVALID_REQUEST` |
| AC4 | Calls without valid credentials return 401 | Done | No credentials: 401. Wrong password: 401. |
| AC5 | A dedicated, read-only service operator | Done | Operator `ManufacturerAPIService`, access group `SCOrch:ManufacturerAPI`, role `SCOrch:ManufacturerAPIReader` (read, report and run activities on the manufacturer vehicle class only) |

## Test run (2026-12-15, curl from the developer machine)
| Request | HTTP | Body |
|---|---|---|
| `{"vin":"JHMCM56557C404453"}` | 200 | Civic record |
| `{"vin":" jhmcm56557c404453 "}` | 200 | Civic record |
| `{"vin":"JHMCM56557C000000"}` | 404 | `VIN_NOT_FOUND` |
| `{"vin":"ABC"}` | 400 | `INVALID_VIN` |
| `{}` | 400 | `INVALID_VIN` |
| `not json` | 400 | `INVALID_REQUEST` |
| no credentials | 401 | empty |
| wrong password | 401 | empty |

Example (password not shown):
```
curl -u ManufacturerAPIService -X POST -H "Content-Type: application/json" \
  -d '{"vin":"JHMCM56557C404453"}' \
  https://omnicom.pegademo.com/prweb/api/ManufacturerAPI/v1/vehicle
```
On Windows curl (Schannel) add `--ssl-no-revoke` if the call fails with exit code 35.

## Rules changed
| Rule type | Name | Class | Ruleset | Action |
|---|---|---|---|---|
| Property | LookupResult, ErrorCode, ErrorMessage | AxLu-SCOrch-Data-ManufacturerVehicle | SCOrch_Branch_Sprint1-All | Created |
| Property (Page) | LookupData | AxLu-SCOrch-Data-ManufacturerVehicle | SCOrch_Branch_Sprint1-All | Created: page parsed from the request and serialised into the responses |
| Activity | LookupVehicleByVIN | AxLu-SCOrch-Data-ManufacturerVehicle | SCOrch_Branch_Sprint1-All | Created: normalise VIN, validate length, Obj-Browse the manufacturer table, set Found / NotFound / BadRequest, copy result to .LookupData |
| Data transform (JSON) | VehicleLookupRequest_JSON, VehicleLookupResponse_JSON, ManufacturerAPIError_JSON | AxLu-SCOrch-Data-ManufacturerVehicle | SCOrch_Branch_Sprint1-All | Created |
| When | IsVehicleBadRequest, IsVehicleNotFound | AxLu-SCOrch-Data-ManufacturerVehicle | SCOrch_Branch_Sprint1-All | Created, condition rebuilt in Dev Studio |
| Service REST | ManufacturerAPI / v1 / vehicle | resource class AxLu-SCOrch-Data-ManufacturerVehicle | SCOrch_Branch_Sprint1-All | Created (Dev Studio) |
| Access role | SCOrch:ManufacturerAPIReader | | SCOrch_Branch_Sprint1-All | Created (Dev Studio) |
| Access of Role to Object | SCOrch:ManufacturerAPIReader / AxLu-SCOrch-Data-ManufacturerVehicle and / Rule-Obj-Activity | | SCOrch_Branch_Sprint1-All | Created (Dev Studio); the Rule-Obj-Activity entry is needed for the service to run its activity |
| Service package (data) | ManufacturerAPI | | SCOrch | Created: stateless, Basic authentication |
| Access group (data) | SCOrch:ManufacturerAPI | | | Created |
| Operator (data) | ManufacturerAPIService | | | Created; password set on the test system (not recorded here) |

## Response conditions (POST)
1. When `IsVehicleBadRequest` → 400, JSON DT `ManufacturerAPIError_JSON` from `.LookupData`
2. When `IsVehicleNotFound` → 404, JSON DT `ManufacturerAPIError_JSON` from `.LookupData`
3. Mapping error → 400, constant `{"errorCode":"INVALID_REQUEST",...}`
4. Default → 200, JSON DT `VehicleLookupResponse_JSON` from `.LookupData`

Request: Message data, JSON DT `VehicleLookupRequest_JSON` into `.LookupData`.

## Problems found and fixed
- **Access denied:** the role needed an Access of Role to Object for `Rule-Obj-Activity` (Execute activities) before the service could run `LookupVehicleByVIN` (seen in Tracer).
- **When rules created through the MCP evaluated wrongly at run time** (always true, later always false). Rebuilding the condition in the Dev Studio form fixed them.
- **JSON mapping:** "Fast processing" with a data transform name returned `{}`; the "JSON DT" method needs a page property as its key, so the activity now fills `.LookupData` with Property-Set (a Page-Copy into it raised a runtime error).

## Open items
- Optional: set the operator's licence type to Invocation (the radio button did not respond to automation).
- Optional: point the service package's own access group at `SCOrch:ManufacturerAPI` (it is `SCOrch:Authors`; authenticated calls run with the operator's group).
- The info warning "Duplicate HTTP code" (two 400 conditions) is expected: OpenAPI lists only the first.
- App setting `SCOrch-ManufacturerVehicleServiceSystem!BaseURL` is created with US-3, which consumes this service.

## PegaUnit tests
None exist for these rules; none created (team decision).

## Manual test cases
US-2 cases in `TestCases.md` are for the team to run after the branch is merged.
