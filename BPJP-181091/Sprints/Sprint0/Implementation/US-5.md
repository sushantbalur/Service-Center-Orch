# US-5 implementation: Confirm the Application Control Agent persona and the Summarize Findings AI step

**Status:** Implemented
**Branch:** Sprint0-All (created, approved), unmerged, waiting for review and merge
**Application:** SC Orch (SCOrch:01.01.01) on omnicom.pegademo.com
**Date:** 2026-12-14
**Story:** [US-5](../User%20Stories.md) in Sprint0

## Acceptance criteria
| AC | Criterion (short) | Status | Rules created or changed | How |
|---|---|---|---|---|
| AC1 | The business's keep-or-remove decision for each item is recorded in the requirements repo | Done | None | Decision given by the product owner on 2026-12-14: keep both the Application Control Agent persona and the Summarize Findings step |
| AC2 | A removed persona or step is not in the application | Done | None | Nothing was removed, so there was nothing to take out |

What each criterion now does:
- **AC1:** this needs a decision by the business, which this skill can't make or record. The decision belongs in `User Stories.md` or a review revision, which are other people's documents. The review accepted keeping both items for now (story notes).
- **AC2:** depends on AC1. With "keep" as the current position, nothing is removed.

Current state found in the application (read only):
- **Summarize Findings:** present as an AI agent step in `DamageDiagnosis_Flow` (Repair Order, `AxLu-SCOrch-Work-RepairOrder`).
- **Application Control Agent persona:** no rule or data instance named "Application Control Agent" / "ControlAgent" was found (rule and data index searched). It may not have come through the import, or it may be named differently. Confirm this during the business review.

## Rules changed
None.

## Playwright steps
None.

## Decisions
- Nothing was built or removed: the story is a scope decision ("Won't this release unless the business confirms"), and the agreed position is to keep both items.

## Open items
- **Add the Application Control Agent persona:** the decision is to keep it, but no persona with that name exists in the application yet. Add it, with its access group and portal, in a follow-up story, or confirm that it exists under another name.
- **Summarize Findings licensing:** the step is kept, so confirm that the GenAI licence covers it in every environment.

## PegaUnit tests
None exist (`run-pegaunits` for Sprint0-All: 0 passed, 0 failed).

## Testing
Manual test cases are not run by this skill. Run the US-5 test cases in [TestCases.md](../TestCases.md) after the branch is merged.
