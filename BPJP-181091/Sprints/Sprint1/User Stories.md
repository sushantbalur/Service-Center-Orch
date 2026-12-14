# Sprint1 user stories: BPJP-181091 Car Service Center Management

- Source: the Sprint0 implementation logs (`../Sprint0/Implementation/US-1.md` to `US-8.md`) and their open items, PR #11
- Written: 2026-12-14
- Goal: make Sprint0 and Sprint1 testable end to end in one Pega instance, with no external manufacturer system

Sprint0 built the Car Service flow, the SLAs, the manufacturer connectors and the retry path. It can't be tested end to end, because the manufacturer endpoint doesn't exist: the connectors have no base URL and no authentication, and the data pages still run on simulated data. Sprint1 builds a stand-in manufacturer inside the same Pega instance and connects Sprint0 to it. It also closes the Sprint0 open items that block testing.

| Story ID | Title | Priority | Area | Closes (Sprint0) |
|---|---|---|---|---|
| US-1 | Manufacturer vehicle data table in the local instance | Must | Data model | US-3 endpoint gap |
| US-2 | Manufacturer Vehicle REST service (POST, VIN in, vehicle details out) | Must | Integration | US-3 endpoint gap |
| US-3 | Connect Fetch Manufacturer Data to the local manufacturer service | Must | Integration | US-1 AC3, US-3 AC1 and AC3 |
| US-4 | Manufacturer Service Record REST service, with a switch to force failures | Must | Integration | US-3 AC2, US-4 AC1 to AC3 |
| US-5 | Test operators and access groups for every persona | Must | Security | US-2 "no supervisors", US-4 AC2 |
| US-6 | Show Vehicle and Customer on the intake screens and the case summary | Should | Views | US-1 defect follow-up |
| US-7 | Add Contact to the Car Service Create view | Should | Views | US-8 AC3 |
| US-8 | Finish the Customer field clean-up after the re-parenting | Should | Data model | US-7 open items, tax ID fix |
| US-9 | Supervisor access to the Overdue Vehicles report | Should | Reporting | US-2 AC2 |
| US-10 | Settle the open flow behaviours: draft mode, retry counter and reminder interval | Should | Case type | US-2 AC1, US-4 open items |
| US-11 | End-to-end test data and a test run guide | Must | Testing | All |

**Dependencies:** US-2 needs US-1. US-3 needs US-2. US-4 needs US-3 (same service package and authentication). US-9 needs US-5. US-11 needs US-1 to US-10.

---

### US-1: Manufacturer vehicle data table in the local instance
**User story:** As a tester, I want the manufacturer's vehicle records held in a local data table in the same Pega instance, so that the manufacturer lookup can be tested without an external system.

**Priority:** Must.

**Source:** Sprint0 US-3 open item "Endpoint and authentication". User decision (2026-12-14): the manufacturer is simulated in the same instance.

**Pega context:**
- A new data type, for example `AxLu-SCOrch-Data-MfrVehicle` (name to be confirmed in the build), with its own local data table. It is the manufacturer's copy, kept separate from the application's `AxLu-SCOrch-Data-Vehicle`, so the integration can't read the application's own data by mistake.
- Key: VIN (`VehicleIdentificationNumber`, 17 characters).
- Fields: the ones `AxLu-SCOrch-Data-Vehicle` fills from the manufacturer: Model, Model year, Vehicle name, Vehicle type, Manufacture date, Engine specification, Fuel type, Transmission type, Color, Registration number, Current mileage, Mileage unit, Service frequency and unit, Warranty expiry date, Manufacturer record identifier, Vehicle active status.
- Not in the Car Service case type and not on any user portal. Testers maintain it through the data type's records view in App Studio.

**Acceptance criteria:**
1. **Given** the data type exists, **when** a tester opens its records in App Studio, **then** they can add, edit and delete vehicles, and a VIN can't be saved twice.
2. **Given** the table is seeded, **when** it is listed, **then** it holds at least the five VINs in the application's vehicle list (`LFVD4UHG682012345`, `2G1FB1E30D1234567`, `KMHEC4A46EU547892`, `JT2BF18K5M0047329`, `WBADT43452G297186`) plus one VIN that is only in the manufacturer table.
3. **Given** a VIN that isn't 17 characters, **when** a record is saved, **then** it is rejected with a validation message.

**Notes:** Customer and service history stay in the application's own data for now. Add them to the manufacturer table only if a later sprint needs the manufacturer to own them.

---

### US-2: Manufacturer Vehicle REST service (POST, VIN in, vehicle details out)
**User story:** As the Car Service application, I want a manufacturer REST endpoint that takes a VIN and returns the vehicle details, so that Fetch Manufacturer Data calls a real HTTP service.

**Priority:** Must.

**Source:** User decision (2026-12-14). This URL is the manufacturer's URL.

**Pega context:**
- A Service REST rule with its own service package (for example `ManufacturerAPI`), in its own ruleset or class so that it can be removed when a real manufacturer is connected.
- Method: POST. Request body: `{ "vin": "<17 characters>" }`. Response: the vehicle record from US-1 as JSON.
- The URL has the form `https://<instance>/prweb/api/ManufacturerAPI/v1/vehicle`. It is recorded in the application setting `SCOrch-ManufacturerVehicleServiceSystem!BaseURL` (see US-3).
- Authentication: the service package needs authentication (basic or OAuth 2.0 client credentials), with a dedicated service operator that can only read the US-1 table.

**Acceptance criteria:**
1. **Given** a VIN that is in the manufacturer table, **when** a client POSTs it, **then** the service returns HTTP 200 and the vehicle details as JSON.
2. **Given** a VIN that isn't in the table, **when** it is POSTed, **then** the service returns HTTP 404 with an error body (code and message).
3. **Given** a request with no VIN, a malformed VIN or invalid JSON, **when** it is POSTed, **then** the service returns HTTP 400 with an error body.
4. **Given** a request without valid credentials, **when** it is POSTed, **then** the service returns HTTP 401 and no data.
5. **Given** the service is called from outside Pega (for example curl or Postman), **when** it is called as in AC1, **then** it gives the same result. The request and response are documented in the story's implementation log.

**Notes:** The Sprint0 Vehicle connector is a GET. US-3 changes it to this POST contract.

---

### US-3: Connect Fetch Manufacturer Data to the local manufacturer service
**User story:** As a Service Representative, I want Fetch Manufacturer Data to load the vehicle from the manufacturer service, so that the case shows real manufacturer data and errors follow the failure path.

**Priority:** Must.

**Source:** Sprint0 US-1 AC3, US-3 AC1 and AC3, and the US-3 open items (BaseURL, authentication profile, integration system record).

**Pega context:**
- Application setting `SCOrch-ManufacturerVehicleServiceSystem!BaseURL`, set per environment to the US-2 URL.
- An authentication profile that matches US-2, on the manufacturer connectors.
- A `Data-IntegrationSystem` record "ManufacturerVehicleServiceSystem", set as `pyIntegrationSystemId` on the connectors.
- The Vehicle connector changes to POST with the US-2 request and response mapping.
- `D_Vehicle` switches to its Connector source, and the simulated source is turned off.
- `VehicleIntake_Flow` › Fetch Manufacturer Data (`FetchManufacturerData`).

**Acceptance criteria:**
1. **Given** a Car Service case created with a VIN in the manufacturer table, **when** Fetch Manufacturer Data runs, **then** the case's Vehicle is filled from the service response, and Manufacturer data retrieval status is "Retrieved", with the time of the last sync.
2. **Given** a manufacturer record is edited in the US-1 table, **when** a new case is created for that VIN, **then** the case shows the edited values, which proves the data came through the service and not from a simulation.
3. **Given** a VIN that the manufacturer doesn't know (404), **when** Fetch Manufacturer Data runs, **then** Manufacturer data retrieval status is "Not found", the case continues, and the error is visible in the case history.
4. **Given** the service is unreachable or refuses the credentials, **when** Fetch Manufacturer Data runs, **then** the retrieval status is "Failed", the error is logged in case history, and the case isn't left without an assignment.
5. **Given** the connector, **when** it is checked with the connector's Test Connectivity in Dev Studio, **then** the test succeeds against the US-2 URL.

**Decision needed:** should Fetch Manufacturer Data run before Capture Customer Complaints, so that the representative sees manufacturer data while capturing complaints? This is open item AC3 from Sprint0 US-1.

---

### US-4: Manufacturer Service Record REST service, with a switch to force failures
**User story:** As a tester, I want a local manufacturer endpoint that receives the service record and can be set to fail, so that the post-back, the retries and the Service Exceptions path can all be tested.

**Priority:** Must. Without it, Sprint0 US-3 AC2 and all of Sprint0 US-4 can't be tested.

**Source:** Sprint0 US-3 AC2, US-4 AC1 to AC3, and the US-4 open item "End-to-end test needs the endpoint".

**Pega context:**
- A second Service REST in the US-2 service package: POST `.../ManufacturerAPI/v1/servicerecord`.
- It stores each record it receives in a local table (for example `AxLu-SCOrch-Data-MfrServiceRecord`), keyed by case ID and attempt.
- Test switch: an application setting (for example `SCOrch-ManufacturerAPI!SimulatedSyncResult`) with values Confirmed, Failed and FailTimes:N. FailTimes:N fails the first N attempts for a case and then confirms.
- The Sprint0 Service Record connector, `ManufacturerServiceRecord_Request` and `ManufacturerServiceRecord_Response`, and the Confirm Manufacturer Sync decision.

**Acceptance criteria:**
1. **Given** the switch is Confirmed, **when** Post Service Record to Manufacturer runs, **then** the record is stored in the manufacturer table, Manufacturer synchronization status is "Confirmed", and the case continues to resolution.
2. **Given** the switch is Failed, **when** the post runs, **then** it is retried the configured number of times. After that, the case moves to Service Exceptions and is assigned to the Service Center Supervisor.
3. **Given** the switch is FailTimes:N, with N below the retry limit, **when** the post runs, **then** the case confirms on attempt N+1 and continues to resolution.
4. **Given** the service is called, **when** it answers, **then** its status values are exactly the ones the application expects (Confirmed or Failed). This closes the Sprint0 "status vocabulary" open item.
5. **Given** a stored record, **when** a tester opens it, **then** it shows the case ID, VIN, the date and time, and the fields that `ManufacturerServiceRecord_Request` sent.

**Notes:** The Service Record fields that have no source yet (Service Tasks Performed, Repair Orders Summary, Road Test Passed, Complaints Resolved; BRD gap G-7) can be sent empty in this sprint. Name them in the test guide (US-11).

---

### US-5: Test operators and access groups for every persona
**User story:** As a tester, I want one test operator for each persona, so that every assignment, notification and escalation reaches a real user.

**Priority:** Must.

**Source:** Sprint0 US-2 open item "No supervisors yet", US-4 AC2, and US-5 (the Application Control Agent persona is kept).

**Pega context:**
- The personas: Service Representative, Service Technician, Service Center Supervisor, Application Control Agent, and any others the case type uses.
- Each needs an access group (for example `SCOrch:ServiceCenterSupervisor`), a portal, and work queue membership for the queues the flows route to.
- The Application Control Agent persona doesn't exist in the application yet (Sprint0 US-5 open item).

**Acceptance criteria:**
1. **Given** each persona, **when** its test operator signs in, **then** they get the persona's portal and see the work queues their assignments go to.
2. **Given** a case that reaches an SLA deadline (Sprint0 US-2) or Service Exceptions (Sprint0 US-4), **when** the escalation runs, **then** the Supervisor test operator gets the notification and the assignment.
3. **Given** the Application Control Agent persona, **when** it is added, **then** it has its access group and portal, and Summarize Findings is available to it as the Sprint0 US-5 decision says.
4. **Given** the test operators, **when** they are listed in the test guide (US-11), **then** the guide gives their user IDs and roles. Passwords are handed over outside the repo.

---

### US-6: Show Vehicle and Customer on the intake screens and the case summary
**User story:** As a Service Representative, I want to see the vehicle and customer while I capture complaints and on the case summary, so that I know which car and customer the case is about.

**Priority:** Should.

**Source:** Defect review of the Sprint0 Create and Vehicle Intake screens (2026-12-14): Capture Customer Complaints shows only complaints and service tasks, and the case summary shows "Car service name —".

**Pega context:** Car Service views `CaptureCustomerComplaints`, `pyCaseSummary` and `pyPrimaryFields`, and the data references `Vehicle` and `Customer`.

**Acceptance criteria:**
1. **Given** a case in Vehicle Intake, **when** Capture Customer Complaints opens, **then** it shows, read-only: VIN, Model, Model year and Registration number for the vehicle, and name, email and phone for the customer.
2. **Given** any open Car Service case, **when** its case page opens, **then** the summary panel shows the VIN, the vehicle model and the customer name.
3. **Given** a case, **when** it is created, **then** "Car service name" is set (for example `<Model> – <Customer name>`) or is removed from the summary. Which one is the Product Owner's choice.

---

### US-7: Add Contact to the Car Service Create view
**User story:** As a Service Representative, I want to record the contact person when I create a Car Service case, so that notices go to the right person when they aren't the account holder.

**Priority:** Should.

**Source:** Sprint0 US-8 AC3 (CM-5 lists Contact as a creation field).

**Pega context:** Car Service › Create view (branch copy from Sprint0), a Contact data reference on `AxLu-SCOrch-Data-Contact`, and the customer's primary contact.

**Acceptance criteria:**
1. **Given** the Create view, **when** it opens, **then** it has an optional Contact field, after Customer.
2. **Given** a Customer is chosen, **when** the Contact list opens, **then** it offers that customer's contacts first, or only those contacts. Which one is to be confirmed in the build.
3. **Given** no Contact is chosen, **when** the case is created, **then** the customer's primary contact is used, if there is one.

---

### US-8: Finish the Customer field clean-up after the re-parenting
**User story:** As a developer, I want the Customer and Contact fields to have one source each, so that views, reports and the manufacturer mapping don't read stale duplicates.

**Priority:** Should.

**Source:** Sprint0 US-7 open items (the lower-case duplicate fields, `ManufacturerCustomer_JSON`, views not re-read, guardrails), and the tax ID defect fix (2026-12-14).

**Pega context:**
- `AxLu-SCOrch-Data-Person`, `AxLu-SCOrch-Data-Customer` and `AxLu-SCOrch-Data-Contact`.
- Customer's own GeographicRegion, PrimaryLanguage, LastInteractionDate, Nationality and RelatedAgreements fields.
- The `pyTIN` override on Person: text, up to 20 characters, with no US format check.

**Acceptance criteria:**
1. **Given** the duplicate Customer fields, **when** the clean-up is done, **then** each value is mapped to one field, the duplicates are withdrawn, and Find References shows no remaining use.
2. **Given** a customer with a 12- or 13-digit Japanese tax ID, **when** a Car Service case is created for them, **then** no validation error appears, and the tax ID is displayed and stored unchanged.
3. **Given** the Customer data, **when** the customer list is loaded, **then** the phone number is filled for every seeded customer. It is empty in Sprint0 because the column holds no values.
4. **Given** the Customer views (pySummary, pyDataPreview, pyDetails), **when** they are opened, **then** they show the person fields with no errors or blank labels.
5. **Given** the changed rules, **when** guardrails run, **then** there are no new warnings above informational.

---

### US-9: Supervisor access to the Overdue Vehicles report
**User story:** As a Service Center Supervisor, I want the Overdue Vehicles report on my portal, so that I can see which cases are late without asking a developer.

**Priority:** Should.

**Source:** Sprint0 US-2 open items (report not on a portal, `AsOf` passed by the caller, Repair Orders not included).

**Pega context:** Report `OverdueVehiclesBySLAStatus`, data page `D_OverdueVehicles[AsOf]`, and the Supervisor portal (US-5).

**Acceptance criteria:**
1. **Given** the Supervisor test operator, **when** they open their portal, **then** the Overdue Vehicles report is on it and fills in the current date and time on its own.
2. **Given** cases past their goal or deadline, **when** the report runs, **then** it lists them with case ID, VIN, customer, stage, assignee, goal and deadline, sorted by deadline.
3. **Given** an overdue Repair Order, **when** the report runs, **then** it is listed with its parent Car Service, or the Product Owner confirms that Repair Orders stay out of the report.

---

### US-10: Settle the open flow behaviours: draft mode, retry counter and reminder interval
**User story:** As a Service Center Supervisor, I want the flows to behave the same way in every environment, so that what we test is what goes live.

**Priority:** Should.

**Source:** Sprint0 US-4 open items (draft mode, counter reset) and the US-2 AC1 gap (reminders every 4 hours).

**Pega context:**
- `ServiceResolution_Flow` and any other flow still in draft mode. `VehicleIntake_Flow` came out of draft on 2026-12-14.
- `ManufacturerSyncAttempts` and `.ManufacturerSyncRetryAllowed`.
- The Car Service SLA.

**Acceptance criteria:**
1. **Given** all Car Service and Repair Order flows, **when** they are checked, **then** none is in draft mode.
2. **Given** a case that comes back from Service Exceptions into Service Resolution, **when** the post is retried, **then** the attempt counter behaves as the Product Owner decided: it resets or it doesn't, and the rule is written down.
3. **Given** a Car Service case past its 2-day goal, **when** it is still open, **then** the assignee is reminded every 4 hours until the deadline. Alternatively, the Product Owner accepts the Sprint0 behaviour (one reminder at the goal, then repeats after the deadline), and Sprint0 US-2 AC1 is updated.
4. **Given** the retry limit setting, **when** it is set to 10 or more, **then** the retry check still compares numbers correctly. This is the Sprint0 US-4 type open item.

**Decisions needed:** counter reset, and the reminder mechanism (AC2 and AC3).

---

### US-11: End-to-end test data and a test run guide
**User story:** As a tester, I want seeded data and a written guide for the full Car Service journey, so that Sprint0 and Sprint1 can be tested end to end in one instance.

**Priority:** Must.

**Source:** User request (2026-12-14): Sprint0 isn't testable on its own.

**Pega context:**
- The manufacturer tables (US-1 and US-4), and the application's Vehicle, Customer and Contact data.
- The test operators (US-5) and the manufacturer test switch (US-4).

**Acceptance criteria:**
1. **Given** a freshly deployed branch, **when** the seed step runs (data import or a data transform), **then** the vehicles, customers, contacts and manufacturer records the guide needs exist, and running it again creates no duplicates.
2. **Given** the guide, **when** a tester follows it, **then** they can run these scenarios end to end without developer help:
   - (a) happy path: Create → Vehicle Intake with manufacturer data → Assessment → Repair Order → Road Test → Invoice and Payment → Post Service Record Confirmed → Resolved;
   - (b) unknown VIN at intake;
   - (c) sync fails, then succeeds before the retry limit;
   - (d) sync fails until the limit → Service Exceptions → Supervisor;
   - (e) SLA goal and deadline escalation, with a shortened SLA or a documented way to fast-forward.
3. **Given** each scenario, **when** the guide lists it, **then** it names the test operator, the input data, the switch setting and the expected result, and links to the Sprint0 and Sprint1 story and AC it proves.
4. **Given** the stand-in manufacturer, **when** the guide describes it, **then** it says how to repoint the BaseURL and authentication to a real manufacturer later, and which rules to remove.

**Notes:** The guide is `Sprints/Sprint1/E2E-Test-Guide.md`. Test case design in `TestCases.md` stays with the test team. No PegaUnit tests are created without the team's agreement.
