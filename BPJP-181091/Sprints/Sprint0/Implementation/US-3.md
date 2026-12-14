# US-3 implementation: Manufacturer REST integration for Fetch and Post steps

**Status:** Partially implemented
**Branch:** Sprint0-All (created, approved), unmerged, waiting for review and merge
**Application:** SC Orch (SCOrch:01.01.01) on omnicom.pegademo.com
**Date:** 2026-12-14
**Story:** [US-3](../User%20Stories.md) in Sprint0

## Acceptance criteria
| AC | Criterion (short) | Status | Rules created or changed | How |
|---|---|---|---|---|
| AC1 | Fetch Manufacturer Data fills Vehicle, Customer and Previous service history from the connector responses | Partly | Application Setting: SCOrch-ManufacturerVehicleServiceSystem BaseURL; Connect-REST: GetManufacturerVehicle, GetManufacturerCustomer, GetManufacturerServiceHistory; Data Transforms: ManufacturerVehicle_JSON / _Response, ManufacturerCustomer_JSON / _Response, ManufacturerServiceHistory_JSON / _Response, FetchManufacturerData; Data Pages: D_ManufacturerServiceHistory (new), D_Vehicle, D_Customer (connector source prepared); Flow: VehicleIntake_Flow | MCP |
| AC2 | Post Service Record to Manufacturer sends the record and Manufacturer synchronization status shows the response | Partly | Connect-REST: PostManufacturerServiceRecord; Data Transforms: ManufacturerServiceRecord_JSON, ManufacturerServiceRecord_Request, ManufacturerServiceRecord_Response, PostServiceRecordToManufacturer; Data Page: D_ManufacturerServiceRecordPost; Properties: 9 Service Record fields + ManufacturerRequestBody (ServiceHistory), ManufacturerRecordID (CarService); Flow: ServiceResolution_Flow | MCP |
| AC3 | On an API error the error is logged and the case follows the US-4 failure path | Partly | Response wrappers (pxDataPageHasErrors branch), PostServiceRecordToManufacturer (Failed when no status) | MCP |

What each criterion now does:
- **AC1:** the Fetch Manufacturer Data step (`VehicleIntake_Flow`, Utility1) runs `FetchManufacturerData`. It replaces `.PreviousServiceHistory` with the list from `D_ManufacturerServiceHistory[VIN]`, which calls `GET {BaseURL}/vehicles/{VIN}/service-history` live. `.Vehicle` is auto-populated from `D_Vehicle` by VIN (checked on the property); `.Customer` is expected to load from `D_Customer` by CustomerID in the same way (not checked on the property). Both data pages are still **simulated** (local lookup) as the Blueprint left them, so Vehicle and Customer come from local records until the endpoint exists. Their real sources, `GetManufacturerVehicle` / `GetManufacturerCustomer` with response wrappers, are now set in `pyDisabledSource`, so switching to live is a single change per data page.
- **AC2:** the Post Service Record to Manufacturer step (`ServiceResolution_Flow`, Utility2) runs `PostServiceRecordToManufacturer`. It reads `D_ManufacturerServiceRecordPost[ServiceCaseID, Attempt]`, whose request transform builds the Service Record from the case (VIN, case ID, service date, mileage, totals) and serializes it with `ManufacturerServiceRecord_JSON` into `POST {BaseURL}/service-records`. The response's `syncStatus` and `manufacturerRecordId` go to `.ManufacturerSynchronizationStatus` and `.ManufacturerRecordID` on the case.
- **AC3:** every response wrapper has an enabled `pxDataPageHasErrors` branch that applies the platform's `pxErrorHandlingTemplate`. The POST wrapper also sets the status to `Failed`, and the case DT sets `Failed` when no status comes back. The `Confirm Manufacturer Sync` decision after the Post step then routes on that status. The retry and the route to Service Exceptions belong to US-4.

Runtime check: `run-data-page D_ManufacturerServiceHistory` (VIN 1HGCM82633A004352) reached the connector and stopped with "Service URL was not provided", because the BaseURL setting is still blank. That is the expected result until the endpoint is configured; it also shows the error reaches the data page.

## Rules changed
| Rule type | Name | Class | Ruleset | Action |
|---|---|---|---|---|
| Application Setting | SCOrch-ManufacturerVehicleServiceSystem BaseURL | (application setting) | SCOrch_Branch_Sprint0-All:01-01-01 | Created |
| Connect-REST | GetManufacturerVehicle | AxLu-SCOrch-Data-Vehicle | SCOrch_Branch_Sprint0-All:01-01-01 | Created |
| Connect-REST | GetManufacturerCustomer | AxLu-SCOrch-Data-Customer | SCOrch_Branch_Sprint0-All:01-01-01 | Created |
| Connect-REST | GetManufacturerServiceHistory | AxLu-SCOrch-Data-ServiceHistory | SCOrch_Branch_Sprint0-All:01-01-01 | Created |
| Connect-REST | PostManufacturerServiceRecord | AxLu-SCOrch-Data-ServiceHistory | SCOrch_Branch_Sprint0-All:01-01-01 | Created |
| Data Transform (JSON) | ManufacturerVehicle_JSON | AxLu-SCOrch-Data-Vehicle | SCOrch_Branch_Sprint0-All:01-01-01 | Created |
| Data Transform | ManufacturerVehicle_Response | AxLu-SCOrch-Data-Vehicle | SCOrch_Branch_Sprint0-All:01-01-01 | Created |
| Data Transform (JSON) | ManufacturerCustomer_JSON | AxLu-SCOrch-Data-Customer | SCOrch_Branch_Sprint0-All:01-01-01 | Created |
| Data Transform | ManufacturerCustomer_Response | AxLu-SCOrch-Data-Customer | SCOrch_Branch_Sprint0-All:01-01-01 | Created |
| Data Transform (JSON) | ManufacturerServiceHistory_JSON | Code-Pega-List | SCOrch_Branch_Sprint0-All:01-01-01 | Created |
| Data Transform | ManufacturerServiceHistory_Response | Code-Pega-List | SCOrch_Branch_Sprint0-All:01-01-01 | Created |
| Data Transform (JSON) | ManufacturerServiceRecord_JSON | AxLu-SCOrch-Data-ServiceHistory | SCOrch_Branch_Sprint0-All:01-01-01 | Created |
| Data Transform | ManufacturerServiceRecord_Request | AxLu-SCOrch-Data-ServiceHistory | SCOrch_Branch_Sprint0-All:01-01-01 | Created |
| Data Transform | ManufacturerServiceRecord_Response | AxLu-SCOrch-Data-ServiceHistory | SCOrch_Branch_Sprint0-All:01-01-01 | Created |
| Data Transform | FetchManufacturerData | AxLu-SCOrch-Work-CarService | SCOrch_Branch_Sprint0-All:01-01-01 | Created |
| Data Transform | PostServiceRecordToManufacturer | AxLu-SCOrch-Work-CarService | SCOrch_Branch_Sprint0-All:01-01-01 | Created |
| Data Page | D_ManufacturerServiceHistory | AxLu-SCOrch-Data-ServiceHistory | SCOrch_Branch_Sprint0-All:01-01-01 | Created |
| Data Page | D_ManufacturerServiceRecordPost | AxLu-SCOrch-Data-ServiceHistory | SCOrch_Branch_Sprint0-All:01-01-01 | Created |
| Data Page | D_Vehicle | AxLu-SCOrch-Data-Vehicle | SCOrch_Branch_Sprint0-All:01-01-01 | Updated (pyDisabledSource = connector) |
| Data Page | D_Customer | AxLu-SCOrch-Data-Customer | SCOrch_Branch_Sprint0-All:01-01-01 | Updated (pyDisabledSource = connector) |
| Property | VehicleIdentificationNumber, ServiceCaseID, RepairOrdersSummary, TotalServiceAmount, TotalRepairAmount, ConsolidatedInvoiceAmount, RoadTestPassed, ComplaintsResolved, ManufacturerRecordID | AxLu-SCOrch-Data-ServiceHistory | SCOrch_Branch_Sprint0-All:01-01-01 | Created |
| Property | ManufacturerRequestBody (transient) | AxLu-SCOrch-Data-ServiceHistory | SCOrch_Branch_Sprint0-All:01-01-01 | Created |
| Property | ManufacturerRecordID | AxLu-SCOrch-Work-CarService | SCOrch_Branch_Sprint0-All:01-01-01 | Created |
| Flow | VehicleIntake_Flow (Fetch Manufacturer Data: DataTransformName) | AxLu-SCOrch-Work-CarService | SCOrch_Branch_Sprint0-All:01-01-01 | Updated |
| Flow | ServiceResolution_Flow (Post Service Record to Manufacturer: DataTransformName) | AxLu-SCOrch-Work-CarService | SCOrch_Branch_Sprint0-All:01-01-01 | Updated |

Every write was read back with `get-rule` (full) or confirmed by the update response.

## Playwright steps
None. All work went through the MCP.

## Decisions
- **Base URL from an Application Setting:** all four connectors use `SCOrch-ManufacturerVehicleServiceSystem!BaseURL`, created with blank values for every environment tier. No URL was invented. The BRD names no endpoint, and INT-3 keeps the endpoint on the Manufacturer data object at runtime.
- **Resource paths (assumed REST shape):** `/vehicles/{VIN}`, `/customers/{CustomerID}`, `/vehicles/{VIN}/service-history` and `/service-records`. Adjust the resource paths in the connectors once the manufacturer API contract is known.
- **JSON field names:** Vehicle, Customer and Service History use automap (JSON keys = property names). The Service Record uses explicit camelCase keys (`vin`, `serviceCaseId`, `serviceDate`, `mileageAtService`, `serviceTasksPerformed`, `repairOrdersSummary`, `totalServiceAmount`, `totalRepairAmount`, `consolidatedInvoiceAmount`, `roadTestPassed`, `complaintsResolved`, `syncStatus`, `manufacturerRecordId`) for the 13 BRD fields.
- **Service Record lives on Service History:** the outbound record is modelled on `AxLu-SCOrch-Data-ServiceHistory`, which already held the sync status and date. The 9 missing BRD fields were added there, not in a new class.
- **POST as a read-only data page:** `D_ManufacturerServiceRecordPost` has a POST connector source. Parameter `Attempt` is part of the cache key, so a US-4 retry with a new value makes a new call; with `Attempt = "1"` the step posts once per case.
- **Simulation kept for Vehicle and Customer:** the Blueprint generated them as simulated savable data pages. Turning them live without an endpoint would break case creation, so only their disabled source was filled. Service History had no source, so it is live from the start and returns an error (empty list) until the URL is set.
- **No integration system:** `Data-IntegrationSystem` "ManufacturerVehicleServiceSystem" (named by the Blueprint in `pyDSSystemName`) does not exist and can't be created through the authoring API, so the connectors don't set `pyIntegrationSystemId`.

## Open items
- **Endpoint and authentication:** set `SCOrch-ManufacturerVehicleServiceSystem!BaseURL` per environment (HTTPS) and add an authentication profile to the four connectors (currently none). Then switch `D_Vehicle` and `D_Customer` to their disabled Connector sources. Until then, AC1 and AC2 can't be verified end to end.
- **API contract:** confirm resource paths, JSON field names and the manufacturer's sync status values. The case property accepts Pending / Sent / Confirmed / Failed, and any other value returned is stored as is.
- **Service Record fields not yet filled:** Service Tasks Performed, Repair Orders Summary, Road Test Passed and Complaints Resolved are mapped in the JSON but not set by `ManufacturerServiceRecord_Request`. Their sources (service tasks, repair orders, road test result, complaints) have no defined fields (BRD gap G-7).
- **Integration system record:** create `Data-IntegrationSystem` "ManufacturerVehicleServiceSystem" in Dev Studio, then set `pyIntegrationSystemId` on the connectors.
- **AC3 depends on US-4:** the retry and the Change Stage to Service Exceptions on `Failed` are built in US-4. The error is kept on the data page and handled by `pxErrorHandlingTemplate`; no separate case-history or log entry is written yet.
- **`pyWorkPage` dependency:** `ManufacturerServiceRecord_Request` reads the case from `pyWorkPage` (the flow's case page). If the POST is ever triggered outside the case flow, pass the case data explicitly.
- **Offline validation:** `ManufacturerServiceRecord_Request` step 3 (`FormatDateTime(CurrentDateTime())`) shows "Invalid value specified in source", the same date-function message noted in US-2.

## PegaUnit tests
None exist (`run-pegaunits` for Sprint0-All: 0 passed, 0 failed).

## Testing
Manual test cases are not run by this skill. Run the US-3 test cases in [TestCases.md](../TestCases.md) after the branch is merged.
