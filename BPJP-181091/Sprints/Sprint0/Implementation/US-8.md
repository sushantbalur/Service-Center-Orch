# US-8 implementation: Re-parent Contact to the shared person class, and add the extra fields

**Status:** Partially implemented
**Branch:** Sprint0-All (created, approved), unmerged, waiting for review and merge. The class changes are in the base ruleset (see [US-7](US-7.md)).
**Application:** SC Orch (SCOrch:01.01.01) on omnicom.pegademo.com
**Date:** 2026-12-14
**Story:** [US-8](../User%20Stories.md) in Sprint0

## Acceptance criteria
| AC | Criterion (short) | Status | Rules created or changed | How |
|---|---|---|---|---|
| AC1 | Contact's directed parent is AxLu-SCOrch-Data-Person | Done | Class AxLu-SCOrch-Data-Contact | Playwright (Dev Studio, base, approved) |
| AC2 | Contact defines only ContactID, FavorabilityRating and RelatedCustomerAccounts | Partly | 8 Contact properties withdrawn; Contact column mapping | MCP + Playwright |
| AC3 | A contact added on the Car Service Create view saves name, email and phone to the inherited fields | Partly | Contact column mapping | Playwright |
| AC4 | No view, data page or reference points to a deleted property | Done | Views: Contact pyEdit, pyPrimaryFields, pySummary, pyDetails, pyDataPreview; Customer pyEdit; CarService pyEdit, AssessException; Report: Contact DataTableEditorReport | MCP |

What each criterion now does:
- **AC1:** `AxLu-SCOrch-Data-Contact` now has directed parent `AxLu-SCOrch-Data-Person`, verified with `get-rule` (`pyDerivesFrom`).
- **AC2:**
  - Withdrawn in the branch: FullName, EmailAddress and PhoneNumber, which are replaced by the inherited pyFullName, pyEmail1 and pyPhoneNumber.
  - Also withdrawn: Nationality, PrimaryLanguage, GeographicRegion, LastInteractionDate and RelatedAgreements. These are the same names as on Data-Person, so Contact now inherits them, and they keep their columns because the names match.
  - **CommunicationPreferences is still on Contact.** The inherited `pyCorrPreferences` is a value list, which isn't the same type, so the value can't simply be moved across (same decision as US-7).
- **AC3:**
  - Pega treats Contact's table (`pr_AxLu_SCOrch_Data_Contact`) as external: the report update failed with "Unexposed properties cannot be selected for classes mapped to external tables".
  - Without a mapping, the `py*` values would not be saved, so `.pyFullName`, `.pyEmail1` and `.pyPhoneNumber` are now mapped to the existing columns fullname, emailaddress and phonenumber. Name, email and phone therefore save to the inherited fields into the same columns as before, and existing rows keep their values.
  - Still missing: the Car Service `Create` view has only Vehicle and Customer (US-1); Contact is not on it.
- **AC4:**
  - Every view that showed the withdrawn properties now uses `py*`:
    - Contact pyEdit, pyPrimaryFields, pySummary, pyDetails and pyDataPreview
    - `.PrimaryContact.pyFullName` in Customer pyEdit
    - `.Contact.pyFullName` in CarService pyEdit and AssessException
  - A full-text search for `Contact.FullName` found only those three views.
  - The Contact report now uses the `py*` fields.

## Rules changed
| Rule | Where | Key | Change |
|---|---|---|---|
| Class AxLu-SCOrch-Data-Contact | Base (non-versioned) | – | Directed parent → AxLu-SCOrch-Data-Person; External mapping: .pyFullName → fullname, .pyEmail1 → emailaddress, .pyPhoneNumber → phonenumber |
| Contact pyEdit | Sprint0-All | `#20261214T135249.269 GMT` | Email → pyEmail1, name → pyFullName, phone → pyPhoneNumber |
| Contact pyPrimaryFields / pySummary / pyDetails | Sprint0-All | `#135259.575` / `#135302.116` / `#135310.164` | Name → pyFullName |
| Contact pyDataPreview | Sprint0-All | `#20261214T135320.883 GMT` | Title `@P .pyFullName` |
| Customer pyEdit | Sprint0-All | `#20261214T134712.105 GMT` | PrimaryContact display field → `.PrimaryContact.pyFullName` |
| CarService AssessException | Sprint0-All | `#20261214T135336.420 GMT` | Contact display field → `.Contact.pyFullName` |
| CarService pyEdit | Sprint0-All | `#20261214T135356.570 GMT` | Contact display field → `.Contact.pyFullName` |
| Contact DataTableEditorReport | Sprint0-All | `#20261214T140546.126 GMT` | Columns 18, 21, 26 → pyFullName, pyEmail1, pyPhoneNumber (list and UI fields) |
| Contact properties FullName, EmailAddress, PhoneNumber, Nationality, PrimaryLanguage, GeographicRegion, LastInteractionDate, RelatedAgreements | Sprint0-All | `#135359.155` … `#135416.487` | Withdrawn |

## Playwright steps
| Step | Reason |
|---|---|
| AxLu-SCOrch-Data-Contact class → directed parent AxLu-SCOrch-Data-Person → Save | Class rules are non-versioned; the user approved the base change |
| AxLu-SCOrch-Data-Contact class → External mapping → 3 rows → Save; verified with `get-rule` (`pxColumnMap`) | Without the mapping the inherited fields are not saved on an external table |

## Decisions
- Withdrawn, not deleted, so that review can still reverse the change.
- The `py*` fields are mapped to the existing columns rather than new ones, so existing contacts keep their name, email and phone with no data migration.
- CommunicationPreferences is kept, for the same reason as in US-7.

## Open items
- **Add Contact to the Car Service Create view** (AC3; CM-5 lists it as a creation field).
- **Guardrails and Find References** on the withdrawn properties: run them in Dev Studio before merge.
- **The class change and the column mapping** are in the base, not in the branch. If the branch is rejected, revert them by hand.

## PegaUnit tests
None exist (`run-pegaunits` for Sprint0-All: 0 passed, 0 failed).

## Testing
Manual test cases are not run by this skill. Run the US-8 test cases in [TestCases.md](../TestCases.md) after the branch is merged.
