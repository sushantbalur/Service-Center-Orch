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

The branch update to `TaskType` was then denied by the Pega authoring permission gate because this run had no interactive user approval response. No application rule or record was changed. The implementation is recorded as Blocked until the update can be approved in an interactive session. User choice: use `Sprint2-All`.
