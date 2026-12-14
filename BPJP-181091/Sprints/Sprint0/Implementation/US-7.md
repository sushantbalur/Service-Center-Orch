# US-7 implementation: Re-parent Customer to Data-Party-Person through a shared person class, and add the extra fields

**Status:** Blocked
**Branch:** Sprint0-All (created, approved), unmerged, waiting for review and merge. Nothing for this story is in it.
**Application:** SC Orch (SCOrch:01.01.01) on omnicom.pegademo.com
**Date:** 2026-12-14
**Story:** [US-7](../User%20Stories.md) in Sprint0

## Acceptance criteria
| AC | Criterion (short) | Status | Rules created or changed | How |
|---|---|---|---|---|
| AC1 | Customer's directed parent is AxLu-SCOrch-Data-Person, whose parent is Data-Party-Person | Blocked | None | – |
| AC2 | The six mapped fields use inherited `py*` properties; the shared fields exist once, on Data-Person | Blocked | None | – |
| AC3 | The Customer REST response lands in the inherited and new fields | Blocked | None | – |
| AC4 | No view, data page, report or reference points to a deleted property | Blocked | None | – |
| AC5 | The eight references to Customer still resolve, with no type change | Blocked | None | – |

What each criterion now does:
- **AC1:** can't be done in a branch. `AxLu-SCOrch-Data-Customer` is a class rule (`RULE-OBJ-CLASS AXLU-SCORCH-DATA-CUSTOMER`), which is **non-versioned**: it has no version and no branch copy. Changing its directed parent through the MCP with a branch ID makes Pega try to move the existing record into the branch ruleset. The platform refuses that ("This record is non-versioned and already exists and can not be moved to a different ruleset", per the `rules-rule-obj-class` guide). The only way is to edit the base class rule in `SCOrch`, and this skill and the Infinity Authoring plugin never write to the base ruleset. That change would also skip branch review and change the shared application at once.
- **AC2 to AC5:** they depend on AC1. The `py*` fields only exist on Customer once it inherits from `Data-Party-Person`, and replacing the generated properties also means deleting base rules (Customername, Email address, Phone number and so on). A branch can't delete base rules through the MCP.

Not built either: creating `AxLu-SCOrch-Data-Person` and its five shared fields on their own, in the branch, is possible. On its own it gives nothing usable, and it would leave Customer and Contact with duplicate fields, so it was left out.

## Rules changed
None.

## Playwright steps
None.

## Decisions
- Stopped instead of changing the base class rule, because of the plugin rule "never write directly to the base ruleset".

## Open items
- **Decision needed: how to re-parent.** Choose one:
  1. A developer (or this skill, with explicit approval) changes the directed parent of `AxLu-SCOrch-Data-Customer` (and later Contact) **directly in SCOrch** in dev. Then the branch does the rest: properties, mappings, views and references. Do this before any case data exists (story note).
  2. Create a **new** class in the branch, for example `AxLu-SCOrch-Data-Person-Customer`, with the right parent from the start. Then move the eight references and the data pages to it, and retire the generated Customer class. This stays reviewable in the branch but is a larger change.
- **References to check after the re-parent** (AC4/AC5): Car Service.Customer, Repair Order.Customer, Vehicle.Owner, Invoice.Customer, Payment.Customer, Repair Part.Customer, Manufacturer.Customer, Contact.Related Customer Accounts. Also the Create view (displays `.Customer.Customername`), D_Customer, D_CustomerList, `ManufacturerCustomer_JSON` (US-3, automap: the JSON keys must then match the `py*` names, or switch to explicit mappings) and the Customer table mapping.
- **Guardrails and Find References** (AC4) have no MCP tool. They are checked in Dev Studio.

## PegaUnit tests
None exist (`run-pegaunits` for Sprint0-All: 0 passed, 0 failed).

## Testing
Manual test cases are not run by this skill. Run the US-7 test cases in [TestCases.md](../TestCases.md) after the story is built and merged.
