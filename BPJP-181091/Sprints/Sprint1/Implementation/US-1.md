# US-1 implementation: Manufacturer vehicle data table in the local instance

**Status:** Implemented
**Branch:** Sprint1-All (created, approved), unmerged, waiting for review and merge
**Application:** SCOrch:01.01.01 on omnicom.pegademo.com
**Date:** 2026-12-15
**Story:** [US-1](../User%20Stories.md) in Sprint1

## Acceptance criteria
| AC | Criterion (short) | Status | Rules created or changed | How |
|---|---|---|---|---|
| AC1 | Testers add, edit and delete vehicles in App Studio; a VIN can't be saved twice | Done | Validate rule `Validate` (duplicate VIN check); data type `AxLu-SCOrch-Data-ManufacturerVehicle` (local table `pr_axlu_scorch_data_manu_69358`), 18 fields, data pages `D_Manufacturervehicle` / `D_ManufacturervehicleList` | Playwright (App Studio), MCP |
| AC2 | Seeded with the 5 application VINs plus 1 manufacturer-only VIN | Done | 6 records in `pr_axlu_scorch_data_manu_69358`, checked through `D_ManufacturervehicleList` | User added sample rows; Playwright edited them inline in the Records tab |
| AC3 | A VIN that isn't 17 characters is rejected with a message | Done (not run-time tested) | Edit validate `IsValidVIN`, attached to property `VIN` (max length 17) | MCP |

## Rules changed
| Rule type | Name | Class | Ruleset | Action |
|---|---|---|---|---|
| Data type (class, table, data pages) | Manufacturer vehicle | AxLu-SCOrch-Data-ManufacturerVehicle | SCOrch_Branch_Sprint1-All:01-01-01 | Created |
| Property | VIN, Model, ModelYear, VehicleName, VehicleType, ManufactureDate, EngineSpecification, FuelType, TransmissionType, Color, RegistrationNumber, CurrentMileage, MileageUnit, ServiceFrequency, ServiceFrequencyUnit, WarrantyExpiryDate, ManufacturerRecordIdentifier, VehicleActiveStatus | AxLu-SCOrch-Data-ManufacturerVehicle | SCOrch_Branch_Sprint1-All:01-01-01 | Created (App Studio), then updated |
| Property (dropdown values) | VehicleType, FuelType, TransmissionType, MileageUnit, ServiceFrequencyUnit | AxLu-SCOrch-Data-ManufacturerVehicle | SCOrch_Branch_Sprint1-All:01-01-01 | Updated: prompt lists matching the application's Vehicle values |
| Edit validate | IsValidVIN | (ruleset-wide) | SCOrch_Branch_Sprint1-All:01-01-01 | Created |
| Validate | Validate (Obj-Browse for another record with the same VIN; message "A vehicle with this VIN already exists.") | AxLu-SCOrch-Data-ManufacturerVehicle | SCOrch_Branch_Sprint1-All:01-01-01 | Created |
| Data pages | D_Manufacturervehicle, D_ManufacturervehicleList | AxLu-SCOrch-Data-ManufacturerVehicle | SCOrch_Branch_Sprint1-All:01-01-01 | Created by App Studio |

## Playwright steps
- Created the data type "Manufacturer vehicle" in App Studio with local storage. A class created through the MCP (`AxLu-SCOrch-Data-MfrVehicle`) got no table: its list failed with `function pega.pr_read_from_stream(...) does not exist`, and App Studio would not register the existing class. The user chose to recreate the type in App Studio.
- Added the 18 fields in App Studio, so they become real table columns, which MCP-created properties do not. Field types were set explicitly because App Studio guesses them (Integer for "VIN number", for example).
- Tried the Records tab import of 6 rows (CSV, matched on VIN). Validation stopped at 0 % with "INativeSQLBuilder not initialized properly", and no rows were written.
- The Records tab shows each record as a stacked card that includes platform fields (Description, Message, Note, User, Work queue). The user added 6 sample records there. I overwrote all 18 fields of each one inline, so they hold the 5 application VINs plus `JHMCM56557C404453`, with values from D_VehicleList. I also deleted one blank record, as the user asked. A row saves when focus moves to another row.

- Duplicate check verified in the Records tab: adding a row with VIN `JHMCM56557C404453` is rejected with ".VIN: A vehicle with this VIN already exists." (seen in the server response; the grid shows only an error icon). Editing an existing record still saves. The test row was discarded; the table still holds 6 records.

## Decisions
- Class name `AxLu-SCOrch-Data-ManufacturerVehicle` (the story allowed for the name to be confirmed). The key is App Studio's generated `pyGUID`, and the business key VIN is the field `VIN`.
- The dropdown fields keep Text type with prompt lists, so values match the application's Vehicle class.

## Open items
- **Records import:** the App Studio CSV import fails on this instance ("INativeSQLBuilder not initialized properly", CustomerData database). Inline editing in the Records tab works.
- **Cleanup done:** deleted (Dev Studio, branch Sprint1-All) class metadata, 18 properties, report `DataTableEditorReport` and data pages `D_MfrVehicle`/`D_MfrVehicleList` of the abandoned class `AxLu-SCOrch-Data-MfrVehicle`, and the stray `VehicleIdentificationNumber` on `AxLu-SCOrch-Data-ManufacturerVehicle`. The empty class rules `AxLu-SCOrch-Data-MfrVehicle` / `History-...` remain in the base ruleset (not in the branch).

## PegaUnit tests
None exist for these rules.

## Testing
Manual test cases are not run by this skill. Run the US-1 test cases in [TestCases.md](../TestCases.md) after the branch is merged.
