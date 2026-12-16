# Sprint2 user stories: BPJP-181091 Car Service Center Management

- Source: the Sprint2 UI frame [`UIFrames/Create Screen.png`](UIFrames/Create%20Screen.png) and the Sprint1 implementation logs (`../Sprint1/Implementation/US-1.md`, `US-7.md`)
- Written: 2026-12-16
- Goal: revamp the Create stage of the Car Service case so a Service Representative is guided through picking the vehicle, customer and contact

Sprint1 left the Create view as a plain two-column form: Vehicle (VIN), Customer and an optional Contact. Sprint2 covers the Create stage only. It replaces that form with the guided screen in the UI frame, without changing the data model or the creation rules.

| Story ID | Title | Priority | Area | Builds on |
|---|---|---|---|---|
| US-1 | Revamp the Car Service Create screen to the Sprint2 UI frame | Must | Views / UX | Sprint1 US-1, US-7 |

**Dependencies:** Sprint1 branch `Sprint1-All` must be merged first, for the Contact field and the `D_CustomerContactList` data page (Sprint1 US-7).

---

### US-1: Revamp the Car Service Create screen to the Sprint2 UI frame
**User story:** As a Service Representative, I want a guided Create screen that shows what I have picked and what is still missing, so that I can start a Car Service quickly and without errors.

**Priority:** Must.

**Source:** [`UIFrames/Create Screen.png`](UIFrames/Create%20Screen.png). Builds on Sprint1 US-1 (required Vehicle and Customer) and US-7 (optional Contact).

**Pega context:**
- Car Service (`AxLu-SCOrch-Work-CarService`) › Create stage › view `Create` and flow action `Create`.
- Data sources stay the same: `D_VehicleList` (VIN), `D_CustomerList`, and `D_CustomerContactList[CustomerID]` (the chosen customer's contacts).
- Keep the existing rules: validation `ValidateVehicleAndCustomer` and post-processing `DefaultContactFromCustomer` (empty Contact → the customer's primary contact).
- Standard Constellation form templates can't produce the two-panel layout, the progress ring, the VIN card list or the contact chips. Build these as a Constellation DX custom component (for example a custom form template for the Create view) in the DX component repository. Keep the case data model and rules unchanged: the component reads and writes `.Vehicle`, `.Customer` and `.Contact` only.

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
- In the frame, the contact chips show customer names (Hiroshi Tanaka, Yuki Yamamoto and others). The build lists the chosen customer's contacts, as in Sprint1 US-7, not customers.
- The minimise button and the car illustration look decorative; confirm in refinement whether minimise is needed.
- Colours (purple gradient, green progress) come from the frame. If they clash with the application theme, align them with the theme.
- The frame shows five vehicles, the current sample data. The VIN list must work with a larger table, for example by filtering on the server or showing only the top matches.
- Out of scope: changes to the Vehicle, Customer or Contact data, the validation and defaulting rules, and the stages after Create.
