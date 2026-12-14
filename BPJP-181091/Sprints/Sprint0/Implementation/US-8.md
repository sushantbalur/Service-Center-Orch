# US-8 implementation: Re-parent Contact to the shared person class, and add the extra fields

**Status:** Blocked
**Branch:** Sprint0-All (created, approved), unmerged, waiting for review and merge. Nothing for this story is in it.
**Application:** SC Orch (SCOrch:01.01.01) on omnicom.pegademo.com
**Date:** 2026-12-14
**Story:** [US-8](../User%20Stories.md) in Sprint0

## Acceptance criteria
| AC | Criterion (short) | Status | Rules created or changed | How |
|---|---|---|---|---|
| AC1 | Contact's directed parent is AxLu-SCOrch-Data-Person | Blocked | None | – |
| AC2 | Contact defines only ContactID, FavorabilityRating and RelatedCustomerAccounts | Blocked | None | – |
| AC3 | A contact added on the Car Service Create view saves name, email and phone to the inherited fields | Blocked | None | – |
| AC4 | No view, data page or reference points to a deleted property | Blocked | None | – |

What each criterion now does:
- **All:** prerequisite US-7 is Blocked. `AxLu-SCOrch-Data-Person` doesn't exist yet. Re-parenting `AxLu-SCOrch-Data-Contact` has the same limit as Customer: class rules are non-versioned and can't be changed in a branch (see [US-7](US-7.md)).
- **AC3, a further gap:** the Car Service `Create` view has only Vehicle and Customer (US-1). Contact is not on it yet, although CM-5 lists it as a creation field.

## Rules changed
None.

## Playwright steps
None.

## Decisions
- Not started, because it depends on US-7 (story note: "This story depends on US-7, which creates the shared class").

## Open items
- Follows the US-7 decision on how to re-parent.
- References to check afterwards: Car Service.Contact, Customer.Primary Contact, Customer.Related Contacts, Manufacturer.Contact.
- Add Contact to the Car Service Create view (AC3) once Contact uses the inherited fields.

## PegaUnit tests
None exist (`run-pegaunits` for Sprint0-All: 0 passed, 0 failed).

## Testing
Manual test cases are not run by this skill. Run the US-8 test cases in [TestCases.md](../TestCases.md) after the story is built and merged.
