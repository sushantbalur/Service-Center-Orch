# US-6 implementation: Check the Car Service charge and invoice views after the type change

**Status:** Implemented
**Branch:** Sprint0-All (created, approved), unmerged, waiting for review and merge
**Application:** SC Orch (SCOrch:01.01.01) on omnicom.pegademo.com
**Date:** 2026-12-14
**Story:** [US-6](../User%20Stories.md) in Sprint0

## Acceptance criteria
| AC | Criterion (short) | Status | Rules created or changed | How |
|---|---|---|---|---|
| AC1 | Service charges shows as a list of Service Charge rows, with Service task as a Service Task reference | Done | None (checked only) | MCP (read) |
| AC2 | Consolidated invoice amount includes every service charge and every resolved repair charge | Done | Declare Expressions: ServiceCharge .ServiceChargeAmount, .NetChargeAmount; RepairCharge .RepairChargeAmount, .NetRepairCharge; CarService .TotalServiceAmount, .TotalRepairAmount, .ConsolidatedInvoiceAmount | Playwright (Dev Studio) |

What each criterion now does:
- **AC1:** the type change was reverted correctly. `ServiceCharges` is an embedded Page List of `AxLu-SCOrch-Data-ServiceCharge`, and the Car Service `pyEdit` view shows it as an editable table (EmbeddedDataMulti, `pyPrimaryFields` columns, add/edit through `pyEdit`). The rows open in Service Charge's own `pyEdit` view. The views didn't need repairing.
- **AC2:** the seven declare expressions were placeholders that returned `0`. They now calculate:
  - Service charge amount = `.TaskQuantity * .UnitCharge`
  - Net charge amount = `.ServiceChargeAmount - .DiscountAmount + .TaxAmount`
  - Repair charge amount = `.PartsCost + .LabourCost`
  - Net repair charge = `.RepairChargeAmount - .DiscountAmount + .TaxAmount`
  - Total service amount = `@(Pega-RULES:ExpressionEvaluators).sum(.ServiceCharges().NetChargeAmount)`
  - Total repair amount = `@(Pega-RULES:ExpressionEvaluators).sum(.RepairCharges().NetRepairCharge)`
  - Consolidated invoice amount = `.TotalServiceAmount + .TotalRepairAmount`

  Pega resolved the dependencies on save: for example, Total service amount changes when `.ServiceCharges().NetChargeAmount` changes. All seven run in forward-chaining mode (calculate whenever inputs change).

## Rules changed
| Rule | Type | Branch key | Change |
|---|---|---|---|
| AxLu-SCOrch-Data-ServiceCharge .ServiceChargeAmount | Declare Expression | `#20261214T135528.418 GMT` | 0 → TaskQuantity × UnitCharge |
| AxLu-SCOrch-Data-ServiceCharge .NetChargeAmount | Declare Expression | `#20261214T135756.638 GMT` | 0 → amount − discount + tax |
| AxLu-SCOrch-Data-RepairCharge .RepairChargeAmount | Declare Expression | `#20261214T135836.661 GMT` | 0 → parts + labour |
| AxLu-SCOrch-Data-RepairCharge .NetRepairCharge | Declare Expression | `#20261214T135916.449 GMT` | 0 → amount − discount + tax |
| AxLu-SCOrch-Work-CarService .TotalServiceAmount | Declare Expression | `#20261214T135956.480 GMT` | 0 → sum of net service charges |
| AxLu-SCOrch-Work-CarService .TotalRepairAmount | Declare Expression | `#20261214T140042.544 GMT` | 0 → sum of net repair charges |
| AxLu-SCOrch-Work-CarService .ConsolidatedInvoiceAmount | Declare Expression | `#20261214T140133.214 GMT` | 0 → total service + total repair |

All seven were verified with `list-rules` (branch-only) and `get-rule`. Two were read in full; their `pyExpression` matches the table.

## Playwright steps
| Step | Reason |
|---|---|
| For each declare expression: open it from Dev Studio search, choose Check out to branch → Sprint0-All, enter the expression, Save, then Check in with a "US-6: …" comment | The MCP can't update `Rule-Declare-Expressions` (unsupported rule type) |

## Decisions
- Kept the declare expressions in Pega rather than computing the totals in a data transform. That is the pattern the Blueprint generated, and they recalculate whenever a charge changes.
- "Every resolved repair charge" is read as every row in `RepairCharges`. No field marks a repair charge as resolved, so all rows count.

## Open items
- **Tax:** `TaxAmount` isn't calculated anywhere, so it stays 0 until the Japanese consumption-tax rules are defined (the BRD has no rate or rounding rule).
- **Repair charge "resolved" status:** if only resolved repairs should be billed, add a status to Repair Charge and filter the sum.
- Each expression has the platform's informational "Pega Unit Warning" (no test case). No test cases were created; test design is the team's.

## PegaUnit tests
None exist (`run-pegaunits` for Sprint0-All: 0 passed, 0 failed).

## Testing
Manual test cases are not run by this skill. Run the US-6 test cases in [TestCases.md](../TestCases.md) after the branch is merged.
