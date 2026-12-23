# Checkout

| ID | Title | Priority | Status |
| --- | --- | --- | --- |
| CHCK-BILL-001 | Select a saved billing address | Medium | Pass |
| CHCK-BILL-002 | Add a new billing address with valid data | High | Pass |
| CHCK-BILL-003 | Add a new billing address with mandatory fields only | Medium | Pass |
| CHCK-BILL-004 | Add a new billing address with empty mandatory fields | High | Pass |
| CHCK-BILL-005 | Add a new billing address with invalid ZIP/postal codes | Medium | Fail |
| CHCK-SHIP-001 | Select in-store pickup | Medium | Pass |
| CHCK-SHIP-002 | Select each shipping method | Medium | Pass |
| CHCK-PAY-001 | Select each payment method | Medium | Pass |
| CHCK-PAY-002 | Pay with valid credit card information | High | Pass |
| CHCK-PAY-003 | Pay with invalid credit card information | High | Pass |
| CHCK-PAY-004 | Pay with empty credit card fields | Medium | Pass |
| CHCK-PAY-005 | Pay with a valid purchase order number | Medium | Pass |
| CHCK-PAY-006 | Pay with an empty or invalid purchase order number | Medium | Fail |
| CHCK-PAY-007 | Continue with cash on delivery | Medium | Pass |
| CHCK-PAY-008 | Continue with check / money order | Medium | Pass |
| CHCK-ORD-001 | Place an order and check the results | High | Pass |
| CHCK-ORD-002 | Download the PDF invoice | Medium | Pass |

## CHCK-BILL-001: Select a saved billing address

| Field | Value |
| --- | --- |
| Feature | Billing address |
| Checklist ref | 4.2.1 |
| Priority | Medium |
| Test type | Functional |
| Positive / negative | Positive |
| Preconditions | User is logged in; cart contains a product; checkout is at the "Billing address" step; account has saved addresses |
| Test data | None |

**Steps**

1. Select a billing address from the listed addresses
2. Compare the selected address with the address in "My account" &gt; "Addresses"

**Expected result:** User can select a billing address from the address book; the selected address matches the one in the address book

**Actual result:** As expected

**Status:** Pass

## CHCK-BILL-002: Add a new billing address with valid data

| Field | Value |
| --- | --- |
| Feature | Billing address |
| Checklist ref | 4.2.2 |
| Priority | High |
| Test type | Functional |
| Positive / negative | Positive |
| Preconditions | User is logged in; cart contains a product; checkout is at the "Billing address" step |
| Test data | First name: firstname; Last name: lastname; Email: firstname.lastname@example.com; Company: company; Country: Georgia; State/province: Other (Non US); City: city; Address 1: address1; Address 2: address2; ZIP/postal code: zipcode; Phone number: 123456789; Fax number: 123456789 |

**Steps**

1. Select "New Address"
2. Fill in all fields
3. Click "Continue"

**Expected result:** Billing address is accepted; user is navigated to the next checkout step

**Actual result:** As expected

**Status:** Pass

## CHCK-BILL-003: Add a new billing address with mandatory fields only

| Field | Value |
| --- | --- |
| Feature | Billing address |
| Checklist ref | 4.2.3 |
| Priority | Medium |
| Test type | Functional |
| Positive / negative | Positive |
| Preconditions | User is logged in; cart contains a product; checkout is at the "Billing address" step |
| Test data | First name: firstname; Last name: lastname; Email: firstname.lastname@example.com; Country: Georgia; State/province: Other (Non US); City: city; Address 1: address1; ZIP/postal code: zipcode; Phone number: 123456789 |

**Steps**

1. Select "New Address"
2. Fill in the mandatory fields
3. Click "Continue"

**Expected result:** Billing address is accepted; user is navigated to the next checkout step

**Actual result:** As expected

**Status:** Pass

## CHCK-BILL-004: Add a new billing address with empty mandatory fields

| Field | Value |
| --- | --- |
| Feature | Billing address |
| Checklist ref | 4.2.4 |
| Priority | High |
| Test type | Validation |
| Positive / negative | Negative |
| Preconditions | User is logged in; cart contains a product; checkout is at the "Billing address" step |
| Test data | One mandatory field left empty per run (the rest valid); First name: firstname; Last name: lastname; Email: firstname.lastname@example.com; Country: Georgia; State/province: Other (Non US); City: city; Address 1: address1; ZIP/postal code: zipcode; Phone number: 123456789 |

**Steps**

1. Select "New Address"
2. Leave one mandatory field empty and fill in the rest
3. Click "Continue"
4. Repeat for each mandatory field

**Expected result:** Billing address is not accepted; empty field is highlighted; "First name is required.", "Last name is required.", "Email is required.", "Country is required.", "City is required", "Street address is required", "Zip / postal code is required" and "Phone is required" messages are displayed for the corresponding fields

**Actual result:** As expected

**Status:** Pass

## CHCK-BILL-005: Add a new billing address with invalid ZIP/postal codes

| Field | Value |
| --- | --- |
| Feature | Billing address |
| Checklist ref | 4.2.6 |
| Priority | Medium |
| Test type | Validation |
| Positive / negative | Negative |
| Preconditions | User is logged in; cart contains a product; checkout is at the "Billing address" step |
| Test data | First name: firstname; Last name: lastname; Email: firstname.lastname@example.com; Country: Georgia; State/province: Other (Non US); City: city; Address 1: address1; ZIP/postal codes (one per run): a, 1, !@#; Phone number: 123456789 |

**Steps**

1. Select "New Address"
2. Fill in the mandatory fields, using an invalid ZIP/postal code
3. Click "Continue"
4. Repeat for each ZIP/postal code

**Expected result:** Billing address is not accepted; a validation message is displayed

**Actual result:** Billing address is accepted with any ZIP/postal code

**Status:** Fail · **Defect:** [DEF-006](../defects.md#def-006)

## CHCK-SHIP-001: Select in-store pickup

| Field | Value |
| --- | --- |
| Feature | Shipping address |
| Checklist ref | 4.3.3 |
| Priority | Medium |
| Test type | Functional |
| Positive / negative | Positive |
| Preconditions | User is logged in; cart contains a product; checkout is at the "Shipping address" step |
| Test data | None |

**Steps**

1. Check "In-Store Pickup"
2. Click "Continue"

**Expected result:** In-store pickup is selected; the shipping method step is skipped; user is navigated to the next checkout step

**Actual result:** As expected

**Status:** Pass

## CHCK-SHIP-002: Select each shipping method

| Field | Value |
| --- | --- |
| Feature | Shipping method |
| Checklist ref | 4.4.1 |
| Priority | Medium |
| Test type | Functional |
| Positive / negative | Positive |
| Preconditions | User is logged in; cart contains a product; checkout is at the "Shipping method" step |
| Test data | Shipping methods (one per run): Ground; Next Day Air; 2nd Day Air |

**Steps**

1. Select a shipping method
2. Click "Continue"
3. Repeat for each shipping method

**Expected result:** Shipping method is selected; its cost is added to the order total; user is navigated to the next checkout step

**Actual result:** As expected

**Status:** Pass

## CHCK-PAY-001: Select each payment method

| Field | Value |
| --- | --- |
| Feature | Payment method |
| Checklist ref | 4.5.1 |
| Priority | Medium |
| Test type | Functional |
| Positive / negative | Positive |
| Preconditions | User is logged in; cart contains a product; checkout is at the "Payment method" step |
| Test data | Payment methods (one per run): Cash on Delivery; Check / Money Order; Credit Card; Purchase Order |

**Steps**

1. Select a payment method
2. Click "Continue"
3. Repeat for each payment method

**Expected result:** Payment method is selected; any fee of the method is added to the order total; user is navigated to the payment information step of the selected method

**Actual result:** As expected

**Status:** Pass

## CHCK-PAY-002: Pay with valid credit card information

| Field | Value |
| --- | --- |
| Feature | Payment information |
| Checklist ref | 4.6.1 |
| Priority | High |
| Test type | Functional |
| Positive / negative | Positive |
| Preconditions | User is logged in; cart contains a product; checkout is at the "Payment information" step; credit card is selected as the payment method |
| Test data | Card types and numbers (one per run): Mastercard 5123450000000008; Visa 4508750015741019; Discover 6011003179988686; Amex 371881634498004; Cardholder name: name; Expiration date: 01/2027; Card code: 123 |

**Steps**

1. Select the card type
2. Enter cardholder name, card number, expiration date and card code
3. Click "Continue"
4. Repeat for each card

**Expected result:** Payment information is accepted; user is navigated to the order confirmation step

**Actual result:** As expected

**Status:** Pass

## CHCK-PAY-003: Pay with invalid credit card information

| Field | Value |
| --- | --- |
| Feature | Payment information |
| Checklist ref | 4.6.2 |
| Priority | High |
| Test type | Validation |
| Positive / negative | Negative |
| Preconditions | User is logged in; cart contains a product; checkout is at the "Payment information" step; credit card is selected as the payment method |
| Test data | Card numbers (one per run): 4508750015741018 (one digit changed); 450875001574 (too short); abcd1234abcd1234 (letters); valid card number with expiration date 01/2026 (in the past); card codes: 12; 12345; abc |

**Steps**

1. Select the card type
2. Enter cardholder name, card number, expiration date and card code, using one invalid value
3. Click "Continue"
4. Repeat for each invalid value

**Expected result:** Payment information is not accepted; a validation message is displayed for each invalid value

**Actual result:** As expected

**Status:** Pass

## CHCK-PAY-004: Pay with empty credit card fields

| Field | Value |
| --- | --- |
| Feature | Payment information |
| Checklist ref | 4.6.3 |
| Priority | Medium |
| Test type | Validation |
| Positive / negative | Negative |
| Preconditions | User is logged in; cart contains a product; checkout is at the "Payment information" step; credit card is selected as the payment method |
| Test data | One field left empty per run (the rest valid); Card type: Visa; Cardholder name: name; Card number: 4508750015741019; Expiration date: 01/2027; Card code: 123 |

**Steps**

1. Leave one field empty and fill in the rest
2. Click "Continue"
3. Repeat for each field

**Expected result:** Payment information is not accepted; "Enter cardholder name", "Wrong card number" and "Wrong card code" messages are displayed for the corresponding fields

**Actual result:** As expected

**Status:** Pass

## CHCK-PAY-005: Pay with a valid purchase order number

| Field | Value |
| --- | --- |
| Feature | Payment information |
| Checklist ref | 4.6.4 |
| Priority | Medium |
| Test type | Functional |
| Positive / negative | Positive |
| Preconditions | User is logged in; cart contains a product; checkout is at the "Payment information" step; purchase order is selected as the payment method |
| Test data | PO number: PO-000101 |

**Steps**

1. Enter the PO number
2. Click "Continue"

**Expected result:** Payment information is accepted; user is navigated to the order confirmation step

**Actual result:** As expected

**Status:** Pass

## CHCK-PAY-006: Pay with an empty or invalid purchase order number

| Field | Value |
| --- | --- |
| Feature | Payment information |
| Checklist ref | 4.6.5 |
| Priority | Medium |
| Test type | Validation |
| Positive / negative | Negative |
| Preconditions | User is logged in; cart contains a product; checkout is at the "Payment information" step; purchase order is selected as the payment method |
| Test data | PO numbers (one per run): (empty); abc123! |

**Steps**

1. Enter the PO number
2. Click "Continue"
3. Repeat for each PO number

**Expected result:** An empty PO number is not accepted and a validation message is displayed

**Actual result:** Payment information is accepted for both values; the field does not validate PO numbers

**Status:** Fail · **Defect:** [DEF-007](../defects.md#def-007)

## CHCK-PAY-007: Continue with cash on delivery

| Field | Value |
| --- | --- |
| Feature | Payment information |
| Checklist ref | 4.6.6 |
| Priority | Medium |
| Test type | Functional |
| Positive / negative | Positive |
| Preconditions | User is logged in; cart contains a product; checkout is at the "Payment information" step; cash on delivery is selected as the payment method |
| Test data | None |

**Steps**

1. Click "Continue"

**Expected result:** "You will pay by COD" message is displayed; user is navigated to the order confirmation step

**Actual result:** As expected

**Status:** Pass

## CHCK-PAY-008: Continue with check / money order

| Field | Value |
| --- | --- |
| Feature | Payment information |
| Checklist ref | 4.6.6 |
| Priority | Medium |
| Test type | Functional |
| Positive / negative | Positive |
| Preconditions | User is logged in; cart contains a product; checkout is at the "Payment information" step; check / money order is selected as the payment method |
| Test data | None |

**Steps**

1. Click "Continue"

**Expected result:** Recipient information for the check or money order is displayed; user is navigated to the order confirmation step

**Actual result:** As expected

**Status:** Pass

## CHCK-ORD-001: Place an order and check the results

| Field | Value |
| --- | --- |
| Feature | Order confirmation and completion |
| Checklist ref | 4.7.1 |
| Priority | High |
| Test type | Functional |
| Positive / negative | Positive |
| Preconditions | User is logged in; cart contains a product; checkout is at the "Confirm order" step (billing address, shipping and payment are completed) |
| Test data | None |

**Steps**

1. Compare the order confirmation details with the entered information
2. Click "Confirm"
3. Check the order completion page
4. Open the shopping cart
5. Open "My account" &gt; "Orders" and click "Details" on the order

**Expected result:** Confirmation page shows the entered billing address, shipping address, payment method and shipping method, the cart products and correct totals; order is placed and "Thank you. Your order has been successfully processed!" message is displayed; the cart is empty; the order appears in the order list and its details match the confirmation

**Actual result:** As expected

**Status:** Pass

## CHCK-ORD-002: Download the PDF invoice

| Field | Value |
| --- | --- |
| Feature | Order confirmation and completion |
| Checklist ref | 4.7.6 |
| Priority | Medium |
| Test type | Functional |
| Positive / negative | Positive |
| Preconditions | An order has been placed (e.g., in CHCK-ORD-001) |
| Test data | None |

**Steps**

1. Click the account email in the header
2. Click "Orders" in the "My account" menu
3. Click "Details"
4. Click "PDF Invoice" and download the PDF
5. Check the displayed information

**Expected result:** Invoice PDF displays the order information; billing address, shipping address, payment method and shipping method match the entered data; products match the purchased products; totals are correct; order number, website link and date are displayed

**Actual result:** As expected

**Status:** Pass
