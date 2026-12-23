# End-to-end customer journeys

| ID | Title | Priority | Status |
| --- | --- | --- | --- |
| E2E-001 | Place an order as a new customer | High | Pass |
| E2E-002 | Place an order as a returning customer | High | Pass |
| E2E-003 | Place an order as a guest | Medium | Pass |

## E2E-001: Place an order as a new customer

| Field | Value |
| --- | --- |
| Feature | Journeys |
| Checklist ref | 5.1.1 |
| Priority | High |
| Test type | End-to-end |
| Positive / negative | Positive |
| Preconditions | User is logged out; cart is empty |
| Test data | New account: see AUTH-REG-001; checkout details: see CHCK-BILL-002; test card: see CHCK-PAY-002 |

**Steps**

1. Add products to the cart as a guest
2. Open the shopping cart, check the terms of service and click "Checkout"
3. Click "Register" and register a new account
4. Return to the shopping cart and proceed to checkout
5. Enter the required information, pay with a test card and place the order
6. Download the invoice

**Expected result:** Account is created; order is placed successfully; invoice is downloaded

**Actual result:** As expected

**Status:** Pass

## E2E-002: Place an order as a returning customer

| Field | Value |
| --- | --- |
| Feature | Journeys |
| Checklist ref | 5.1.2 |
| Priority | High |
| Test type | End-to-end |
| Positive / negative | Positive |
| Preconditions | User is logged out; registered account exists; cart is empty |
| Test data | Registered account: see AUTH-REG-001; checkout details: see CHCK-BILL-002; test card: see CHCK-PAY-002 |

**Steps**

1. Click "Log in" in the header and log in
2. Search for "laptop" and add the displayed product to the cart
3. Proceed to checkout and place the order
4. Write a review for the product

**Expected result:** User is logged in; order is placed successfully; review is posted

**Actual result:** As expected

**Status:** Pass

## E2E-003: Place an order as a guest

| Field | Value |
| --- | --- |
| Feature | Journeys |
| Checklist ref | 5.1.3 |
| Priority | Medium |
| Test type | End-to-end |
| Positive / negative | Positive |
| Preconditions | User is logged out; cart is empty |
| Test data | Checkout details: see CHCK-BILL-002; test card: see CHCK-PAY-002 |

**Steps**

1. Add products to the cart as a guest
2. Open the shopping cart, check the terms of service and click "Checkout"
3. Click "Checkout as Guest"
4. Enter the required information, pay with a test card and place the order
5. Click "Print"

**Expected result:** Order is placed successfully; order details are printable

**Actual result:** As expected

**Status:** Pass
