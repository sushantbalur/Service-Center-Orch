# US-8 implementation: Finish the Customer field clean-up after the re-parenting

**Status:** Partially implemented (AC1 case-only duplicates accepted as a limitation; AC5 not checked)
**Branch:** Sprint1-All (created, approved), unmerged, waiting for review and merge
**Application:** SCOrch:01.01.01 on omnicom.pegademo.com
**Date:** 2026-12-15
**Story:** [US-8](../User%20Stories.md) in Sprint1

## Acceptance criteria
| AC | Criterion (short) | Status | Rules created or changed | How |
|---|---|---|---|---|
| AC1 | Each value mapped to one field, duplicates withdrawn, no remaining use | Partly | Withdrawn: Customer `Address`, `Customername`, `EmailAddress`, `PhoneNumber`, `TaxIdentificationNumber` (the table already maps those columns to `pyHomeStreet`, `pyFullName`, `pyEmail1`, `pyPhoneNumber`, `pyTIN`). Views `pyEdit` and `pyReview` repointed | MCP |
| AC2 | 12/13-digit Japanese tax ID: no validation error, stored unchanged | Done (config verified, not run-time tested) | None needed: `Person.pyTIN` override is text, max 20, no edit validate. The 5 seeded 13-digit IDs read back unchanged | MCP (read) |
| AC3 | Phone number filled for every seeded customer | Done | One-off activity `US8MigrateCustomers` (run by the user in Dev Studio, then deleted) set sample numbers +81-3-5555-0101, +81-6-5555-0102, +81-22-555-0103, +81-52-555-0104, +81-92-555-0105 on CUS-847291, CUS-562014, CUS-193758, CUS-704625, CUS-428539; verified through D_CustomerList | MCP + Dev Studio |
| AC4 | pySummary, pyDataPreview, pyDetails show the person fields with no errors or blank labels | Done (config checked, not run-time tested) | pySummary, pyDataPreview and pyPrimaryFields read only `.pyFullName`; `pyReview` (used by pyDetails) repointed to the Person fields | MCP (read) |
| AC5 | No new guardrail warnings above informational | Not checked | None | Needs Dev Studio |

## Rules changed
| Rule type | Name | Class | Ruleset | Action |
|---|---|---|---|---|
| View | pyEdit | AxLu-SCOrch-Data-Customer | SCOrch_Branch_Sprint1-All:01-01-01 | Updated (net: unchanged field set; briefly pointed at Person names, then reverted for the case-only fields) |
| View | pyReview | AxLu-SCOrch-Data-Customer | SCOrch_Branch_Sprint1-All:01-01-01 | Updated: Address→pyHomeStreet, EmailAddress→pyEmail1, PhoneNumber→pyPhoneNumber, TaxIdentificationNumber→pyTIN |
| Property | Address, Customername, EmailAddress, PhoneNumber, TaxIdentificationNumber | AxLu-SCOrch-Data-Customer | SCOrch_Branch_Sprint1-All:01-01-01 | Withdrawn |
| Property | Geographicregion, Lastinteractiondate, Nationality, Primarylanguage, RelatedAgreements, Communicationpreferences | AxLu-SCOrch-Data-Customer | SCOrch_Branch_Sprint1-All:01-01-01 | Branch copy, available (withdrawn, then restored) |
| Validate | Validate (requires CustomerID and pyFullName; overrides Data-Party-Person.Validate) | AxLu-SCOrch-Data-Customer | SCOrch_Branch_Sprint1-All:01-01-01 | Created |
| Declare expression | .Lastinteractiondate | AxLu-SCOrch-Data-Customer | SCOrch_Branch_Sprint1-All:01-01-01 | Withdrawn (Dev Studio) |
| Property | GeographicRegion, LastInteractionDate, Nationality, PrimaryLanguage, RelatedAgreements | AxLu-SCOrch-Data-Contact | SCOrch_Branch_Sprint1-All:01-01-01 | Branch copy, available (withdrawn, then restored) |

## Playwright steps
- Withdrew declare expression `.Lastinteractiondate` (constant date "20261210"): Save as into Sprint1-All, availability Withdrawn, checked in. The MCP cannot copy this rule type. Stored dates (2026-12-10) are kept.
- Deleted the one-off activity `US8MigrateCustomers` after the user ran it.
- Customer Records grid: tried entering phone numbers. Saves failed with "pyResponseMode1 / pyFirstName / pyLastName: This field may not be blank" from the inherited `Data-Party-Person.Validate`.

## Decisions
- **Option (b), confirmed by the user ("proceed"):** the Customer fields that differ from Person only in letter case (`Geographicregion` vs `GeographicRegion` and so on) stay on Customer as the source. The saved customer records hold their values under those names, and the customer list report rejected `.GeographicRegion` as "not a valid property". Withdrawing them would blank the data.
- `Communicationpreferences` stays as the preferences source, because `pyCorrPreferences` is a value list and can't be a report column.
- The Contact copies were restored because Contact's parent class could not be confirmed through the MCP.

## Problems found and fixed
- **Customer records could not be saved** after the re-parenting to Person: `Data-Party-Person.Validate` requires `pyFirstName`, `pyLastName` and `pyResponseMode1`, and the customer table (`pr_axlu_scorch_data_customer`, fully exposed, no BLOB) has no columns for them ("instance has properties which do not correspond to columns"). Fix: a Customer-level `Validate` that requires Customer ID and full name.
- **Obj-Browse on Customer failed** with SQL 42601 (syntax error); the one-off activity opens records by handle `AXLU-SCORCH-DATA-CUSTOMER <CustomerID>` instead (class key CustomerID, locking disabled).

## Open items
- **Case-only duplicates (AC1, accepted limitation):** Pega property keys are case-insensitive, so Customer `Geographicregion`, `Primarylanguage`, `Lastinteractiondate` (and Contact's equivalents) are overrides of the Person properties, not separate fields (`.GeographicRegion` is rejected on Customer). Data cannot be copied between them. Withdrawing the Customer copies would make the Person definitions apply; whether existing values still read back depends on the column mapping and needs a trial in a later sprint. Recorded as a known limitation.
- **Branch copies with no change:** the 11 restored properties now have identical branch copies. Delete them in Dev Studio before merging, or leave them in place; the merge is harmless.
- **Customer `pyEdit`** shows `pyCorrPreferences`, a value list, in a TextInput, while `pyReview` shows `Communicationpreferences`. This predates this story; align it during the migration.
- **AC5:** run the guardrail report on branch Sprint1-All in Dev Studio before merge (not run).
- **Data transform** `ManufacturerCustomer_JSON` automaps by name. After the withdrawals, the JSON keys `Customername`, `EmailAddress`, `PhoneNumber`, `Address` and `TaxIdentificationNumber` no longer match a property. US-2/US-3 must emit `pyFullName`, `pyEmail1`, `pyPhoneNumber`, `pyHomeStreet` and `pyTIN`, or the mapping must be made explicit.

## PegaUnit tests
None exist for these rules.

## Testing
Manual test cases are not run by this skill. Run the US-8 test cases in [TestCases.md](../TestCases.md) after the branch is merged.
