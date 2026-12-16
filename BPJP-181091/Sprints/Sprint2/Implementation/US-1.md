# US-1 implementation: Revamp the Car Service Create screen to the Sprint2 UI frame

**Status:** Partially implemented. Built in full; AC1 and AC6 differ from the frame (accepted); the portal checks of the custom UI are still to do.
**Branch:** Sprint2-All (created, approved), unmerged, waiting for review and merge
**Application:** SCOrch:01.01.01 on omnicom.pegademo.com
**Date:** 2026-12-16
**Story:** [US-1](../User%20Stories.md) in Sprint2

## Feasibility (before any change)
First run: the custom component's ruleset SushCustComp was not in SCOrch's stack, and the user chose "Stop and resolve first". The user then added SushCustComp:01-01 to SCOrch, and the rerun found US-1 fully implementable. Details are in [execution-plan.md](execution-plan.md).

## Acceptance criteria
| AC | Criterion (short) | Status | Rules created or changed | How |
|---|---|---|---|---|
| AC1 | Two-panel screen as in the frame, breadcrumb, nothing selected | Partly | View `Create` template → `Areteans_SushLib_CarServiceCreate` | MCP + DX component |
| AC2 | VIN search filters as the user types, count badge, selected card checked, Vehicle required | Done (built); portal check pending | Component | DX component |
| AC3 | Customer card shows the name with a check; Customer required | Done (built); portal check pending | Component | DX component |
| AC4 | Contact chips list only that customer's contacts; empty Contact gets the primary contact | Done (built); portal check pending | Component; `DefaultContactFromCustomer` unchanged | DX component |
| AC5 | Progress ring and checklist update at once ("n of 2") | Done (built); portal check pending | Component | DX component |
| AC6 | Create service / Ctrl+Enter creates the case only when Vehicle and Customer are set; Cancel, close and Esc leave | Partly | Component; `ValidateVehicleAndCustomer` unchanged | DX component, DX API |
| AC7 | Keyboard, focus, labels, WCAG 2.1 AA | Done (built); portal check pending | Component | DX component |

Evidence from the DX API on case C-191050:
- Create with no values was rejected with "Select a vehicle (VIN)." and "Select a customer.", the same messages as today.
- With VIN KMHEC4A46EU547892 and customer CUS-847291, the case moved to Vehicle Intake.
- `D_CustomerContactList[CUS-847291]` returns Margaret Chen.

## Rules changed
| Rule type | Name | Class | Ruleset | Action |
|---|---|---|---|---|
| View | Create | AxLu-SCOrch-Work-CarService | SCOrch_Branch_Sprint2-All:01-01-01 | Updated: template `DefaultForm` → `Areteans_SushLib_CarServiceCreate`. The Vehicle, Customer and Contact fields stay in region Fields in that order. |
| Component | Areteans_SushLib_CarServiceCreate (Template/FORM 1.0.0) | – | SushCustComp:01-01-01 | Created. Published from DX repo branch `feat/car-service-create-template`, outside the Pega branch. |

## Playwright steps
None.

## Decisions
- Component contract approved as proposed. The component has its own footer with Cancel and Create service, and Pega's standard Cancel and Submit still show below it, because no documented API hides them.
- The search loads each list once (up to 500 rows) and filters in the browser. `D_VehicleList` and `D_CustomerList` ignored the server filter and count in a live check.
- SushCustComp was added to the SCOrch application by the user, before the rerun.

## Open items
- **AC1/AC6 deviation:** two sets of buttons on the screen (accepted).
- **Portal check needed:**
  - whether Create service and Cancel work with the context name as the container ID
  - Ctrl+Enter and Esc, focus and screen-reader labels
  - the contact chip names: `D_CustomerContactList` returns `FullName`, not `pyFullName`, so the chips may show no names
- **View config:** the server dropped the custom view config properties (label, data page names, maxResults) and kept `NumCols`. The component uses its defaults, which are the same values.
- **Large tables:** filtering on the server needs a report-definition source for `D_VehicleList` and `D_CustomerList`.
- **AC4 data:** each customer has 0 or 1 contacts (Sprint1 US-7 open item).
- **Component review minors:** for a moment after a customer change, the old contacts show. Esc cancels even when focus is in a search box.
- **DX repo:** the PR for `feat/car-service-create-template` is the team's to review and merge. `check-component.mjs` fails on Windows ("spawn npx ENOENT").

## PegaUnit tests
None exist.

## Testing
Manual test cases are not run by this skill. Run the US-1 test cases in [TestCases.md](../TestCases.md) after the branch is merged.
