# US-3 implementation: Change the Create screen title to "Spa your car"

**Status:** Implemented (user confirmed the updated title after running a Car Service case)
**Branch:** Sprint2-All (existing, approved), unmerged, waiting for review and merge
**Application:** SCOrch:01.01.01 on omnicom.pegademo.com
**Date:** 2026-12-22
**Story:** [US-3](../User%20Stories.md) in Sprint2

## Acceptance criteria
| AC | Criterion (short) | Status | Rules created or changed | How |
|---|---|---|---|---|
| AC1 | The left-panel title reads exactly "Spa your car" | Done | View `Create`; Field Value `pyCaption Spa your car` | Full rule readback confirms the view heading and root label use `@L Spa your car`; user confirmed the title is reflected in the portal. |
| AC2 | The other left-panel elements remain as in the UI frame | Done | View `Create`; component `Areteans_SushLib_CarServiceCreate` | Portal snapshot retained the chip, help text, progress ring, checklist and illustration. |
| AC3 | Screen reader and heading use "Spa your car" | Done | View `Create`; Field Value `pyCaption Spa your car` | Accessibility snapshot exposes a level-2 heading named "Spa your car". Screen-reader speech was not separately tested. |

## Rules changed
| Rule type | Name | Class | Ruleset | Action |
|---|---|---|---|---|
| View | Create | AxLu-SCOrch-Work-CarService | SCOrch_Branch_Sprint2-All:01-01-01 | Updated `pyDefaultHeading` and root view label to `@L Spa your car`; full rule readback confirmed. |
| Field Value | pyCaption Spa your car | AxLu-SCOrch-Work-CarService | SCOrch_Branch_Sprint2-All:01-01-01 | Created with localized value "Spa your car". |
| Field Value | pyCaption CarServiceCreateTitle | AxLu-SCOrch-Work-CarService | SCOrch_Branch_Sprint2-All:01-01-01 | Created during the initial binding attempt; not used by the final view. |
| Component | Areteans_SushLib_CarServiceCreate (Template/FORM 1.0.0) | – | SushCustComp:01-01-01 | Updated with localized title support and published; component PR `sushantbalur/pegacustcomps#16` is open. |

## Playwright steps
- Opened the Create screen after the title update and checked the visible title and the remaining left-panel content; the accessibility snapshot exposed "Spa your car" as a level-2 heading.
- After the Pega session expired, the user reauthenticated, ran a Car Service case and confirmed the updated title was reflected.

## Decisions
- Used a Pega Field Value and `@L Spa your car` in both `pyDefaultHeading` and the root view label so the title is localizable rather than hard-coded.
- The initial `@L CarServiceCreateTitle` binding did not resolve as expected at runtime. The final view uses the matching `pyCaption Spa your car` Field Value instead.

## Open items
- The heading's accessible name was verified, but screen-reader speech was not independently tested.
- Review whether the unused `pyCaption CarServiceCreateTitle` Field Value can be safely removed.
- Review and merge the DX component PR; leave Pega branch `Sprint2-All` unmerged for team review.

## PegaUnit tests
No PegaUnit tests exist for the changed view or Field Value.

## Testing
The user confirmed the updated title after reauthenticating and running a Car Service case. No Sprint2 `TestCases.md` is present in the repo; run the team's applicable US-3 cases after the branch is merged.
