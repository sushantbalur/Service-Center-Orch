# US-1 implementation: Require Vehicle and Customer when a Car Service case is created

**Status:** Partially implemented
**Change request:** None. This application has no ChangeRequest case type. All changes are in branch **BP-51** (ruleset `SCOrch_Branch_BP-51` 01-01-01), which is left unmerged as the review unit. Waiting for review approval (not approved or merged by the skill).
**Application:** SCOrch:01.01.01 on omnicom.pegademo.com
**Date:** 2026-12-14
**Story:** [US-1](../User%20Stories.md) in Pre-Sprint

## Acceptance criteria
| AC | Criterion (short) | Status | Rules created or changed | How |
|---|---|---|---|---|
| AC1 | No Vehicle: required-field error, no case created | Done | Case type: pyDefault (new Create stage); Flow: CreateForm_Default; Flow action: Create; View: Create; Validate: ValidateVehicleAndCustomer; Property: Vehicle (AxLu-SCOrch-Work-CarService) | MCP |
| AC2 | No Customer: required-field error, no case created | Done | Same Create stage, view, flow action and validate rule; Property: Customer (AxLu-SCOrch-Work-CarService) | MCP |
| AC3 | VIN and Customer given: case created, Fetch Manufacturer Data runs with that VIN | Partly | Data page: D_Vehicle, D_Customer (lookup by class key); Property: Vehicle, Customer (key mapping) | MCP |

## Rules changed
| Rule type | Name | Class | Ruleset | Action |
|---|---|---|---|---|
| Case type | pyDefault (Car Service) | AxLu-SCOrch-Work-CarService | SCOrch_Branch_BP-51:01-01-01 | Updated: Create stage inserted as PRIM0 (initialization stage, process CreateForm_Default); Vehicle Intake and later stages renumbered PRIM1–PRIM7; Vehicle Intake no longer the initialization stage |
| Flow | CreateForm_Default | AxLu-SCOrch-Work-CarService | SCOrch_Branch_BP-51:01-01-01 | Created: screen flow Start → Create assignment → End |
| Flow action | Create | AxLu-SCOrch-Work-CarService | SCOrch_Branch_BP-51:01-01-01 | Created: view Create, validation ValidateVehicleAndCustomer |
| View | Create | AxLu-SCOrch-Work-CarService | SCOrch_Branch_BP-51:01-01-01 | Created: Vehicle (combobox from D_VehicleList, shows VIN) and Customer (combobox from D_CustomerList), both required |
| Validate | ValidateVehicleAndCustomer | AxLu-SCOrch-Work-CarService | SCOrch_Branch_BP-51:01-01-01 | Created: "Select a vehicle (VIN)." when `.Vehicle.VehicleIdentificationNumber` is empty; "Select a customer." when `.Customer.CustomerID` is empty |
| Property | Vehicle | AxLu-SCOrch-Work-CarService | SCOrch_Branch_BP-51:01-01-01 | Created: data reference to AxLu-SCOrch-Data-Vehicle through D_Vehicle, keyed by VehicleIdentificationNumber |
| Property | Customer | AxLu-SCOrch-Work-CarService | SCOrch_Branch_BP-51:01-01-01 | Created: data reference to AxLu-SCOrch-Data-Customer through D_Customer, keyed by CustomerID |
| Data page | D_Vehicle | AxLu-SCOrch-Data-Vehicle | SCOrch_Branch_BP-51:01-01-01 | Updated: parameter pyGUID replaced by VehicleIdentificationNumber, mapped to the class key |
| Data page | D_Customer | AxLu-SCOrch-Data-Customer | SCOrch_Branch_BP-51:01-01-01 | Updated: parameter pyGUID replaced by CustomerID, mapped to the class key |
| View | CaptureCustomerComplaints | AxLu-SCOrch-Work-CarService | SCOrch_Branch_BP-51:01-01-01 | Updated, then restored to its imported content (Vehicle and Customer from an earlier attempt moved to the Create view) |
| Flow action | CaptureCustomerComplaints | AxLu-SCOrch-Work-CarService | SCOrch_Branch_BP-51:01-01-01 | Updated, then restored (validation from an earlier attempt removed; now on the Create flow action) |

Lookups checked after the data page change: `D_Vehicle` with a seeded VIN and `D_Customer` with a seeded customer ID each returned the record.

## Playwright steps
None. All work went through the MCP.

## Decisions
- **Built the Create stage the story names.** The story's Pega context is "Car Service case type › Create stage › Create view", and the application had neither. An earlier run of this skill stopped here and asked for a decision. This run treats the story as the specification. It adds a Constellation Create stage in front of Vehicle Intake: the standard `CreateForm_Default` screen flow with one `Create` step. Vehicle and Customer are therefore captured before the case moves on, rather than in the first Vehicle Intake step.
- **Required on the view and enforced on the server.** The view marks both fields required. A validate rule on the Create flow action also blocks submit, because on 2026-12-13 the view flag alone was not enforced when the assignment was submitted through the DX API.
- **Re-keyed the two lookups.** The Blueprint generated D_Vehicle and D_Customer with a `pyGUID` parameter and no key mapping. A selected vehicle or customer therefore never loaded ("No records were found for the lookup with keys: VehicleIdentificationNumber=null"). Both now look up by the class key, and the case properties pass the selected key. This is the part of AC3 that US-1 can deliver: the VIN chosen at creation is on the case as `.Vehicle.VehicleIdentificationNumber`.
- **Moved the fields from CaptureCustomerComplaints.** That view and flow action are back to their imported state, so Vehicle and Customer are asked for once.
- **Branch BP-51 used as the review unit.** It is the application's branch preference and holds the imported rules. No ChangeRequest case type exists to create.

## Open items
- **AC3 depends on US-3.** "Fetch Manufacturer Data" (`Utility1` in `VehicleIntake_Flow`) still runs `pzRunDataTransform` with no data transform (rule warning "This field may not be blank"). It cannot call the manufacturer service with the VIN until US-3 binds the connector. Suggest adding "Depends on US-3" to US-1 in `User Stories.md`.
- **Stage IDs moved.** Car Service cases created before this change hold the old stage IDs: PRIM0 was Vehicle Intake and is now Create. Withdraw the test cases C-191019, C-191020 and C-191021 from 2026-12-13 rather than continuing them.
- **When the case is saved.** With a Create stage, Constellation opens the Create view before the case enters Vehicle Intake. Whether a case ID is already assigned while the Create view is open is platform behaviour. TC-1-01 and TC-1-02 should check that no Vehicle Intake work exists after an empty submit.
- **Same key defect elsewhere.** Other generated data pages, for example D_Contact, probably have the same `pyGUID` parameter without a key mapping. That matters for US-7 and US-8, and was not changed here (out of scope).
- **Pre-existing warnings, unchanged:**
  - CaptureCustomerComplaints flow action: `pySections` has 2 items, and both `pyViewReference` and `pySectionReference` are set.
  - ValidateVehicleAndCustomer: `pyColumnExpanded` is a string where the schema expects a boolean.
  - `VehicleIntake_Flow` is in draft mode.
- **Branch summary not refreshed.** Every write returned "Rule write succeeded, but the completed branch summary was not updated". The rules are saved, but the branch summary in App Studio may lag until it is refreshed.

## Testing
Not done by this skill. Run the US-1 test cases in [TestCases.md](../TestCases.md) after branch BP-51 is reviewed.
