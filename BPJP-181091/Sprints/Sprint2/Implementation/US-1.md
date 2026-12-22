# US-1 implementation: Revamp the Car Service Create screen to the Sprint2 UI frame

**Status:** Partially implemented. Built in full and reworked to the frame after a live check; the empty-submit messages and keyboard/screen-reader checks (AC6, AC7) are still to do.
**Branch:** Sprint2-All (created, approved), unmerged, waiting for review and merge
**Application:** SCOrch:01.01.01 on omnicom.pegademo.com
**Date:** 2026-12-16
**Story:** [US-1](../User%20Stories.md) in Sprint2

## Feasibility (before any change)
First run: the custom component's ruleset SushCustComp was not in SCOrch's stack, and the user chose "Stop and resolve first". The user then added SushCustComp:01-01 to SCOrch, and the rerun found US-1 fully implementable. Details are in [execution-plan.md](execution-plan.md).

## Acceptance criteria
| AC | Criterion (short) | Status | Rules created or changed | How |
|---|---|---|---|---|
| AC1 | Two-panel screen as in the frame, breadcrumb, nothing selected | Done (portal checked) | View `Create` template → `Areteans_SushLib_CarServiceCreate` | MCP + DX component |
| AC2 | VIN search filters as the user types, count badge, selected card checked, Vehicle required | Done (portal checked) | Component | DX component |
| AC3 | Customer card shows the name with a check; Customer required | Done (portal checked) | Component | DX component |
| AC4 | Contact chips list only that customer's contacts; empty Contact gets the primary contact | Done (portal checked) | Component; Contact properties `FullName`, `EmailAddress` | DX component + MCP |
| AC5 | Progress ring and checklist update at once ("n of 2") | Done (portal checked) | Component | DX component |
| AC6 | Create service / Ctrl+Enter creates the case only when Vehicle and Customer are set; Cancel, close and Esc leave | Partly: create, Cancel and Esc checked; empty-submit messages and Ctrl+Enter not rechecked in the portal | Component; `ValidateVehicleAndCustomer` unchanged | DX component, DX API |
| AC7 | Keyboard, focus, labels, WCAG 2.1 AA | Built; keyboard and screen-reader check pending | Component | DX component |

Evidence:
- DX API on case C-191050: create with no values was rejected with "Select a vehicle (VIN)." and "Select a customer."; with VIN KMHEC4A46EU547892 and customer CUS-847291 the case moved to Vehicle Intake.
- Portal, after the rework: VIN KMHEC4A46EU547892, customer Hiroshi Tanaka and contact Margaret Chen created C-191067, which moved to Vehicle Intake. Cancel and Esc show Pega's "Discard unsaved changes?" prompt. A customer with no contacts (Takeshi Kobayashi) shows the primary-contact hint.

## Rules changed
| Rule type | Name | Class | Ruleset | Action |
|---|---|---|---|---|
| View | Create | AxLu-SCOrch-Work-CarService | SCOrch_Branch_Sprint2-All:01-01-01 | Updated: template `DefaultForm` → `Areteans_SushLib_CarServiceCreate`. The Vehicle, Customer and Contact fields stay in region Fields in that order. |
| Property | FullName | AxLu-SCOrch-Data-Contact | SCOrch_Branch_Sprint2-All | Created (Text, 256). `D_CustomerContactList` returns it; without it, creating a case with a contact failed with 400 "undefined property pyWorkPage.Contact.FullName". |
| Property | EmailAddress | AxLu-SCOrch-Data-Contact | SCOrch_Branch_Sprint2-All | Created (Text, 256), same reason. |
| Component | Areteans_SushLib_CarServiceCreate (Template/FORM 1.0.0) | – | SushCustComp:01-01-01 | Created from DX repo branch `feat/car-service-create-template`, then reworked to the frame and republished from `feat/car-service-create-frame`. |

## Playwright steps
Portal checks only (no rule changes): opened Create › Car Service at 1600×1000, compared it with the frame, and exercised the pickers, Create service, Cancel and Esc.

## Rework after the live check
The first version stacked into one column in the 715 px create pop-up, showed garbled tick and close glyphs, used radio buttons, tagged customers with "VIN", and sat above Pega's own action row. The rework (DX branch `feat/car-service-create-frame`):
- two panels side by side; the pop-up widened to about 1250 px and filled edge to edge
- frame look: two-line title, green outline ring, checklist with values, VIN cards, collapsing customer card, contact chips with initials, key-cap footer, gradient Create service
- Pega's modal title bar and its Cancel / Fill with sample data / Submit row are hidden while this screen is open
- the minimise button was left out (no documented platform minimise)

## Decisions
- Component contract and change plan approved as proposed by the user.
- Pega's action row and modal header are hidden with CSS scoped to this component (`:has()` on its root). No documented Constellation API hides them. If a platform upgrade changes the markup, Pega's row reappears; nothing breaks.
- The search loads each list once (up to 500 rows) and filters in the browser. `D_VehicleList` and `D_CustomerList` ignored the server filter and count in a live check.
- SushCustComp was added to the SCOrch application by the user, before the rerun.

## Open items
- **Portal checks left:** the required-field messages on an empty Create service, Ctrl+Enter, keyboard-only use, focus and screen-reader labels.
- **Pega DOM dependency:** the hidden header and action row rely on Pega's markup; recheck after a platform upgrade.
- **Cosmos version:** the library is built on Cosmos 9.5.5; the platform warns to update to 9.25.1.
- **View config:** the server dropped the custom view config properties (label, data page names, maxResults) and kept `NumCols`. The component uses its defaults, which are the same values.
- **Large tables:** filtering on the server needs a report-definition source for `D_VehicleList` and `D_CustomerList`.
- **AC4 data:** each customer has 0 or 1 contacts (Sprint1 US-7 open item); Takeshi Kobayashi has none.
- **Test cases left in the portal:** C-191063, C-191067 and other drafts from the checks.
- **DX repo:** the PRs for `feat/car-service-create-template` and `feat/car-service-create-frame` are the team's to review and merge. `check-component.mjs` fails on Windows ("spawn npx ENOENT"); the review-component step was not run.

## PegaUnit tests
None exist.

## Testing
Manual test cases are not run by this skill. Run the US-1 test cases in [TestCases.md](../TestCases.md) after the branch is merged.
