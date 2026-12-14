# US-7 implementation: Re-parent Customer to Data-Party-Person through a shared person class, and add the extra fields

**Status:** Partially implemented
**Branch:** Sprint0-All (created, approved), unmerged, waiting for review and merge. The class changes are in the base ruleset SCOrch 01-01-03 (see Decisions).
**Application:** SC Orch (SCOrch:01.01.01) on omnicom.pegademo.com
**Date:** 2026-12-14
**Story:** [US-7](../User%20Stories.md) in Sprint0

## Acceptance criteria
| AC | Criterion (short) | Status | Rules created or changed | How |
|---|---|---|---|---|
| AC1 | Customer's directed parent is AxLu-SCOrch-Data-Person, whose parent is Data-Party-Person | Done | Ruleset version SCOrch 01-01-03; Class AxLu-SCOrch-Data-Person (new); Class AxLu-SCOrch-Data-Customer | Playwright (Dev Studio, base ruleset, approved) |
| AC2 | The mapped fields use inherited `py*` properties; the shared fields exist once, on Data-Person | Partly | 5 new properties on Data-Person; 5 Customer properties withdrawn; Customer column mapping | MCP + Playwright |
| AC3 | The Customer REST response lands in the inherited and new fields | Partly | None | – |
| AC4 | No view, data page, report or reference points to a deleted property | Partly | Views: Customer pyEdit, pyPrimaryFields, pySummary, pyDataPreview, pyDetails; CarService Create; Report: Customer DataTableEditorReport | MCP |
| AC5 | The eight references to Customer still resolve, with no type change | Done | None needed | – |

What each criterion now does:
- **AC1:** `AxLu-SCOrch-Data-Person` (abstract, label "Person") derives from `Data-Party-Person`, with pattern parent `AxLu-SCOrch-Data`. `AxLu-SCOrch-Data-Customer` now has directed parent `AxLu-SCOrch-Data-Person`. Both were verified with `get-rule` (`pyDerivesFrom`).
- **AC2:**
  - Name, email, phone, address and tax ID now use the inherited `pyFullName`, `pyEmail1`, `pyPhoneNumber`, `pyHomeStreet` and `pyTIN`.
  - In the branch, Customer's own Customername, EmailAddress, PhoneNumber, Address and TaxIdentificationNumber are **withdrawn**.
  - Customer is stored in an **external table**, so the five `py*` fields are mapped to the existing columns (customername, emailaddress, phonenumber, address, taxidentificationnumber). The existing rows keep their data.
  - Nationality, PrimaryLanguage, GeographicRegion, LastInteractionDate and RelatedAgreements now exist on Data-Person.
  - Customer keeps its own lower-case copies (`Primarylanguage`, `Geographicregion`, `Lastinteractiondate` and the others). These are mapped to the external table's columns, and their names differ only in case, so they are not withdrawn yet (open item).
  - Communicationpreferences is kept, because `pyCorrPreferences` is a value list: it can't be mapped to a column or used in a report.
- **AC3:** `ManufacturerCustomer_JSON` (US-3) uses automap, so incoming keys only land in the `py*` fields if their names match. This can't be checked until the manufacturer endpoint exists.
- **AC4:**
  - The Customer views, the Customer report and the Car Service Create view now point to the `py*` fields.
  - `.PrimaryContact.FullName` in Customer pyEdit changed to `.PrimaryContact.pyFullName` (with US-8).
  - Guardrails and Find References have no MCP tool, so they were not run.
- **AC5:** the class name is unchanged, so the eight page references (Car Service, Repair Order, Vehicle, Invoice, Payment, Repair Part, Manufacturer, Contact) still resolve to the same class.

## Rules changed
| Rule | Where | Key / version | Change |
|---|---|---|---|
| Ruleset version SCOrch 01-01-03 | Base | – | New version, description "Sprint0 US-7/US-8 class re-parenting" |
| Class AxLu-SCOrch-Data-Person | Base, 01-01-03 | – | New abstract class, parent Data-Party-Person |
| Class AxLu-SCOrch-Data-Customer | Base | – | Directed parent `Data-` → AxLu-SCOrch-Data-Person; External mapping: 5 `py*` columns added |
| Properties Nationality, PrimaryLanguage, GeographicRegion, LastInteractionDate (Date), RelatedAgreements on Data-Person | Sprint0-All | `#20261214T134622.087` … `#134632.297` | Created |
| Customer pyEdit | Sprint0-All | `#20261214T134712.105 GMT` | Fields → `py*`; PrimaryContact display field → pyFullName |
| Customer pyPrimaryFields / pySummary / pyDataPreview / pyDetails | Sprint0-All | `#134741.003` / `#134756.530` / `#134759.128` / `#134801.654` | Name → pyFullName |
| CarService Create | Sprint0-All | `#20261214T134812.199 GMT` | Customer display field → `.Customer.pyFullName` |
| Customer DataTableEditorReport | Sprint0-All | `#20261214T135145.016 GMT` | 5 columns → `py*` |
| Customer properties CustomerName, EmailAddress, PhoneNumber, Address, TaxIdentificationNumber | Sprint0-All | `#135210.822` … `#135220.864` | Withdrawn |

## Playwright steps
| Step | Reason |
|---|---|
| SCOrch ruleset form → added version 01-01-03 → Save | User approved a new ruleset version for the re-parent |
| Create → SysAdmin → Class: AxLu-SCOrch-Data-Person (abstract, parent Data-Party-Person; Description and Usage on the History tab) → Save | Class rules are non-versioned, so they can't go in a branch |
| AxLu-SCOrch-Data-Customer class → directed parent → Save | Same |
| AxLu-SCOrch-Data-Customer class → External mapping → 5 rows for the `py*` fields → Save | Report columns on an external table must be mapped (error "Unexposed properties cannot be selected for classes mapped to external tables") |

## Decisions
- **Base ruleset change, approved by the user** ("open a new ruleset Scorch 01-01-03 for reparenting needs"). These class changes are live in the application now, not waiting in Sprint0-All. A review of the branch doesn't cover them.
- Customer already had rows in its external table (the story asked to re-parent before data exists). The column mapping keeps that data readable.
- The duplicates are withdrawn in the branch rather than deleted, so the change is reversible in review.

## Open items
- **Lower-case Customer copies:** decide whether to rename the external columns or map Data-Person's GeographicRegion, PrimaryLanguage, LastInteractionDate, Nationality and RelatedAgreements to them, then withdraw Customer's copies.
- **ManufacturerCustomer_JSON:** change it to explicit mappings onto the `py*` fields, or confirm that the JSON keys match, once the endpoint exists (US-3).
- **Customer pySummary, pyDataPreview and pyDetails** weren't re-read after the update. Open them in App Studio when reviewing the branch.
- **Guardrails and Find References** on the withdrawn properties: run them in Dev Studio before merge.
- **Customer pyPrimaryFields** has a warning from before this change: pyInheritParentLayout is a string, not a boolean.

## PegaUnit tests
None exist (`run-pegaunits` for Sprint0-All: 0 passed, 0 failed).

## Testing
Manual test cases are not run by this skill. Run the US-7 test cases in [TestCases.md](../TestCases.md) after the branch is merged.
