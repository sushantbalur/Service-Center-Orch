# US-7 implementation: Add Contact to the Car Service Create view

**Status:** Implemented (AC1–AC3 Done; AC2 list holds the primary contact only until Related Contacts can be stored, see open items)
**Branch:** Sprint1-All, unmerged, waiting for review and merge
**Application:** SCOrch:01.01.01 on omnicom.pegademo.com
**Date:** 2026-12-15
**Story:** [US-7](../User%20Stories.md) in Sprint1

## Feasibility (before any change)
Partially implementable as found: the sample data had no link between customers and contacts (every customer's Primary Contact and Related Contacts were empty; the contacts' Related Customer Accounts hold `ACC-…` values that match no customer ID). User choices:
- **Data:** fill the Customer links (Primary Contact and Related Contacts) in the sample customers.
- **AC2:** the Contact list shows **only** the chosen customer's contacts.

## Acceptance criteria
| AC | Criterion (short) | Status | Evidence |
|---|---|---|---|
| AC1 | Create view has an optional Contact field after Customer | Done | Create view (branch copy): Vehicle, Customer, Contact. Cases C-191042/C-191043 Create assignment lists `.Contact.pyGUID` (ObjectReference, not required) third. |
| AC2 | With a Customer chosen, the Contact list offers that customer's contacts only | Done (decision: only) | Contact field uses `D_CustomerContactList[CustomerID: .Customer.CustomerID]`. CUS-847291 → Margaret Chen; CUS-428539 (no links) → empty list. |
| AC3 | No Contact chosen → the customer's primary contact is used, if any | Done | Case C-191042 (CUS-847291, no contact chosen): `.Contact` = Margaret Chen (CT-847291). Case C-191043 (CUS-428539, no primary contact): Contact stays empty. |

## Sample data change
| Customer | Primary contact |
|---|---|
| CUS-847291 Hiroshi Tanaka | Margaret Chen (CT-847291) |
| CUS-562014 Yuki Yamamoto | David Rothschild (SC-562014) |
| CUS-193758 Kenji Nakamura | Elena Vasquez (CT-481956) |
| CUS-704625 Sakura Suzuki | James O'Sullivan (SC-715638) |
| CUS-428539 Takeshi Kobayashi | none (kept empty to show the "no primary" path) |

Related Contacts were set too (CUS-847291 also Elena Vasquez; CUS-562014 also Priya Kapoor), but the customer table did not keep the page list; see open items.

## Rules changed (branch Sprint1-All)
| Rule type | Name | Class | Action |
|---|---|---|---|
| View | Create | AxLu-SCOrch-Work-CarService | Updated: Contact data reference after Customer, optional, list `D_CustomerContactList` with parameter CustomerID = `.Customer.CustomerID`, display `.Contact.pyFullName` |
| Data Page | D_CustomerContactList (list, thread, param CustomerID) | AxLu-SCOrch-Data-Contact | Created; source data transform LoadCustomerContacts |
| Data Transform | LoadCustomerContacts | Code-Pega-List | Created: the customer's Related Contacts, plus the Primary Contact if not already listed |
| Data Transform | DefaultContactFromCustomer | AxLu-SCOrch-Work-CarService | Created: if Contact is blank and the customer has a primary contact, copy it from `D_Contact` |
| Flow Action | Create | AxLu-SCOrch-Work-CarService | Updated: post-processing transform DefaultContactFromCustomer |
| Activity | TmpLinkSampleContacts | AxLu-SCOrch-Data-Customer | One-off sample data activity, run once; **delete before merge** |
| Data Transform | LoadCustomerContacts | AxLu-SCOrch-Data-Contact | Unused first attempt (list transforms resolve on Code-Pega-List); **delete before merge** |

## PegaUnit
No PegaUnit tests exist for the changed rules; none created.

## Open items
- **Delete before merge:** activity `TmpLinkSampleContacts` (Customer) and data transform `LoadCustomerContacts` on AxLu-SCOrch-Data-Contact. Dev Studio's Actions menu had no Delete; remove them in branch review.
- **Related Contacts not stored:** the customer table keeps Primary Contact but not the Related Contacts page list, so the Contact list shows only the primary contact today. To list several contacts per customer, store the link on the contact (for example a CustomerID field) or add a link table, and point LoadCustomerContacts at it.
- **Contact data:** the contacts' Related Customer Accounts (`ACC-…`) still don't match customer IDs; clean up or map when real data arrives.
- **UI check:** the cascading list (Contact refreshes when Customer changes) was checked through the DX API, not in the portal; run the US-7 test case in the portal after merge.

## Test cases
The US-7 test cases in `TestCases.md` are the team's to run after the branch is merged.
