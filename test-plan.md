# Test Plan

Demo Web Shop

| **Application** | [https://demowebshop.tricentis.com/](https://demowebshop.tricentis.com/) |
| --- | --- |
| **Author** | Medea Shartava |
| **Version** | 1.1 – 23 Dec 2026 |
| **Related** | Test Strategy; Checklist.xlsx; Testcases.xlsx; Defects.xlsx |

## 1. Features under test

| **Module** | **What’s covered** | **Items** | **Cases** | **Risk** |
| --- | --- | --- | --- | --- |
| Authentication & Authorization | Registration, login, account management | 40 | 29 | **High** |
| Product catalog and details | Product catalog, search, product details, wishlist and compare list | 28 | 20 | **Medium** |
| Shopping cart | Cart contents and updates, totals, promotions and shipping estimate, persistence and navigation | 14 | 13 | **High** |
| Checkout | Checkout flow, billing address, shipping address, shipping method, payment method, payment information, order confirmation and completion | 31 | 17 | **High** |
| End-to-end customer journeys | New customer, returning customer and guest journeys | 3 | 3 | **High** |
| Site-wide features | Menus, breadcrumbs, footer links, header counters, newsletter | 5 | 1 | **Low** |
| Non-functional | Compatibility, accessibility, performance (page load time), basic security (HTTPS, error pages) | 8 | 7 | **Medium** |
| **Total** |  | **129** | **90** |  |

Items are checklist items. A test case can cover more than one item, and an item can be covered by more than one case.

### Coverage of checklist items

| **Coverage** | **Items** | **Meaning** |
| --- | --- | --- |
| Test case | 87 | Covered by a scripted test case (Testcases.xlsx) |
| Checklist only | 37 | Checked and marked directly on the checklist, with no separate test case |
| Exploratory | 2 | Covered in a time-boxed exploratory session (section 6) |
| Not testable | 3 | Cannot be tested on the demo site (section 2) |
| **Total** | **129** |  |

### Priority split

| **Priority** | **Checklist items** | **Test cases** |
| --- | --- | --- |
| High | 35 | 33 |
| Medium | 57 | 55 |
| Low | 37 | 2 |
| **Total** | **129** | **90** |

## 2. Out of scope and not testable

### Out of scope

- API testing for backend services

- Third-party system internal functionality

- Penetration testing beyond basic input checks

- Email delivery (registration, password recovery, Email a friend, newsletter)

- Admin or back-office

- Load and stress testing

### Not testable on the demo site

Orders on the demo site never leave the pending state, so features that depend on a completed or paid order cannot be fully exercised.

| **Item** | **Feature** | **Reason** |
| --- | --- | --- |
| 1.3.10 | Downloadable products | The product appears in the downloads list as pending, but the download is not available because the order stays pending (status Blocked). |
| 1.3.11 | Back in stock subscriptions | No out-of-stock product offers the “Notify me when available” option. |
| 1.3.12 | Reward points | Points could not be earned or redeemed because all orders stay pending. |
| 3.2.3 | Gift card codes | A virtual gift card can be bought, but the order stays pending and no code is generated. |

## 3. Test design notes

### Login outcomes decision table

| **Email registered?** | **Password correct** | **Expected** | **Case** |
| --- | --- | --- | --- |
| Yes | Yes | Logged in | AUTH-LOG-001 |
| Yes | No | Generic message | AUTH-LOG-002 |
| No | – | Generic message | AUTH-LOG-003 |
| Empty email or password | – | Login refused | AUTH-LOG-004 |

The message is the same for a wrong password and for an unknown email, so the form does not reveal which emails are registered. The Forgot password form does not follow this rule (DEF-004).

### Quantity boundaries

| **Partition** | **Values** | **Expected** | **Cases** |
| --- | --- | --- | --- |
| Below minimum | -1, 0 | Product page: rejected with a message. Cart and wishlist: product is removed | PROD-DET-003, CART-CONT-004, PROD-WISH-002 |
| Valid | 1, 10000 | Accepted | CART-CONT-004, PROD-WISH-002 |
| Above maximum | 10001, 9999999 | Rejected with a message | PROD-DET-003, CART-CONT-004, PROD-WISH-002 |
| Not a number | abc | Rejected | PROD-DET-003, CART-CONT-004, PROD-WISH-002 |

### Password length boundary

| **Partition** | **Value** | **Expected** | **Case** |
| --- | --- | --- | --- |
| Below minimum | 5 characters | Account is not created; message is displayed | AUTH-REG-005 |
| Minimum | 6 characters | Account is created | AUTH-REG-005 |

Payment fields: credit card fields are tested empty (CHCK-PAY-004) and with invalid values (CHCK-PAY-003): a changed digit, a too-short number, letters, a past expiration date and invalid card codes. A purchase order is tested with an empty and an invalid number (CHCK-PAY-006).

When the site does not enforce a rule, the finding is logged as a defect if a user would reasonably expect the rule (for example a required PO number, DEF-007) and as an observation if it is acceptable for a demo (for example the 6-character password policy, DEF-014).

## 4. Test data

| **Data** | **Value** |
| --- | --- |
| **New customer** | Email: firstname.lastname+&lt;timestamp&gt;@example.com; password: Password123; first name: Firstname; last name: Lastname |
| **Accounts** | Most cases use an account created in AUTH-REG-001. Cases that change an account use a dedicated one (email in AUTH-ACC-001, password in AUTH-ACC-003). AUTH-ACC-002 needs a second account, and AUTH-ACC-010 needs a second account with an order. |
| **Addresses** | Georgia, Other (Non US) (AUTH-ACC-006, checkout cases); United States, Alabama (AUTH-ACC-007, CART-TOT-004) |
| **Test cards** | Mastercard 5123450000000008; Visa 4508750015741019; Discover 6011003179988686; Amex 371881634498004; expiration date 01/2027; card code 123 |
| **Purchase order** | PO number: PO-000101 |
| **Discount codes** | AutomationDiscount2; PecentageTotal; PercentageShipping; FlatTotal |
| **Injection input** | SQL: ' OR '1'='1; XSS: &lt;script&gt;alert(1)&lt;/script&gt; |
| **Search terms** | See PROD-SRCH-001 to PROD-SRCH-003 |

## 5. Order of execution

| **Step** | **Modules** | **Why** |
| --- | --- | --- |
| 1 | Authentication & Authorization | Accounts created here are reused by later cases |
| 2 | Product catalog and details | Products are needed before the cart |
| 3 | Shopping cart | Cart contents are needed for checkout |
| 4 | Checkout | Creates the orders used by order and account cases (AUTH-ACC-010 is run after checkout) |
| 5 | End-to-end customer journeys | Combines all previous modules |
| 6 | Site-wide features | Independent of the other modules |
| 7 | Non-functional | Reuses the key functional cases (NF-001, NF-002) |

## 6. Exploratory sessions

| **Session** | **Item** | **Charter** | **Time box** |
| --- | --- | --- | --- |
| EXP-001 | 1.1.14 | Explore the registration form while reloading the page during form completion to find out what happens to the entered data | 15 minutes |
| EXP-002 | 1.1.15 | Explore the registration form with the connection interrupted during submission to find out how the application handles it | 15 minutes |

The defect in AUTH-REG-011 (DEF-002) was found while exploring the registration form and then kept as a repeatable test case.

## 7. Entry / exit and reporting

As in the Test Strategy. Results are recorded in the Status and Actual result columns of Testcases.xlsx, in the Status column of Checklist.xlsx (for checklist-only checks) and in Defects.xlsx (for defects). The results summary is in section 8.

## 8. Results summary

Results as of 23 Dec 2026. Checklist-only results come from Checklist.xlsx.

### Test case results

| **Module** | **Cases** | **Pass** | **Fail** |
| --- | --- | --- | --- |
| Authentication & Authorization | 29 | 25 | **4** |
| Product catalog and details | 20 | 18 | **2** |
| Shopping cart | 13 | 13 | 0 |
| Checkout | 17 | 15 | **2** |
| End-to-end customer journeys | 3 | 3 | 0 |
| Site-wide features | 1 | 1 | 0 |
| Non-functional | 7 | 6 | **1** |
| **Total** | **90** | **81** | **9** |

### Failed cases

| **Case** | **Title** | **Defect** |
| --- | --- | --- |
| AUTH-REG-009 | Register with XSS injection input | DEF-001 |
| AUTH-REG-011 | Register again after navigating back from the success page | DEF-002 |
| AUTH-LOG-007 | Recover password for an unregistered email | DEF-004 |
| AUTH-ACC-005 | Change password to the same password | DEF-003 |
| PROD-CAT-006 | Filter products by manufacturer | DEF-005 |
| PROD-SRCH-005 | Search with XSS injection input | DEF-001 |
| CHCK-BILL-005 | Add a new billing address with invalid ZIP/postal codes | DEF-006 |
| CHCK-PAY-006 | Pay with an empty or invalid purchase order number | DEF-007 |
| NF-005 | Run an automated accessibility scan | DEF-008 |

### Checklist-only and exploratory results

These are the checklist items that are not covered by a test case (checklist only, exploratory and not testable).

| **Status** | **Items** |
| --- | --- |
| Pass | 35 |
| Fail | 3 |
| Blocked | 1 |
| N/A | 3 |

### Defects

| **Group** | **Value** | **Count** |
| --- | --- | --- |
| **Type** | Defect | 12 |
|  | Observation | 4 |
|  | Enhancement | 1 |
| **Severity** | Minor | 10 |
|  | Trivial | 2 |
|  | Not applicable (observations and enhancement) | 5 |
| **Priority** | Medium | 8 |
|  | Low | 9 |

No critical or major defects and no High-priority defects were found. The main findings are script tags in input fields causing an internal error (DEF-001), the Forgot password form revealing registered emails (DEF-004) and accessibility issues on key pages (DEF-008). The full list is in Defects.xlsx.
