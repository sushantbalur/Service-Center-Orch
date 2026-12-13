# Pre-Sprint test cases: BPJP-181091 Car Service Center Management

- Stories: [User Stories.md](User%20Stories.md)
- Test case IDs: `TC-<story number>-<nn>`, for example TC-1-01 for the first test case of US-1.
- Results: record each run in the story's run log. Pass, Fail or Blocked, with the case ID and a note for any failure.

## Summary
| Story | Title | Test cases | Acceptance criteria covered |
|---|---|---|---|
| [US-1](#us-1-require-vehicle-and-customer-when-a-car-service-case-is-created) | Require Vehicle and Customer when a Car Service case is created | 5 | AC1, AC2, AC3 |
| US-2 to US-8 | Not written yet | – | – |

## Common preconditions
- The Car Service Center Management application is imported, and the story under test is built in App Studio.
- The tester is signed in with an operator that has the persona named in the test case.
- Test data values are recorded in each run, never real customer data.

---

## US-1: Require Vehicle and Customer when a Car Service case is created
**Persona:** Service Representative. **Where:** Car Service › Create stage › Create view (`Vehicle`, `Customer`).
**Test data:** `<TEST-VIN>`, a VIN the manufacturer system knows; `<TEST-CUSTOMER>`, an existing Customer.

| ID | Title | Type | Priority | Covers |
|---|---|---|---|---|
| TC-1-01 | Submit without a Vehicle | Negative | High | AC1 |
| TC-1-02 | Submit without a Customer | Negative | High | AC2 |
| TC-1-03 | Submit with neither Vehicle nor Customer | Negative | Medium | AC1, AC2 |
| TC-1-04 | Create the case with a VIN and a Customer | Positive | High | AC3 |
| TC-1-05 | Required-field error clears once the field is filled | Positive | Medium | AC1, AC2 |

### TC-1-01: Submit without a Vehicle
**Covers:** AC1. **Data:** Customer = `<TEST-CUSTOMER>`, Vehicle empty.

| # | Step | Expected result |
|---|---|---|
| 1 | Create a new Car Service case. | The Create view opens; Vehicle and Customer are marked required. |
| 2 | Select the Customer; leave Vehicle empty. | Customer shows the selected value. |
| 3 | Submit. | The form stays open with a required-field error on Vehicle only. |
| 4 | Search for Car Service cases created in the last few minutes. | No case was created. |

### TC-1-02: Submit without a Customer
**Covers:** AC2. **Data:** Vehicle VIN = `<TEST-VIN>`, Customer empty.

| # | Step | Expected result |
|---|---|---|
| 1 | Create a new Car Service case. | The Create view opens; Vehicle and Customer are marked required. |
| 2 | Enter the Vehicle VIN; leave Customer empty. | Vehicle shows the VIN. |
| 3 | Submit. | The form stays open with a required-field error on Customer only. |
| 4 | Search for Car Service cases created in the last few minutes. | No case was created. |
| 5 | Check the integration log for Fetch Manufacturer Data. | It did not run for `<TEST-VIN>`. |

### TC-1-03: Submit with neither Vehicle nor Customer
**Covers:** AC1, AC2. **Data:** both empty.

| # | Step | Expected result |
|---|---|---|
| 1 | Create a new Car Service case, leave both fields empty and submit. | Required-field errors on Vehicle and Customer, shown together. |
| 2 | Search for Car Service cases created in the last few minutes. | No case was created. |

### TC-1-04: Create the case with a VIN and a Customer
**Covers:** AC3. **Data:** Vehicle VIN = `<TEST-VIN>`, Customer = `<TEST-CUSTOMER>`. **Also needs:** the manufacturer REST service, or its test stub, is reachable.

| # | Step | Expected result |
|---|---|---|
| 1 | Create a new Car Service case; enter the VIN and select the Customer. | No required-field errors. |
| 2 | Submit. | The case is created; record its ID. |
| 3 | Open the case. | Vehicle shows `<TEST-VIN>` and Customer shows `<TEST-CUSTOMER>`. |
| 4 | Check the case history or integration log. | Fetch Manufacturer Data ran once, with `<TEST-VIN>` in the request. |

Whether the fetched data fills the case correctly is tested under US-3.

### TC-1-05: Required-field error clears once the field is filled
**Covers:** AC1, AC2. **Data:** Vehicle VIN = `<TEST-VIN>`, Customer = `<TEST-CUSTOMER>`.

| # | Step | Expected result |
|---|---|---|
| 1 | Create a new Car Service case, leave both fields empty and submit. | Errors on Vehicle and Customer. |
| 2 | Enter the VIN only and submit. | The Vehicle error clears; the Customer error stays; no case is created. |
| 3 | Select the Customer and submit. | No errors; the case is created. Record its ID. |
| 4 | Search for cases created in this test. | Exactly one case exists, the one from step 3. |

### US-1 run log
| Date | Build | Tester | TC-1-01 | TC-1-02 | TC-1-03 | TC-1-04 | TC-1-05 | Case IDs / notes |
|---|---|---|---|---|---|---|---|---|
| | | | | | | | | |
