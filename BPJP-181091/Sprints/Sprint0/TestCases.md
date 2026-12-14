# Sprint0 test cases: BPJP-181091 Car Service Center Management

- Stories: [User Stories.md](User%20Stories.md)
- Test case IDs: `TC-<story number>-<nn>`, for example TC-1-01 for the first test case of US-1.
- Results: record each run in the story's run log. Pass, Fail or Blocked, with the case ID and a note for any failure.

## Summary
| Story | Title | Test cases | Acceptance criteria covered |
|---|---|---|---|
| [US-1](#us-1-require-vehicle-and-customer-when-a-car-service-case-is-created) | Require Vehicle and Customer when a Car Service case is created | 5 | AC1, AC2, AC3 |
| [US-2](#us-2-case-level-slas-reminders-and-supervisor-escalation) | Case-level SLAs, reminders and Supervisor escalation | 6 | AC1, AC2, AC3 |
| [US-3](#us-3-connect-the-manufacturer-rest-resources-to-the-integration-steps) | Connect the manufacturer REST resources to the integration steps | 5 | AC1, AC2, AC3 |
| [US-4](#us-4-retry-a-failed-manufacturer-sync-and-send-the-case-to-service-exceptions) | Retry a failed manufacturer sync and send the case to Service Exceptions | 5 | AC1, AC2, AC3 |
| [US-5](#us-5-confirm-the-application-control-agent-persona-and-the-summarize-findings-ai-step) | Confirm the Application Control Agent persona and the Summarize Findings AI step | 3 | AC1, AC2 |
| [US-6](#us-6-check-the-car-service-charge-and-invoice-views-after-the-type-change) | Check the Car Service charge and invoice views after the type change | 4 | AC1, AC2 |
| [US-7](#us-7-re-parent-customer-to-data-party-person-through-a-shared-person-class-and-add-the-extra-fields) | Re-parent Customer to Data-Party-Person through a shared person class | 6 | AC1–AC5 |
| [US-8](#us-8-re-parent-contact-to-the-shared-person-class-and-add-the-extra-fields) | Re-parent Contact to the shared person class | 5 | AC1–AC4 |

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
| 2026-12-13 | SCOrch 01.01.01, branch BP-51 | Claude Code (DX API, operator Sushant) | Fail | Fail | Fail | Blocked | Blocked | Case C-191021. **TC-1-01/02:** selecting a Customer or Vehicle is rejected ("No records were found for the lookup with keys: CustomerID=null" / "VehicleIdentificationNumber=null"): the new references pass `pyGUID`, but the data pages look records up by `CustomerID` / `VehicleIdentificationNumber`. **TC-1-03:** both errors shown together (Pass), but the case already exists: the app has no Create view and the case is created before the first screen, so "no case created" can't hold. **TC-1-04:** blocked by the lookup defect; Fetch Manufacturer Data is still a stub (US-3). **TC-1-05:** step 1 Pass; step 2 blocked by the lookup defect. |

---

## US-2: Case-level SLAs, reminders and Supervisor escalation
**Persona:** Service Representative (assignee) and Service Center Supervisor. **Where:** case-level service levels on Car Service (goal 2 days, deadline 3 days) and Repair Order (goal 1 day, deadline 2 days); the "Overdue Vehicles by SLA Status" report.
**Test data:** a test Car Service case and a Repair Order under it. **Time:** goals and deadlines take days; run on a test environment where the SLA times can be shortened or the case dates moved (for example through the SLA rule settings or a test job), and record how time was simulated.

| ID | Title | Type | Priority | Covers |
|---|---|---|---|---|
| TC-2-01 | Car Service goal passes: urgency rises and assignee is reminded | Positive | High | AC1 |
| TC-2-02 | Reminders repeat every 4 hours and stop at resolution | Positive | High | AC1 |
| TC-2-03 | Car Service deadline passes: Supervisor notified and case in overdue report | Positive | High | AC2 |
| TC-2-04 | Repair Order deadline passes: Supervisor notified | Positive | High | AC2 |
| TC-2-05 | Repair Order deadline ends at least 1 day before the parent deadline | Positive | Medium | AC3 |
| TC-2-06 | No reminder or escalation for a case resolved before its goal | Negative | Medium | AC1, AC2 |

### TC-2-01: Car Service goal passes: urgency rises and assignee is reminded
**Covers:** AC1.

| # | Step | Expected result |
|---|---|---|
| 1 | Create a Car Service case and note its urgency and goal time. | Goal is 2 days after creation. |
| 2 | Let the goal pass with the case still open. | Case urgency is higher than in step 1. |
| 3 | Check the assignee's notifications (and e-mail, if configured). | The assignee has a reminder for this case. |

### TC-2-02: Reminders repeat every 4 hours and stop at resolution
**Covers:** AC1.

| # | Step | Expected result |
|---|---|---|
| 1 | Continue from TC-2-01; let 8 more hours pass. | Two further reminders, about 4 hours apart. |
| 2 | Resolve the case, then let 4 more hours pass. | No reminder after resolution. |

### TC-2-03: Car Service deadline passes: Supervisor notified and case in overdue report
**Covers:** AC2.

| # | Step | Expected result |
|---|---|---|
| 1 | Create a Car Service case and let its 3-day deadline pass with the case open. | – |
| 2 | Sign in as the Service Center Supervisor and check notifications. | A notification for this case, sent to the Supervisor persona (not only the operator's "Manager"). |
| 3 | Open "Overdue Vehicles by SLA Status". | The case is listed as past deadline. |

### TC-2-04: Repair Order deadline passes: Supervisor notified
**Covers:** AC2.

| # | Step | Expected result |
|---|---|---|
| 1 | Create a Repair Order under a Car Service and let its 2-day deadline pass. | – |
| 2 | As the Supervisor, check notifications and the overdue report. | Notification for the Repair Order; it shows as past deadline. |

### TC-2-05: Repair Order deadline ends at least 1 day before the parent deadline
**Covers:** AC3.

| # | Step | Expected result |
|---|---|---|
| 1 | Create a Car Service, and a Repair Order under it late enough that its normal 2-day deadline would fall within 1 day of the parent's deadline. | – |
| 2 | Compare the two deadline times. | The Repair Order deadline is at least 1 day before the parent's, or the parent deadline was adjusted as the documented rule says. |

### TC-2-06: No reminder or escalation for a case resolved before its goal
**Covers:** AC1, AC2.

| # | Step | Expected result |
|---|---|---|
| 1 | Create a Car Service case and resolve it within 2 days. | – |
| 2 | Let the original goal and deadline times pass. | No reminder, no Supervisor notification, and the case is not in the overdue report. |

### US-2 run log
| Date | Build | Tester | TC-2-01 | TC-2-02 | TC-2-03 | TC-2-04 | TC-2-05 | TC-2-06 | Case IDs / notes |
|---|---|---|---|---|---|---|---|---|---|
| | | | | | | | | | |

---

## US-3: Connect the manufacturer REST resources to the integration steps
**Persona:** Service Representative. **Where:** Car Service steps "Fetch Manufacturer Data" (GET Vehicle, Customer, Service History) and "Post Service Record to Manufacturer" (POST Service Record).
**Test data:** `<TEST-VIN>` known to the manufacturer system (or its test stub) with owner and service history; `<UNKNOWN-VIN>` the system does not know. **Also needs:** the manufacturer service or stub, with a way to make it return an error.

| ID | Title | Type | Priority | Covers |
|---|---|---|---|---|
| TC-3-01 | Fetch fills Vehicle, Customer and service history from the VIN | Positive | High | AC1 |
| TC-3-02 | Fetched data is not re-keyed | Positive | Medium | AC1 |
| TC-3-03 | Post sends the service record and shows the sync status | Positive | High | AC2 |
| TC-3-04 | Manufacturer returns an error on fetch | Negative | High | AC3 |
| TC-3-05 | Manufacturer returns an error on post | Negative | High | AC3 |

### TC-3-01: Fetch fills Vehicle, Customer and service history from the VIN
**Covers:** AC1.

| # | Step | Expected result |
|---|---|---|
| 1 | Create a Car Service case with `<TEST-VIN>` and continue past the intake step. | Fetch Manufacturer Data runs. |
| 2 | Open the case. | Vehicle details, Customer (owner) details and Previous service history match what the manufacturer returns for `<TEST-VIN>`. |

### TC-3-02: Fetched data is not re-keyed
**Covers:** AC1.

| # | Step | Expected result |
|---|---|---|
| 1 | Continue from TC-3-01 to the next screen that shows vehicle or owner data. | The fetched values are shown filled in; the representative is not asked to type them again. |

### TC-3-03: Post sends the service record and shows the sync status
**Covers:** AC2.

| # | Step | Expected result |
|---|---|---|
| 1 | Take a Car Service case through to completed service, up to "Post Service Record to Manufacturer". | The step runs. |
| 2 | Check the manufacturer service or stub. | It received one service record for this VIN with the completed service details. |
| 3 | Open the case. | Manufacturer synchronization status shows the response (for example Success). |

### TC-3-04: Manufacturer returns an error on fetch
**Covers:** AC3. **Data:** `<UNKNOWN-VIN>`, or the stub set to return an error.

| # | Step | Expected result |
|---|---|---|
| 1 | Create a Car Service case so that Fetch Manufacturer Data gets an error. | – |
| 2 | Check the logs (pega-get-logs or the Log Viewer). | The error is logged with the connector name. |
| 3 | Open the case. | The case follows the failure path defined in US-4; it is not left stuck without an assignment. |

### TC-3-05: Manufacturer returns an error on post
**Covers:** AC3.

| # | Step | Expected result |
|---|---|---|
| 1 | Set the stub to return an error on POST; run "Post Service Record to Manufacturer". | The error is logged and Manufacturer synchronization status is not "Success". |
| 2 | Open the case. | The case moves into the US-4 retry path. |

### US-3 run log
| Date | Build | Tester | TC-3-01 | TC-3-02 | TC-3-03 | TC-3-04 | TC-3-05 | Case IDs / notes |
|---|---|---|---|---|---|---|---|---|
| | | | | | | | | |

---

## US-4: Retry a failed manufacturer sync and send the case to Service Exceptions
**Persona:** Service Representative; Service Center Supervisor for the exception. **Where:** Car Service "Confirm Manufacturer Sync" decision step after "Post Service Record to Manufacturer"; Service Exceptions stage.
**Test data:** the manufacturer stub, able to fail a set number of times then succeed. Note the configured retry count (`<RETRIES>`). **Depends on:** US-3.

| ID | Title | Type | Priority | Covers |
|---|---|---|---|---|
| TC-4-01 | Sync not "Success" triggers a retry | Positive | High | AC1 |
| TC-4-02 | Retry count comes from configuration | Positive | Medium | AC1 |
| TC-4-03 | Retries used up: case goes to Service Exceptions, assigned to Supervisor | Negative | High | AC2 |
| TC-4-04 | Successful sync continues to resolution | Positive | High | AC3 |
| TC-4-05 | Sync succeeds on a retry: case continues, no exception | Positive | Medium | AC1, AC3 |

### TC-4-01: Sync not "Success" triggers a retry
**Covers:** AC1.

| # | Step | Expected result |
|---|---|---|
| 1 | Set the stub to fail the POST. Take a case to Confirm Manufacturer Sync. | Status is not "Success". |
| 2 | Check the case history or the stub's request log. | The post is sent again. |

### TC-4-02: Retry count comes from configuration
**Covers:** AC1.

| # | Step | Expected result |
|---|---|---|
| 1 | Note `<RETRIES>` in configuration; keep the stub failing. Run a case through the sync. | The post is retried exactly `<RETRIES>` times. |
| 2 | Change the configured count (test environment), repeat with a new case. | The new count is used without a rule change. |

### TC-4-03: Retries used up: case goes to Service Exceptions, assigned to Supervisor
**Covers:** AC2.

| # | Step | Expected result |
|---|---|---|
| 1 | Keep the stub failing until all retries are used. | – |
| 2 | Open the case. | The case is in the Service Exceptions stage. |
| 3 | Sign in as the Service Center Supervisor. | The exception assignment is in the Supervisor's worklist or work queue. |
| 4 | Check the case status. | The case is not resolved. |

### TC-4-04: Successful sync continues to resolution
**Covers:** AC3.

| # | Step | Expected result |
|---|---|---|
| 1 | Stub returns success. Take a case through Post Service Record and Confirm Manufacturer Sync. | No retry. |
| 2 | Open the case. | It continues to the next step and can be resolved; it is not in Service Exceptions. |

### TC-4-05: Sync succeeds on a retry: case continues, no exception
**Covers:** AC1, AC3.

| # | Step | Expected result |
|---|---|---|
| 1 | Set the stub to fail once, then succeed. Run a case through the sync. | One retry, then status "Success". |
| 2 | Open the case. | It continues to resolution; no Service Exceptions stage. |

### US-4 run log
| Date | Build | Tester | TC-4-01 | TC-4-02 | TC-4-03 | TC-4-04 | TC-4-05 | Case IDs / notes |
|---|---|---|---|---|---|---|---|---|
| | | | | | | | | |

---

## US-5: Confirm the Application Control Agent persona and the Summarize Findings AI step
**Persona:** product owner (AC1); tester checking the built application (AC2). **Where:** the requirements repo; the Application Control Agent persona; the Summarize Findings AI step in Repair Order.
**Note:** priority is Won't (this release) unless the business confirms. Run these only once a decision is made.

| ID | Title | Type | Priority | Covers |
|---|---|---|---|---|
| TC-5-01 | The keep-or-remove decision is recorded in the repo | Positive | Medium | AC1 |
| TC-5-02 | A removed persona is not in the application | Positive | Medium | AC2 |
| TC-5-03 | A removed AI step is not in Repair Order | Positive | Medium | AC2 |

### TC-5-01: The keep-or-remove decision is recorded in the repo
**Covers:** AC1.

| # | Step | Expected result |
|---|---|---|
| 1 | Look in the requirements repo (Req-Docs or the sprint folder) for the decision. | A dated decision exists for each item: Application Control Agent persona, and Summarize Findings step, each marked keep or remove. |

### TC-5-02: A removed persona is not in the application
**Covers:** AC2. **Run only if** the persona was removed.

| # | Step | Expected result |
|---|---|---|
| 1 | Open Personas in App Studio (or the application's access groups). | Application Control Agent is not listed and has no access group in use. |

### TC-5-03: A removed AI step is not in Repair Order
**Covers:** AC2. **Run only if** the step was removed.

| # | Step | Expected result |
|---|---|---|
| 1 | Open the Repair Order case type lifecycle. | No Summarize Findings step. |
| 2 | Take a Repair Order case through its stages. | No AI summary step runs. |

### US-5 run log
| Date | Build | Tester | TC-5-01 | TC-5-02 | TC-5-03 | Notes |
|---|---|---|---|---|---|---|
| | | | | | | |

---

## US-6: Check the Car Service charge and invoice views after the type change
**Persona:** Service Representative. **Where:** Car Service `Service charges` (Service Charge, embedded, multiple); the charge and consolidated invoice views.
**Test data:** a Car Service case with at least two service charges and at least two Repair Orders, one resolved with a repair charge and one still open (for the invoice check, all must end resolved).

| ID | Title | Type | Priority | Covers |
|---|---|---|---|---|
| TC-6-01 | Service charges shows as a list of Service Charge rows | Positive | High | AC1 |
| TC-6-02 | Service task in a charge row is a Service Task reference | Positive | Medium | AC1 |
| TC-6-03 | Invoice includes every service charge and every resolved repair charge | Positive | High | AC2 |
| TC-6-04 | Invoice is not raised while a repair is open | Negative | High | AC2 |

### TC-6-01: Service charges shows as a list of Service Charge rows
**Covers:** AC1.

| # | Step | Expected result |
|---|---|---|
| 1 | Open the Car Service charge view on a case. | Service charges is a table (list), not a single field. |
| 2 | Add two rows. | Each row shows the Service Charge subfields; both rows save and show again on reopen. |

### TC-6-02: Service task in a charge row is a Service Task reference
**Covers:** AC1.

| # | Step | Expected result |
|---|---|---|
| 1 | In a Service charges row, open the Service task field. | It is a lookup of existing Service Task records, not free text. |

### TC-6-03: Invoice includes every service charge and every resolved repair charge
**Covers:** AC2.

| # | Step | Expected result |
|---|---|---|
| 1 | Note each service charge amount and each Repair Order's repair charge; resolve all Repair Orders. | – |
| 2 | Let the case reach invoicing and open the invoice view. | Consolidated invoice amount = sum of all service charges + sum of all resolved repair charges. |

### TC-6-04: Invoice is not raised while a repair is open
**Covers:** AC2.

| # | Step | Expected result |
|---|---|---|
| 1 | Leave one Repair Order open and try to move the Car Service case to invoicing. | The case waits; no invoice is raised. |

### US-6 run log
| Date | Build | Tester | TC-6-01 | TC-6-02 | TC-6-03 | TC-6-04 | Case IDs / notes |
|---|---|---|---|---|---|---|---|
| | | | | | | | |

---

## US-7: Re-parent Customer to Data-Party-Person through a shared person class, and add the extra fields
**Persona:** application architect (AC1, AC2, AC4, AC5); Service Representative (AC3). **Where:** `AxLu-SCOrch-Data-Customer`, new `AxLu-SCOrch-Data-Person`, `Data-Party-Person`; Dev Studio class hierarchy, Guardrails and Find References.
**Test data:** `<TEST-VIN>` whose owner has name, e-mail, phone, address and tax ID in the manufacturer system. **Depends on:** US-3 for AC3.

| ID | Title | Type | Priority | Covers |
|---|---|---|---|---|
| TC-7-01 | Class hierarchy: Customer → Person → Data-Party-Person | Positive | High | AC1 |
| TC-7-02 | Mapped fields use the inherited py* properties, with no duplicates | Positive | High | AC2 |
| TC-7-03 | Shared fields exist once, on the Person class | Positive | Medium | AC2 |
| TC-7-04 | Fetch puts owner data into the inherited py* fields | Positive | High | AC3 |
| TC-7-05 | No reference to a deleted property; views still show the customer | Positive | High | AC4 |
| TC-7-06 | All eight Customer references still resolve | Positive | High | AC5 |

### TC-7-01: Class hierarchy: Customer → Person → Data-Party-Person
**Covers:** AC1.

| # | Step | Expected result |
|---|---|---|
| 1 | Open the class `AxLu-SCOrch-Data-Customer`. | Directed parent is `AxLu-SCOrch-Data-Person`. |
| 2 | Open `AxLu-SCOrch-Data-Person`. | Directed parent is `Data-Party-Person`; the class is abstract. |

### TC-7-02: Mapped fields use the inherited py* properties, with no duplicates
**Covers:** AC2.

| # | Step | Expected result |
|---|---|---|
| 1 | Open the Customer data model. | Customer name, e-mail, phone, address, communication preferences and tax ID are the inherited `pyFullName`/`pyFirstName`/`pyLastName`, `pyEmail1`, `pyPhoneNumber`, `pyHome*`, `pyCorrPreferences`, `pyTIN`. |
| 2 | Search Customer for the old generated properties (for example `Customername`, `EmailAddress`). | None exist. |

### TC-7-03: Shared fields exist once, on the Person class
**Covers:** AC2.

| # | Step | Expected result |
|---|---|---|
| 1 | List properties on `AxLu-SCOrch-Data-Person`. | Nationality, PrimaryLanguage, GeographicRegion, LastInteractionDate, RelatedAgreements are there. |
| 2 | List properties on Customer. | None of those five is defined on Customer; Customer keeps CustomerID (key) and its own fields from the mapping table. |

### TC-7-04: Fetch puts owner data into the inherited py* fields
**Covers:** AC3.

| # | Step | Expected result |
|---|---|---|
| 1 | Create a Car Service case with `<TEST-VIN>` so Fetch Manufacturer Data runs. | – |
| 2 | Inspect the case's Customer (Clipboard or case data). | Name, e-mail, phone, address and tax ID are in the `py*` properties; every other returned field is in its new property. |

### TC-7-05: No reference to a deleted property; views still show the customer
**Covers:** AC4.

| # | Step | Expected result |
|---|---|---|
| 1 | Run the Guardrails report for the application. | No warning about a missing or deleted Customer property. |
| 2 | Run Find References on each replaced property. | No views, data pages or reports refer to it. |
| 3 | Open a Car Service case and a Repair Order. | Both show the customer's details. |

### TC-7-06: All eight Customer references still resolve
**Covers:** AC5.

| # | Step | Expected result |
|---|---|---|
| 1 | Open each reference: Car Service.Customer, Repair Order.Customer, Vehicle.Owner, Invoice.Customer, Payment.Customer, Repair Part.Customer, Manufacturer.Customer, Contact.Related Customer Accounts. | Each still points to Customer, with no type change. |

### US-7 run log
| Date | Build | Tester | TC-7-01 | TC-7-02 | TC-7-03 | TC-7-04 | TC-7-05 | TC-7-06 | Notes |
|---|---|---|---|---|---|---|---|---|---|
| | | | | | | | | | |

---

## US-8: Re-parent Contact to the shared person class, and add the extra fields
**Persona:** application architect (AC1, AC2, AC4); Service Representative (AC3). **Where:** `AxLu-SCOrch-Data-Contact`, `AxLu-SCOrch-Data-Person`; Car Service Create view (Contact). **Depends on:** US-7.

| ID | Title | Type | Priority | Covers |
|---|---|---|---|---|
| TC-8-01 | Contact's directed parent is the Person class | Positive | High | AC1 |
| TC-8-02 | Contact defines only its three own fields | Positive | High | AC2 |
| TC-8-03 | A contact added on a case saves to the inherited fields and shows again | Positive | High | AC3 |
| TC-8-04 | No reference to a deleted Contact property | Positive | High | AC4 |
| TC-8-05 | Contact references still resolve | Positive | Medium | AC4 |

### TC-8-01: Contact's directed parent is the Person class
**Covers:** AC1.

| # | Step | Expected result |
|---|---|---|
| 1 | Open the class `AxLu-SCOrch-Data-Contact`. | Directed parent is `AxLu-SCOrch-Data-Person`. |

### TC-8-02: Contact defines only its three own fields
**Covers:** AC2.

| # | Step | Expected result |
|---|---|---|
| 1 | List properties defined on Contact itself. | Only ContactID (key), FavorabilityRating and RelatedCustomerAccounts. |
| 2 | Check name, e-mail, phone, communication preferences and the five shared fields. | All are inherited (`py*` or from the Person class). |

### TC-8-03: A contact added on a case saves to the inherited fields and shows again
**Covers:** AC3. **Data:** a test contact name, e-mail and phone.

| # | Step | Expected result |
|---|---|---|
| 1 | As a Service Representative, add a contact on a Car Service case. | – |
| 2 | Submit and reopen the case. | The contact's name, e-mail and phone show again. |
| 3 | Inspect the contact data. | Values are in `pyFullName`, `pyEmail1`, `pyPhoneNumber`. |

### TC-8-04: No reference to a deleted Contact property
**Covers:** AC4.

| # | Step | Expected result |
|---|---|---|
| 1 | Run Guardrails and Find References for each replaced Contact property. | No view, data page or reference points to a deleted property. |

### TC-8-05: Contact references still resolve
**Covers:** AC4.

| # | Step | Expected result |
|---|---|---|
| 1 | Open Car Service.Contact, Customer.Primary Contact, Customer.Related Contacts and Manufacturer.Contact. | Each still points to Contact, with no type change. |

### US-8 run log
| Date | Build | Tester | TC-8-01 | TC-8-02 | TC-8-03 | TC-8-04 | TC-8-05 | Notes |
|---|---|---|---|---|---|---|---|---|
| | | | | | | | | |
