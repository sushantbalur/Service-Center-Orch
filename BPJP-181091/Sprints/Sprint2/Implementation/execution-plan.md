# Sprint2 execution plan (BPJP-181091)

**Date:** 2026-12-16
**Application:** SCOrch:01.01.01 on omnicom.pegademo.com
**Scope:** The whole sprint (`/pega-implement-userStory Sprint2 --bp BPJP-181091 --app SCOrch`, no story number). Sprint2 holds one story: US-1, Revamp the Car Service Create screen to the Sprint2 UI frame.
**Pega branch:** `Sprint2-All`. For a whole-sprint run the branching rules look for `Sprint2-All` and create it if it is missing. No branch was on the application (Sprint0 and Sprint1 are merged) and there was no branch preference. The user approved creating it, and it was created with `D_pxCreateBranchAndAddToTopApplication`. The branch stays unmerged for team review.
**DX component work:** The story needs a custom Constellation component. By the project rules, the main session doesn't edit the DX component repo, so the component was handed to the `dx-component-dev` agent. It has its own branch and PR in that repo, and it publishes into ruleset SushCustComp.

## Dependencies
| Story | Needs | Kind | Reason |
|---|---|---|---|
| – | – | – | Only one story. It builds on Sprint1 US-1 (required Vehicle and Customer) and US-7 (optional Contact, `D_CustomerContactList`, `DefaultContactFromCustomer`), which are both Implemented and merged into SCOrch 01-01-02. |

## Order
| Wave | Stories |
|---|---|
| 1 | US-1 |

**Final order:** US-1.

## Feasibility analysis (before any change in Pega)
First run (2026-12-16):
| Story | Verdict | Blocking criteria | Blocker | What would unblock it |
|---|---|---|---|---|
| US-1 | Partially implementable | AC1–AC7 (all rendered by the custom component) | The DX library `Areteans_SushLib` publishes to ruleset SushCustComp 01-01-01, which was not in the SCOrch stack, so SCOrch views couldn't use a new template. | Add `SushCustComp:01-01` to the SCOrch application. |
| US-1 | Environment | all | Publishing the component needs the user's OAuth sign-in (`npm run authenticate`) and their go-ahead. | The user approves and signs in during the run. |
| US-1 | Risk | AC6 | The assignment's own action buttons may render beside the frame's footer under a custom form template. | Handled in the component contract (an approval relayed to the user). |
| US-1 | Note | AC4 | Each customer has at most one contact today (Sprint1 US-7 open item: Related Contacts are not stored). | A later story. AC4 asks for "the Sprint1 US-7 list", so it passes as written. |

User choice: **Stop and resolve first.** Answers given for the rerun: keep the publish target SushCustComp and add it to SCOrch; create branch `Sprint2-All`.

Rerun (2026-12-16): the `Areteans_SushLib` components now resolve in a SCOrch-scoped search, so the ruleset is in the stack. **US-1 is fully implementable, with no blockers.** The run went ahead without another question.

## Run log
- Branch `Sprint2-All` created. Branch context plan recorded.
- Component delegated to `dx-component-dev`. Then the Pega view `Create` is switched to the new template in `Sprint2-All`. Result: see [US-1](US-1.md).

## Additional run: Sprint2 US-2 (2026-12-22)

**Scope:** US-2 only, with no unimplemented Sprint2 prerequisites. US-1 is independent: it changes the Car Service Create view and custom component; US-2 changes the ServiceTask data type and the Capture Customer Complaints service-task source.

**Pega branch:** `Sprint2-All`, already on SCOrch. The user approved using it for US-2.

### Dependencies
| Story | Needs | Kind | Reason |
|---|---|---|---|
| US-2 | – | – | No other Sprint2 story creates or changes the ServiceTask record, TaskType property, or list source required by US-2. |

### Order
| Wave | Stories |
|---|---|
| 1 | US-2 |

**Final order:** US-2.

### Feasibility analysis
| Story | Verdict | Blocking criteria | Blocker | What would unblock it |
|---|---|---|---|---|
| US-2 | Fully implementable | – | The local Service Task data object already has the required fields and list page; service charge and estimated duration can use the story's zero defaults. | – |

The first `TaskType` update attempt was denied by the Pega authoring permission gate because no interactive user approval response was available. In the interactive retry, the `TaskType` prompt list was updated on `Sprint2-All` and read back with six values, including `Denting and Painting`. In App Studio, the local `AxLu-SCOrch-Data-ServiceTask` record was added with description `Repair dents and repaint damaged body panels`, TaskType `Denting and Painting`, TaskStatus `Requested`, ServiceCharge `0`, and EstimatedDuration `0`. `D_ServiceTaskList` readback returned six records, including the new record (pyGUID `9a7ea654-48df-4097-a4db-e951dfa2c8ba`).

Deployment packaging was verified from the existing `SCOrch 01.01.01` Product rule: `pyIncludeDataTableInstances=true` for the included application, so local data table instances are included without a Product rule change. AC1, AC2 and AC4 were verified from data-page and rule readbacks. For AC3, a focused Work Portal smoke test created case `C-194074`, selected Denting and Painting in Capture Customer Complaints, submitted, and verified the task on the case's Service tasks tab; the case advanced to Record Inspection Findings. The documented US-2 test cases remain for the team's test cycle after merge. See [US-2](US-2.md).

## Additional run: Sprint2 US-3 with prerequisite (2026-12-22)

**Scope:** US-3 plus its unimplemented prerequisite US-1. US-3 explicitly depends on the Sprint2 Create screen from US-1; US-2 is independent and already Implemented, so it is out of scope.
**Pega branch:** `Sprint2-All`, already attached to SCOrch. The user approved using this branch for US-1 and US-3; it remains unmerged.
**Implementation Git branch:** `implement/BPJP-181091-Sprint2-US-3-with-prereqs`, created from `main` for the prerequisite run.

### Dependencies
| Story | Needs | Kind | Reason |
|---|---|---|---|
| US-1 | – | – | Foundation Create view and custom component; no unimplemented Sprint2 prerequisites. |
| US-3 | US-1 | Explicit | US-3 changes the left-panel title of the Create screen built by US-1. |

### Order
| Wave | Stories |
|---|---|
| 1 | US-1 |
| 2 | US-3 |

**Final order:** US-1, US-3.

### Feasibility analysis
| Story | Verdict | Blocking criteria | Blocker | What would unblock it |
|---|---|---|---|---|
| US-1 | Fully implementable | – | The Create view and custom component exist in `Sprint2-All`; the remaining AC6/AC7 checks can be completed in this instance. | – |
| US-3 | Fully implementable | – | The source frame exists, and the existing custom component can be updated to use a localizable title value. | – |

No blockers found. US-1 is included because its implementation log is still Partially implemented; its outstanding Create-screen checks will be completed before the dependent US-3 title change.

### Completion update (2026-12-22)

US-1 prerequisite work is recorded as Partially implemented: AC1–AC5 are done; AC6's close-control path remains unchecked; full AC7 keyboard-only, screen-reader and contrast verification remains open. Empty click and Ctrl+Enter now show the existing validation messages without creating a case. The user reauthenticated, ran a Car Service case, and confirmed the updated title is reflected.

US-3 is implemented on `Sprint2-All`. The `Create` view's `pyDefaultHeading` and root label use `@L Spa your car`, backed by the `pyCaption Spa your car` Field Value. Full rule readback and the accessible snapshot confirmed the exact title and heading; the rest of the left-panel content remained present. The screen-reader speech itself was not separately exercised.

During a later keyboard traversal the portal displayed a Status Page; reloading redirected to Login Page. The Pega log fetch returned no PegaRULES data, so no server-side cause is confirmed. The DX component PR `sushantbalur/pegacustcomps#16` remains open for team review. `Sprint2-All` stays unmerged. No Sprint2 `TestCases.md` is present in the repo.
