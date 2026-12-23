# Shopping cart

| ID | Title | Priority | Status |
| --- | --- | --- | --- |
| CART-CONT-001 | Check the empty cart state | Medium | Pass |
| CART-CONT-002 | Check that cart contents match the added products | High | Pass |
| CART-CONT-003 | Remove products from the cart | High | Pass |
| CART-CONT-004 | Update product quantity in the cart | Medium | Pass |
| CART-TOT-001 | Check subtotal and total calculation | High | Pass |
| CART-TOT-002 | Apply a valid discount code | Medium | Pass |
| CART-TOT-003 | Apply an invalid discount code | Medium | Pass |
| CART-TOT-004 | Estimate shipping | Medium | Pass |
| CART-NAV-001 | Keep cart contents after logout and login | Medium | Pass |
| CART-NAV-002 | Keep guest cart contents after registration | Medium | Pass |
| CART-NAV-003 | Keep guest cart contents after login | Medium | Pass |
| CART-NAV-004 | Proceed to checkout without accepting the terms of service | High | Pass |
| CART-NAV-005 | Proceed to checkout from the cart | High | Pass |

## CART-CONT-001: Check the empty cart state

| Field | Value |
| --- | --- |
| Feature | Cart contents and updates |
| Checklist ref | 3.1.1 |
| Priority | Medium |
| Test type | Functional |
| Positive / negative | Positive |
| Preconditions | Cart is empty |
| Test data | None |

**Steps**

1. Open the shopping cart

**Expected result:** Shopping cart is empty; "Your Shopping Cart is empty!" message is displayed; checkout, discount code and gift card options are not available

**Actual result:** As expected

**Status:** Pass

## CART-CONT-002: Check that cart contents match the added products

| Field | Value |
| --- | --- |
| Feature | Cart contents and updates |
| Checklist ref | 3.1.2 |
| Priority | High |
| Test type | Functional |
| Positive / negative | Positive |
| Preconditions | Cart is empty |
| Test data | None |

**Steps**

1. Add products to the cart
2. Open the shopping cart
3. Compare the cart contents with the added products (name, image, options, price, quantity)

**Expected result:** Shopping cart shows the same name, image, options, price and quantity as the added products

**Actual result:** As expected

**Status:** Pass

## CART-CONT-003: Remove products from the cart

| Field | Value |
| --- | --- |
| Feature | Cart contents and updates |
| Checklist ref | 3.1.3 |
| Priority | High |
| Test type | Functional |
| Positive / negative | Positive |
| Preconditions | Cart contains at least one product |
| Test data | None |

**Steps**

1. Open the shopping cart
2. Select a product to remove
3. Click "Update shopping cart"

**Expected result:** Product is removed from the cart

**Actual result:** As expected

**Status:** Pass

## CART-CONT-004: Update product quantity in the cart

| Field | Value |
| --- | --- |
| Feature | Cart contents and updates |
| Checklist ref | 3.1.4 |
| Priority | Medium |
| Test type | Validation |
| Positive / negative | Negative |
| Preconditions | Cart contains at least one product |
| Test data | Quantities (one per run): -1; 0; 1; 10000; 10001; abc |

**Steps**

1. Open the shopping cart
2. Enter a quantity for a product
3. Click "Update shopping cart"
4. Repeat for each quantity

**Expected result:** Quantities from 1 to 10000 are accepted; quantities below 1 remove the product from the cart; non-numeric characters are rejected

**Actual result:** As expected

**Status:** Pass

## CART-TOT-001: Check subtotal and total calculation

| Field | Value |
| --- | --- |
| Feature | Totals, promotions and shipping estimate |
| Checklist ref | 3.2.1 |
| Priority | High |
| Test type | Functional |
| Positive / negative | Positive |
| Preconditions | Cart is empty |
| Test data | None |

**Steps**

1. Add several products to the cart
2. Open the shopping cart
3. Calculate the expected subtotal and total by hand
4. Compare them with the displayed subtotal and total

**Expected result:** Subtotal is the sum of all product prices multiplied by their quantities; total is the subtotal plus shipping

**Actual result:** As expected

**Status:** Pass

## CART-TOT-002: Apply a valid discount code

| Field | Value |
| --- | --- |
| Feature | Totals, promotions and shipping estimate |
| Checklist ref | 3.2.2 |
| Priority | Medium |
| Test type | Functional |
| Positive / negative | Positive |
| Preconditions | Cart contains at least one product |
| Test data | Discount codes (one per run): AutomationDiscount2; PecentageTotal; PercentageShipping; FlatTotal |

**Steps**

1. Open the shopping cart
2. Enter a valid code in the discount code box
3. Click "Apply coupon"
4. Repeat for each code

**Expected result:** Code is accepted; coupon is applied and the total is recalculated; applying another coupon replaces the previous one

**Actual result:** As expected

**Status:** Pass

## CART-TOT-003: Apply an invalid discount code

| Field | Value |
| --- | --- |
| Feature | Totals, promotions and shipping estimate |
| Checklist ref | 3.2.2 |
| Priority | Medium |
| Test type | Validation |
| Positive / negative | Negative |
| Preconditions | Cart contains at least one product |
| Test data | Discount codes (one per run): (empty); abc; zzqqxx |

**Steps**

1. Open the shopping cart
2. Enter an invalid code in the discount code box
3. Click "Apply coupon"
4. Repeat for each code

**Expected result:** Code is not accepted; coupon is not applied; "The coupon code you entered couldn't be applied to your order" message is displayed

**Actual result:** As expected

**Status:** Pass

## CART-TOT-004: Estimate shipping

| Field | Value |
| --- | --- |
| Feature | Totals, promotions and shipping estimate |
| Checklist ref | 3.2.4 |
| Priority | Medium |
| Test type | Functional |
| Positive / negative | Positive |
| Preconditions | Cart contains at least one product |
| Test data | Country and state (one pair per run): Georgia, Other (Non US); United States, Alabama |

**Steps**

1. Open the shopping cart
2. In "Estimate shipping", select a country and a state/province
3. Click "Estimate shipping" and check the options and rates
4. Repeat for each pair

**Expected result:** Shipping options (Ground, Next Day Air, 2nd Day Air and In-Store Pickup) are displayed with their rates

**Actual result:** As expected

**Status:** Pass

## CART-NAV-001: Keep cart contents after logout and login

| Field | Value |
| --- | --- |
| Feature | Persistence and navigation |
| Checklist ref | 3.3.1 |
| Priority | Medium |
| Test type | Functional |
| Positive / negative | Positive |
| Preconditions | User is logged in; cart contains a product |
| Test data | None |

**Steps**

1. Log out
2. Log in again
3. Open the shopping cart and check its contents

**Expected result:** Cart contents are unchanged

**Actual result:** As expected

**Status:** Pass

## CART-NAV-002: Keep guest cart contents after registration

| Field | Value |
| --- | --- |
| Feature | Persistence and navigation |
| Checklist ref | 3.3.2 |
| Priority | Medium |
| Test type | Functional |
| Positive / negative | Positive |
| Preconditions | User is logged out; cart contains a product |
| Test data | New account: see AUTH-REG-001 |

**Steps**

1. Click "Register" in the header
2. Register a new account with valid data
3. Open the shopping cart and check its contents

**Expected result:** Cart contents are unchanged

**Actual result:** As expected

**Status:** Pass

## CART-NAV-003: Keep guest cart contents after login

| Field | Value |
| --- | --- |
| Feature | Persistence and navigation |
| Checklist ref | 3.3.2 |
| Priority | Medium |
| Test type | Functional |
| Positive / negative | Positive |
| Preconditions | User is logged out; cart contains a product; registered account exists (e.g., created in AUTH-REG-001) |
| Test data | Email: registered email; Password: Password123 |

**Steps**

1. Click "Log in" in the header
2. Log in with the registered account
3. Open the shopping cart and check its contents

**Expected result:** Cart contents are unchanged

**Actual result:** As expected

**Status:** Pass

## CART-NAV-004: Proceed to checkout without accepting the terms of service

| Field | Value |
| --- | --- |
| Feature | Persistence and navigation |
| Checklist ref | 3.3.4 |
| Priority | High |
| Test type | Functional |
| Positive / negative | Negative |
| Preconditions | Cart contains a product |
| Test data | None |

**Steps**

1. Open the shopping cart
2. Click "Checkout" without checking the terms of service

**Expected result:** Checkout is refused; a terms of service window displays "Please accept the terms of service before the next step."

**Actual result:** As expected

**Status:** Pass

## CART-NAV-005: Proceed to checkout from the cart

| Field | Value |
| --- | --- |
| Feature | Persistence and navigation |
| Checklist ref | 3.3.5 |
| Priority | High |
| Test type | Functional |
| Positive / negative | Positive |
| Preconditions | Cart contains a product |
| Test data | None |

**Steps**

1. Open the shopping cart
2. Check the terms of service
3. Click "Checkout"

**Expected result:** Checkout starts; user is navigated to the checkout page

**Actual result:** As expected

**Status:** Pass
