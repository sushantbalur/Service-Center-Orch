# Sprint0 user stories: BPJP-181091 Car Service Center Management

- Source review: Revision1 ([analysis](../../Revisions/Revision1/analysis.md), [change log](../../Revisions/Revision1/change-log.md), [traceability](../../Revisions/Revision1/traceability.md))
- Review date: 2026-12-09 (approved for import)
- Requirements: `main` @ `429aad1a08243f3d443601e7a02195bd6154b203`

These stories cover every finding the Blueprint review left open. They are planned for the App Studio build after the import.

| Story ID | Title | Priority | Area | Source findings |
|---|---|---|---|---|
| US-1 | Require Vehicle and Customer when a Car Service case is created | Should | Data model / views | F-05 |
| US-2 | Case-level SLAs, reminders and Supervisor escalation | Should | SLA | F-03, F-09 |
| US-3 | Connect the manufacturer REST resources to the integration steps | Could | Integration | F-10 (build part) |
| US-4 | Retry a failed manufacturer sync and send the case to Service Exceptions | Must | Case type | F-01 (build part) |
| US-5 | Confirm the Application Control Agent persona and the Summarize Findings AI step | Won't (this release) | Scope | F-13 |
| US-6 | Check the Car Service charge and invoice views after the type change | Could | Views | Review incident (change log rows 23–24) |
| US-7 | Re-parent Customer to Data-Party-Person through a shared person class, and add the extra fields | Should | Data model | Import design decision (2026-12-10) |
| US-8 | Re-parent Contact to the shared person class, and add the extra fields | Should | Data model | Import design decision (2026-12-10) |

---

### US-1: Require Vehicle and Customer when a Car Service case is created
**User story:** As a Service Representative, I want Vehicle (VIN) and Customer to be required when I create a Car Service case, so that the manufacturer lookup, customer notices and child Repair Orders always have the data they need.

**Priority:** Should. F-05 is High.

**Source:** F-05. Requirements CM-5, G-10, BO-1.

**Pega context:** Car Service case type › Create stage › Create view. The fields are `Vehicle` (Vehicle data reference, with VIN) and `Customer` (Customer data reference).

**Acceptance criteria:**
1. **Given** a Service Representative on the Car Service Create view, **when** they submit without a Vehicle, **then** the form shows a required-field error and no case is created.
2. **Given** the same view, **when** they submit without a Customer, **then** the form shows a required-field error and no case is created.
3. **Given** a VIN and a Customer have been entered, **when** the case is submitted, **then** the case is created and Fetch Manufacturer Data runs with that VIN.

**Notes:** You chose to do this in App Studio. The review didn't check whether the Blueprint can mark creation fields as required.

---

### US-2: Case-level SLAs, reminders and Supervisor escalation
**User story:** As a Service Center Supervisor, I want overdue Car Service and Repair Order cases to remind the assignee and escalate to me, so that vehicles are returned within the agreed time.

**Priority:** Should. F-03 is High and F-09 is Medium.

**Source:** F-03 and F-09. Requirements SL-1, SL-2, BO-3, RO-03, G-4, G-5, G-6.

**Pega context:**
- Case-level service levels on Car Service (goal 2 days, deadline 3 days) and Repair Order (goal 1 day, deadline 2 days).
- The Blueprint already has step SLAs on Perform Repair Work, Conduct Road Test and Arrange Pickup Delivery.
- The persona to notify is Service Center Supervisor.

**Acceptance criteria:**
1. **Given** a Car Service case that is still open at its 2-day goal, **when** the goal passes, **then** the case urgency rises and the assignee is reminded every 4 hours until the case is resolved or reaches its deadline.
2. **Given** a Car Service or Repair Order case that reaches its deadline, **when** the deadline passes, **then** the Service Center Supervisor (by persona, not only "Manager") is notified and can see the case in the overdue report.
3. **Given** a Repair Order created under a Car Service, **when** its deadline is set, **then** it ends at least 1 day before the parent Car Service deadline. Alternatively, the parent deadline is adjusted to fit, and that rule is documented.

**Notes:**
- The Blueprint has no case-level SLA or repeat interval.
- The Notify options on a step don't include personas.
- This story depends on the "Overdue Vehicles by SLA Status" report (F-08, already in the Blueprint).

---

### US-3: Connect the manufacturer REST resources to the integration steps
**User story:** As a Service Representative, I want vehicle, owner and service history data loaded automatically from the manufacturer, and the finished service record posted back, so that I don't re-key manufacturer data.

**Priority:** Could. F-10 is Medium, and the resource part is already fixed.

**Source:** F-10 (build part). Requirements BO-1, BO-4, CS-02, CS-26, G-3.

**Pega context:** The Manufacturer Vehicle Service System has four resources: Vehicle, Customer, Service History (added in this review) and Service Record. Two Car Service steps use them:
- **Fetch Manufacturer Data:** GET Vehicle, Customer and Service History.
- **Post Service Record to Manufacturer:** POST Service Record.

**Acceptance criteria:**
1. **Given** a Car Service case with a VIN, **when** Fetch Manufacturer Data runs, **then** Vehicle, Customer and Previous service history are filled in from the connector responses.
2. **Given** a completed service, **when** Post Service Record to Manufacturer runs, **then** the record is sent and Manufacturer synchronization status shows the response.
3. **Given** the manufacturer API returns an error, **when** either step runs, **then** the error is logged and the case follows the failure path in US-4.

**Notes:** The Blueprint only defines the resources. It links steps to them in description text only, so the connectors and data pages must be built in App Studio.

---

### US-4: Retry a failed manufacturer sync and send the case to Service Exceptions
**User story:** As a Service Center Supervisor, I want a failed write-back to the manufacturer to be retried and then sent to Service Exceptions, so that no Car Service case resolves without the manufacturer getting the service record.

**Priority:** Must. F-01 is Critical; the decision step was added in the Blueprint.

**Source:** F-01 (build part). Requirements BO-4, CS-26, INT-2, G-2.

**Pega context:**
- Car Service case type › the "Confirm Manufacturer Sync" Decision step, after Post Service Record to Manufacturer.
- Its business rule is in the Blueprint.
- The case moves to the Service Exceptions stage.

**Acceptance criteria:**
1. **Given** Manufacturer synchronization status is not "Success", **when** Confirm Manufacturer Sync runs, **then** the post is retried a set number of times. The number is set in configuration.
2. **Given** the retries are used up, **when** the decision runs again, **then** the case changes stage to Service Exceptions and is assigned to the Service Center Supervisor.
3. **Given** the sync succeeds, **when** the decision runs, **then** the case continues to resolution.

**Notes:** The Blueprint can't model the retry loop or the Change Stage action. This story depends on US-3.

---

### US-5: Confirm the Application Control Agent persona and the Summarize Findings AI step
**User story:** As the product owner, I want to confirm with the business whether the Application Control Agent persona and the Summarize Findings AI step are wanted, so that scope and licensing are clear before the build.

**Priority:** Won't (this release) unless the business confirms. F-13 is Low.

**Source:** F-13 (scope).

**Pega context:**
- The Application Control Agent persona is a Blueprint default.
- Summarize Findings is an AI agent step in the Repair Order case type.

**Acceptance criteria:**
1. **Given** the business has reviewed the scope, **when** they decide, **then** the decision (keep or remove each item) is recorded in the requirements repo.
2. **Given** an item is removed, **when** the application is built, **then** that persona or step isn't in the application.

**Notes:** The review accepted keeping both for now.

---

### US-6: Check the Car Service charge and invoice views after the type change
**User story:** As a Service Representative, I want the charges and invoice screens to show service charges correctly, so that customers are billed correctly.

**Priority:** Could.

**Source:** A review incident, change log rows 23–24. Related finding F-14.

**Pega context:**
- Car Service › the `Service charges` field: Service Charge, embedded, Multiple.
- The views that show charges and the consolidated invoice.

**Acceptance criteria:**
1. **Given** the imported application, **when** the Car Service charge and invoice views are opened, **then** Service charges appears as a list of Service Charge rows with their subfields, including Service task as a Service Task reference.
2. **Given** a case with several service charges, **when** the invoice is calculated, **then** Consolidated invoice amount includes every service charge and every resolved repair charge.

**Notes:** During the review, `Service charges` was briefly saved as a single Service Task reference and then reverted. The Blueprint AI may have regenerated views in that window.

---

### US-7: Re-parent Customer to Data-Party-Person through a shared person class, and add the extra fields
**User story:** As an application architect, I want Customer to inherit from the platform's `Data-Party-Person`, so that name, contact and address fields use the standard `py*` fields and Customer and Contact share one person model.

**Priority:** Should.

**Source:** Import design decision on 2026-12-10. All objects are built from the Blueprint, and Customer and Contact are re-parented afterwards. Not building them would break the references in 8 other objects and lose the generated Customer REST resource and data page. Requirements INT-1, CS-02, BO-1, G-9/F-11.

**Pega context:**
- Generated class: `<Org>-<App>-Data-Customer` (Customer data object, external source: Manufacturer Vehicle Service System, 19 fields after F-11).
- New intermediate class: `<Org>-<App>-Data-Person`, with directed parent `Data-Party-Person` and pattern parent `<Org>-<App>-Data`. Abstract, no data records of its own.
- Customer's directed parent changes from `Data-` to `<Org>-<App>-Data-Person`.
- Field definitions live on `Data-Party` (Pega-ProCom). `Data-Party-Person` and `Data-Party-Org` add none in this environment.
- References to keep: Car Service.Customer, Repair Order.Customer, Vehicle.Owner, Invoice.Customer, Payment.Customer, Repair Part.Customer, Manufacturer.Customer, Contact.Related Customer Accounts.

**Field mapping (Customer → inherited or new):**

| Blueprint field | Action | Target |
|---|---|---|
| Customer name | Map to inherited | `pyFullName`, also `pyFirstName` and `pyLastName` |
| Email Address | Map to inherited | `pyEmail1` |
| Phone Number | Map to inherited | `pyPhoneNumber`, plus `pyMobilePhone` if the API returns it |
| Address | Map to inherited | `pyHomeStreet`, `pyHomeCity`, `pyHomeState`, `pyHomePostalCode`, `pyHomeCountry` |
| Communication preferences | Map to inherited | `pyCorrPreferences` |
| Tax Identification Number | Map to inherited | `pyTIN` |
| Nationality | Move to shared class | `<Org>-<App>-Data-Person.Nationality` (Text) |
| Primary language | Move to shared class | `.PrimaryLanguage` (Text) |
| Geographic region | Move to shared class | `.GeographicRegion` (Text) |
| Last interaction date | Move to shared class | `.LastInteractionDate` (Date) |
| Related Agreements | Move to shared class | `.RelatedAgreements` (Text) |
| Customer ID | Keep on Customer (key) | `.CustomerID` (Text, key; the manufacturer's owner ID) |
| Account type | Keep on Customer | `.AccountType` (Text) |
| Relationship type | Keep on Customer | `.RelationshipType` (Text) |
| Credit Profile | Keep on Customer | `.CreditProfile` (Text) |
| Customer Since Date | Keep on Customer | `.CustomerSinceDate` (Date) |
| Loyalty Program Status | Keep on Customer | `.LoyaltyProgramStatus` (Text). Confirm the manufacturer API returns it (as for F-11). |
| Primary Contact | Keep on Customer | `.PrimaryContact` (Contact, single reference) |
| Related Contacts | Keep on Customer | `.RelatedContacts` (Contact, list reference) |

**Acceptance criteria:**
1. **Given** the imported application, **when** the class hierarchy is opened, **then** `<Org>-<App>-Data-Customer` has directed parent `<Org>-<App>-Data-Person`, and that class has directed parent `Data-Party-Person`.
2. **Given** the mapping table, **when** the Customer data model is opened, **then** the six mapped fields have no duplicate property: the generated property is deleted or replaced by the inherited `py*` property. The shared fields exist once, on `<Org>-<App>-Data-Person`.
3. **Given** the Customer REST response mapping (US-3), **when** Fetch Manufacturer Data runs for a VIN, **then** the owner's name, email, phone, address and tax ID land in the inherited `py*` fields, and every other field lands in its new property.
4. **Given** every view, data page, report and reference that used a replaced property, **when** the application is checked with the Guardrails and Find-References tools, **then** none points to a deleted property, and the Car Service and Repair Order views still show the customer.
5. **Given** existing references to Customer (the eight listed above), **when** the re-parent is done, **then** each still resolves to Customer, with no type change.

**Notes:**
- Re-parent before any case data exists, so no stored Customer records need migration.
- `Data-Party` is the classic work-party model and its sections are UI-kit. In Constellation, build the Customer views from the inherited properties; don't reuse the `Data-Party` sections.
- Manufacturer stays a plain data object from the Blueprint and is not re-parented to `Data-Party-Org`. Twenty-six of its 29 fields are integration and sync settings, so inheritance would add only company name and address.

---

### US-8: Re-parent Contact to the shared person class, and add the extra fields
**User story:** As an application architect, I want Contact to share the person model with Customer, so that the person who collects or authorises a vehicle is stored the same way as the owner.

**Priority:** Should. This story depends on US-7, which creates the shared class.

**Source:** Import design decision on 2026-12-10, as for US-7.

**Pega context:**
- Generated class: `<Org>-<App>-Data-Contact` (local Pega data object, 12 fields).
- Its directed parent changes from `Data-` to `<Org>-<App>-Data-Person`.
- References to keep: Car Service.Contact, Customer.Primary Contact, Customer.Related Contacts, Manufacturer.Contact.

**Field mapping (Contact → inherited or new):**

| Blueprint field | Action | Target |
|---|---|---|
| Full Name | Map to inherited | `pyFullName`, also `pyFirstName` and `pyLastName` |
| Email Address | Map to inherited | `pyEmail1` |
| Phone Number | Map to inherited | `pyPhoneNumber` |
| Communication Preferences | Map to inherited | `pyCorrPreferences` |
| Nationality, Primary language, Geographic Region, Last interaction date, Related Agreements | Use the shared class | Fields from US-7 on `<Org>-<App>-Data-Person`. Delete Contact's copies. |
| Contact ID | Keep on Contact (key) | `.ContactID` (Text, key) |
| Favorability Rating | Keep on Contact | `.FavorabilityRating` (Decimal) |
| Related Customer Accounts | Keep on Contact | `.RelatedCustomerAccounts` (Customer, list reference) |

**Acceptance criteria:**
1. **Given** the imported application, **when** the class hierarchy is opened, **then** `<Org>-<App>-Data-Contact` has directed parent `<Org>-<App>-Data-Person`.
2. **Given** the mapping table, **when** the Contact data model is opened, **then** Contact defines only `ContactID`, `FavorabilityRating` and `RelatedCustomerAccounts`; all other fields are inherited.
3. **Given** the Car Service Create view (CM-5 lists Contact as a creation field), **when** a Service Representative adds a contact, **then** name, email and phone save to the inherited fields and show again on the case.
4. **Given** every view, data page and reference that used a replaced property, **when** the application is checked with the Guardrails and Find-References tools, **then** none points to a deleted property.

**Notes:** Contact is local to Pega, not from the manufacturer API, so no connector mapping changes.
