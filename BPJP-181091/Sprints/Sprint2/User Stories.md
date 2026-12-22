# Sprint2 user stories: BPJP-181091 Car Service Center Management

- Source: the Sprint2 UI frame [`UIFrames/Create Screen.png`](UIFrames/Create%20Screen.png) and the Sprint1 implementation logs
- Written: 2026-12-16
- Goal: revamp the Create stage of the Car Service case so a Service Representative is guided through picking the vehicle, customer and contact

Create view is a plain two-column form: Vehicle (VIN), Customer and an optional Contact. Sprint2 covers the Create stage, plus one addition to the Vehicle Intake service task list (US-2). It replaces that form with the guided screen in the UI frame, without changing the data model or the creation rules.

| Story ID | Title | Priority | Area | Builds on |
|---|---|---|---|---|
| US-1 | Revamp the Car Service Create screen to the Sprint2 UI frame | Must | Views / UX | Sprint1 US-1, US-7 |
| US-2 | Offer "Denting and Painting" in the Vehicle Intake service task list | Should | Data / reference data | Sprint0 Vehicle Intake |
| US-3 | Change the Create screen title to "Spa your car" | Should | Views / UX | Sprint2 US-1 |

**Dependencies:** The `D_CustomerContactList` .

---

### US-1: Revamp the Car Service Create screen to the Sprint2 UI frame
**User story:** As a Service Representative, I want a guided Create screen that shows what I have picked and what is still missing, so that I can start a Car Service quickly and without errors.

**Priority:** Must.

**Source:** [`UIFrames/Create Screen.png`](UIFrames/Create%20Screen.png). Builds on Sprint1 US-1 (required Vehicle and Customer) and US-7 (optional Contact).

**Pega context:**
- Car Service (`AxLu-SCOrch-Work-CarService`) › Create stage › view `Create` and flow action `Create`.
- Data sources stay the same: `D_VehicleList` (VIN), `D_CustomerList`, and `D_CustomerContactList[CustomerID]` (the chosen customer's contacts).
- Keep the existing rules: validation `ValidateVehicleAndCustomer` and post-processing `DefaultContactFromCustomer` (empty Contact → the customer's primary contact).
- Standard Constellation form templates can't produce the two-panel layout, the progress ring, the VIN card list or the contact chips. Keep the case data model and rules unchanged: the component reads and writes `.Vehicle`, `.Customer` and `.Contact` only.

**Layout from the frame:**
- **Left panel:** a "New request" status chip, the title "Create Car Service", the help text "Pick the vehicle by VIN, then link the customer and a contact person.", a progress ring ("n of 2 required fields done"), a checklist (1 Vehicle, 2 Customer, 3 Contact · Optional) and a car illustration.
- **Right panel:** the breadcrumb "Workshop / Services / New", a close button, three field cards (Vehicle, Customer, Contact) and a footer with keyboard hints, **Cancel** and **Create service**.

**Acceptance criteria:**
1. **Given** a Service Representative starts a Car Service, **when** the Create screen opens, **then** it shows the left progress panel and the right form panel as in the UI frame, with the breadcrumb Workshop / Services / New, and nothing is selected.
2. **Given** the Vehicle card, **when** the user types in "Search by VIN", **then** the list of VIN cards filters as they type, a badge shows how many vehicles match, and selecting a card highlights it with a check. Vehicle is required.
3. **Given** the Customer card, **when** the user picks a customer from the customer list, **then** the card shows the customer's name with a check. Customer is required.
4. **Given** a customer is chosen, **when** the Contact card opens, **then** it offers only that customer's contacts (the Sprint1 US-7 list) as chips with the person's initials and name. Contact is optional. If none is chosen, the case gets the customer's primary contact, as today.
5. **Given** the user selects or clears a field, **when** the selection changes, **then** the progress ring and checklist update at once: "n of 2 required fields done". Vehicle and Customer are ticked and show the chosen VIN and customer name. Contact is labelled Optional, and shows the chosen contact once one is picked.
6. **Given** the screen is filled in, **when** the user clicks **Create service** or presses Ctrl+Enter, **then** the case is created only if Vehicle and Customer are set. Otherwise the same required-field messages as today appear on the missing cards. **Cancel**, the close button and Esc leave without creating a case.
7. **Given** a keyboard or screen-reader user, **when** they use the screen, **then** every control is reachable by keyboard, with a visible focus state and an accessible label (including the VIN cards and contact chips), and text and controls meet WCAG 2.1 AA contrast.

**Notes:**
- The minimise button and the car illustration look decorative; confirm in refinement whether minimise is needed.
- Colours (purple gradient, green progress) come from the frame. If they clash with the application theme, align them with the theme.
- The frame shows five vehicles, the current sample data. The VIN list must work with a larger table, for example by filtering on the server or showing only the top matches.
- Out of scope: changes to the Vehicle, Customer or Contact data, the validation and defaulting rules, and the stages after Create.

---

### US-2: Offer "Denting and Painting" in the Vehicle Intake service task list
**User story:** As a Service Representative, I want "Denting and Painting" in the list of service tasks during Vehicle Intake, so that I can record body work when the customer asks for it.

**Priority:** Should.

**Source:** Business request (2026-12-22). The Vehicle Intake list doesn't include "Denting and Painting" today.

**Pega context:**
- Car Service (`AxLu-SCOrch-Work-CarService`) › Vehicle Intake stage › step Capture Customer Complaints › view `CaptureCustomerComplaints`, the Service tasks table.
- The table is a multi-select data reference on `.ServiceTasks`, with its list from `D_ServiceTaskList` (class `AxLu-SCOrch-Data-ServiceTask`, local data, selection key `.pyGUID`).
- Today the list returns five records: Synthetic oil and filter replacement, Brake pad inspection and replacement, Coolant system flush and refill, Engine air filter cleaning, and Tire rotation and balance. The Task type values in use are Oil change, Washing, Other, Feature add-on and Greasing.

**Acceptance criteria:**
1. **Given** a Car Service case at Capture Customer Complaints, **when** the Service tasks table loads, **then** it lists a service task named "Denting and Painting", along with the existing tasks.
2. **Given** the "Denting and Painting" task, **when** it is shown, **then** it has a task description (for example "Repair dents and repaint damaged body panels"), Task type "Denting and Painting" (added to the Task type values if it isn't there), and Task status "Requested", like the other offered tasks.
3. **Given** a Service Representative selects "Denting and Painting", **when** they submit Capture Customer Complaints, **then** it is saved on the case's Service tasks, and it shows in the case's Service tasks tab.
4. **Given** the change, **when** it is moved to another environment, **then** the new record travels with the application (in the branch's ruleset or a data instance in the product rule), so it isn't added by hand in each environment.

**Notes:**
- The service charge and estimated duration for denting and painting aren't defined. Confirm them with the business in refinement; until then they follow the other records' defaults (0).
- Out of scope: pricing rules, and assigning body-work tasks to a specialist technician.

---

### US-3: Change the Create screen title to "Spa your car"
**User story:** As a Service Representative, I want the Create screen's left panel to say "Spa your car", so that the screen matches the service center's brand voice.

**Priority:** Should.

**Source:** Business request (2026-12-22). It changes the left-panel title in the Sprint2 UI frame [`UIFrames/Create Screen.png`](UIFrames/Create%20Screen.png), which shows "Create Car Service".

**Pega context:**
- Car Service (`AxLu-SCOrch-Work-CarService`) › Create stage › view `Create`, as revamped in Sprint2 US-1 (left panel title).
- The text should come from a field value or localisation entry, not be hard-coded, so it can be changed or translated later.

**Acceptance criteria:**
1. **Given** a Service Representative starts a Car Service, **when** the Create screen opens, **then** the left panel title reads "Spa your car" (exactly this text and capitalisation, with no leading or trailing spaces) in place of "Create Car Service".
2. **Given** the new title, **when** the screen is shown, **then** everything else in the left panel stays as in the UI frame: the "New request" chip, the help text, the progress ring, the checklist and the illustration.
3. **Given** a screen reader, **when** it reads the Create screen, **then** the title is announced as "Spa your car", and the screen's heading uses the same text.

**Notes:**
- This story depends on US-1 (the revamped Create screen). If US-1 is built after this story, build the new title into it there.
- Only the left-panel title changes. The case type name "Car Service", the breadcrumb, the **Create service** button and the case labels elsewhere stay the same unless the business asks otherwise.

