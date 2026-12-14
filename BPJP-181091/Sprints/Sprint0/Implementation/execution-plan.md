# Sprint0 execution plan (BPJP-181091)

**Date:** 2026-12-14
**Application:** SCOrch:01.01.01 on omnicom.pegademo.com
**Scope:** All 8 Sprint0 stories (no story number was given; the user chose "Implement all").
**Pega branch:** `Sprint0-All`, created with `D_pxCreateBranchAndAddToTopApplication` and added to SC Orch after the user approved it. The application had no branches and no branch preference: BP-51, where the first US-1 build was done, was merged into `SCOrch` 01-01-02 earlier on 2026-12-14. The branch stays unmerged for team review.

## Dependencies
| Story | Needs | Kind | Reason |
|---|---|---|---|
| US-4 | US-3 | Explicit | "This story depends on US-3": it retries Post Service Record, which US-3 connects. |
| US-3 | US-4 | Referenced | AC3: on an API error "the case follows the failure path in US-4". Only AC3, so this edge was dropped to break the cycle (see User choices). |
| US-1 | US-3 | Inferred | AC3 "Fetch Manufacturer Data runs with that VIN" needs the connector and data transform US-3 builds. |
| US-7 | US-3 | Referenced | AC3 is "Given the Customer REST response mapping (US-3)". |
| US-8 | US-7 | Explicit | US-7 creates the shared `AxLu-SCOrch-Data-Person` class. |
| US-8 | US-1 | Inferred | AC3 adds a contact on the Car Service Create view, which US-1 created. |

No edge for US-2, US-5 or US-6. US-2 depends on the Overdue Vehicles report, which is already in the Blueprint. US-1 and US-7 both touch Customer: US-7 must keep the Create view's Customer field working (its AC4), but it doesn't need US-1 built first.

## User choices
- **Cycle US-3 ⇄ US-4:** US-3 first. US-3's AC3 is completed when US-4 adds the failure path in the same run.
- **Scope:** implement all.
- **Branch:** create `Sprint0-All`.

## Order
| Wave | Stories |
|---|---|
| 1 | US-2, US-3, US-5, US-6 |
| 2 | US-1, US-4, US-7 |
| 3 | US-8 |

**Final order:** US-2, US-3, US-5, US-6, US-1, US-4, US-7, US-8.
