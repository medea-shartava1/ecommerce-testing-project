# Checklist

## Authentication & Authorization

| ID | Area | Checklist item | Priority | Coverage | Test case ID | Status | Defect ID |
| --- | --- | --- | --- | --- | --- | --- | --- |
| 1.1.1 | Registration | Verify registration with valid data creates an account (success page, logged-in state) | High | Test case | AUTH-REG-001 | See test case |  |
| 1.1.2 | Registration | Verify registration with mandatory fields only (gender is optional) | Medium | Test case | AUTH-REG-002 | See test case |  |
| 1.1.3 | Registration | Verify each mandatory field is enforced (submit with each one empty) | High | Test case | AUTH-REG-003 | See test case |  |
| 1.1.4 | Registration | Verify email format validation | High | Test case | AUTH-REG-004 | See test case |  |
| 1.1.5 | Registration | Verify password requirements (minimum length and boundary values) | Medium | Test case | AUTH-REG-005 | See test case |  |
| 1.1.6 | Registration | Verify registration is rejected for an already registered email | High | Test case | AUTH-REG-006 | See test case |  |
| 1.1.7 | Registration | Verify registration is rejected when password and confirmation do not match | High | Test case | AUTH-REG-007 | See test case |  |
| 1.1.8 | Registration | Verify injection input is handled safely (SQL, XSS) | Medium | Test case | AUTH-REG-008, AUTH-REG-009 | See test case |  |
| 1.1.9 | Registration | Verify password fields are masked and not exposed in the URL | Medium | Test case | AUTH-REG-010 | See test case |  |
| 1.1.10 | Registration | Verify leading and trailing whitespace handling (names, email) | Low | Checklist only |  | Fail | DEF-010 |
| 1.1.11 | Registration | Verify email case sensitivity (e.g., duplicate email in a different case) | Low | Checklist only |  | Pass |  |
| 1.1.12 | Registration | Verify special character and emoji handling in name fields | Low | Checklist only |  | Pass |  |
| 1.1.13 | Registration | Verify maximum input length and excessive input | Low | Checklist only |  | Fail | DEF-011 |
| 1.1.14 | Registration | Verify behavior when the page is reloaded during form completion | Low | Exploratory |  | Pass |  |
| 1.1.15 | Registration | Verify behavior when the connection is interrupted during submission | Low | Exploratory |  | Pass |  |
| 1.1.16 | Registration | Verify behavior when navigating back from the success page and registering again | Medium | Test case | AUTH-REG-011 | See test case |  |
| 1.2.1 | Login | Verify login with valid email and password | High | Test case | AUTH-LOG-001 | See test case |  |
| 1.2.2 | Login | Verify login with valid email and wrong password | High | Test case | AUTH-LOG-002 | See test case |  |
| 1.2.3 | Login | Verify login with unregistered email (same message as for a wrong password) | High | Test case | AUTH-LOG-003 | See test case |  |
| 1.2.4 | Login | Verify login with empty email and password | Medium | Test case | AUTH-LOG-004 | See test case |  |
| 1.2.5 | Login | Verify logout ends the session (back button and reload do not restore it) | High | Test case | AUTH-LOG-005 | See test case |  |
| 1.2.6 | Login | Verify injection input is handled safely (SQL, XSS) | Medium | Checklist only |  | Pass |  |
| 1.2.7 | Login | Verify password is masked and not exposed in the URL | Medium | Checklist only |  | Pass |  |
| 1.2.8 | Login | Verify Forgot password with known and unknown emails | Medium | Test case | AUTH-LOG-006, AUTH-LOG-007 | See test case |  |
| 1.2.9 | Login | Verify Remember me session persistence | Medium | Test case | AUTH-LOG-008 | See test case |  |
| 1.2.10 | Login | Verify direct URL access to Register and Login pages while logged in | Low | Checklist only |  | Pass |  |
| 1.3.1 | Account management | Verify customer information can be edited with valid data | Medium | Test case | AUTH-ACC-001 | See test case |  |
| 1.3.2 | Account management | Verify changing email to an already registered one is rejected | High | Test case | AUTH-ACC-002 | See test case |  |
| 1.3.3 | Account management | Verify edited fields are validated (empty mandatory fields, invalid email, excessive input) | Medium | Checklist only |  | Pass |  |
| 1.3.4 | Account management | Verify password can be changed with valid data (new password works, old password is rejected) | High | Test case | AUTH-ACC-003 | See test case |  |
| 1.3.5 | Account management | Verify password change is rejected with a wrong old password | High | Test case | AUTH-ACC-004 | See test case |  |
| 1.3.6 | Account management | Verify password change with identical old and new password | Low | Test case | AUTH-ACC-005 | See test case |  |
| 1.3.7 | Account management | Verify new password requirements on change (minimum length, confirmation mismatch, empty fields) | Medium | Checklist only |  | Pass |  |
| 1.3.8 | Account management | Verify password fields are masked on the change password form | Low | Checklist only |  | Pass |  |
| 1.3.9 | Account management | Verify addresses can be added, edited and deleted | Medium | Test case | AUTH-ACC-006, AUTH-ACC-007, AUTH-ACC-008 | See test case |  |
| 1.3.10 | Account management | Verify downloadable products appear after ordering a digital item and can be downloaded | Low | Checklist only |  | Blocked |  |
| 1.3.11 | Account management | Verify back in stock subscription (subscribe, unsubscribe) | Low | Not testable |  | N/A |  |
| 1.3.12 | Account management | Verify reward points (earned on orders, redeemed at checkout) | Low | Not testable |  | N/A |  |
| 1.3.13 | Account management | Verify direct URL access to account pages while logged out is denied | High | Test case | AUTH-ACC-009 | See test case |  |
| 1.3.14 | Account management | Verify a customer cannot open another customer's order or address by changing the ID in the URL | High | Test case | AUTH-ACC-010 | See test case |  |

## Product catalog and details

| ID | Area | Checklist item | Priority | Coverage | Test case ID | Status | Defect ID |
| --- | --- | --- | --- | --- | --- | --- | --- |
| 2.1.1 | Product catalog | Verify catalog correctly displays featured products with name, image, rating, price and Add to cart button | High | Test case | PROD-CAT-001 | See test case |  |
| 2.1.2 | Product catalog | Verify clicking a product opens its details page (sample several products) | High | Test case | PROD-CAT-002 | See test case |  |
| 2.1.3 | Product catalog | Verify adding a product to the cart from the catalog (once, multiple times) | High | Test case | PROD-CAT-003 | See test case |  |
| 2.1.4 | Product catalog | Verify filtering by category | Medium | Test case | PROD-CAT-004 | See test case |  |
| 2.1.5 | Product catalog | Verify filtering by tag | Medium | Test case | PROD-CAT-005 | See test case |  |
| 2.1.6 | Product catalog | Verify filtering by manufacturer | Medium | Test case | PROD-CAT-006 | See test case |  |
| 2.1.7 | Product catalog | Verify filtering by price range | Low | Checklist only |  | Pass |  |
| 2.1.8 | Product catalog | Verify sorting options (name, price, newest) | Low | Checklist only |  | Pass |  |
| 2.1.9 | Product catalog | Verify products per page and pagination | Low | Checklist only |  | Pass |  |
| 2.1.10 | Product catalog | Verify grid and list view | Low | Checklist only |  | Pass |  |
| 2.1.11 | Product catalog | Verify recently viewed products | Low | Checklist only |  | Pass |  |
| 2.2.1 | Search | Verify search returns matching products only | High | Test case | PROD-SRCH-001 | See test case |  |
| 2.2.2 | Search | Verify search with no matches shows a no-results message | Medium | Test case | PROD-SRCH-002 | See test case |  |
| 2.2.3 | Search | Verify search input validation (empty, whitespace, injection characters, case sensitivity) | Medium | Test case | PROD-SRCH-003, PROD-SRCH-004, PROD-SRCH-005 | See test case |  |
| 2.2.4 | Search | Verify advanced search (category, manufacturer, price range, search in descriptions) | Low | Checklist only |  | Pass |  |
| 2.2.5 | Search | Verify search suggestions while typing | Low | Checklist only |  | Pass |  |
| 2.3.1 | Product details | Verify product detail page shows full product information | High | Test case | PROD-DET-001 | See test case |  |
| 2.3.2 | Product details | Verify adding to cart with a valid quantity | High | Test case | PROD-DET-002 | See test case |  |
| 2.3.3 | Product details | Verify quantity input validation (negative, zero, minimum-1, maximum+1, very large, non-numeric) | Medium | Test case | PROD-DET-003 | See test case |  |
| 2.3.4 | Product details | Verify product options update price and cart contents (configurable products) | Medium | Test case | PROD-DET-004 | See test case |  |
| 2.3.5 | Product details | Verify adding a product to the wishlist | Medium | Test case | PROD-DET-005 | See test case |  |
| 2.3.6 | Product details | Verify adding a product to the compare list | Low | Checklist only |  | Pass |  |
| 2.3.7 | Product details | Verify Email a friend (valid and invalid emails) | Low | Checklist only |  | Pass |  |
| 2.3.8 | Product details | Verify adding a product review (valid, empty fields, rating) | Medium | Test case | PROD-DET-006 | See test case |  |
| 2.4.1 | Wishlist and compare list | Verify wishlist page (update quantity, remove items, add to cart) | Medium | Test case | PROD-WISH-001, PROD-WISH-002, PROD-WISH-003 | See test case |  |
| 2.4.2 | Wishlist and compare list | Verify wishlist persistence after logout and login | Low | Checklist only |  | Pass |  |
| 2.4.3 | Wishlist and compare list | Verify compare list shows product attributes side by side and allows removal | Low | Checklist only |  | Pass |  |
| 2.4.4 | Wishlist and compare list | Verify compare list behavior at its item limit | Low | Checklist only |  | Pass |  |

## Shopping cart

| ID | Area | Checklist item | Priority | Coverage | Test case ID | Status | Defect ID |
| --- | --- | --- | --- | --- | --- | --- | --- |
| 3.1.1 | Cart contents and updates | Verify empty cart state (message, no checkout) | Medium | Test case | CART-CONT-001 | See test case |  |
| 3.1.2 | Cart contents and updates | Verify cart contents match the added products (name, options, price, quantity) | High | Test case | CART-CONT-002 | See test case |  |
| 3.1.3 | Cart contents and updates | Verify cart updates (remove items) | High | Test case | CART-CONT-003 | See test case |  |
| 3.1.4 | Cart contents and updates | Verify quantity update (valid, zero, negative, non-numeric, very large) | Medium | Test case | CART-CONT-004 | See test case |  |
| 3.2.1 | Totals, promotions and shipping estimate | Verify subtotal and total calculations (several products and quantities) | High | Test case | CART-TOT-001 | See test case |  |
| 3.2.2 | Totals, promotions and shipping estimate | Verify discount coupon (valid, invalid, empty) | Medium | Test case | CART-TOT-002, CART-TOT-003 | See test case |  |
| 3.2.3 | Totals, promotions and shipping estimate | Verify gift card code (valid, invalid, empty) | Low | Not testable |  | N/A |  |
| 3.2.4 | Totals, promotions and shipping estimate | Verify estimate shipping (country, state, ZIP) | Medium | Test case | CART-TOT-004 | See test case |  |
| 3.3.1 | Persistence and navigation | Verify cart contents persist after logout and login | Medium | Test case | CART-NAV-001 | See test case |  |
| 3.3.2 | Persistence and navigation | Verify guest cart contents persist after login or registration | Medium | Test case | CART-NAV-002, CART-NAV-003 | See test case |  |
| 3.3.3 | Persistence and navigation | Verify Continue shopping returns to the catalog | Low | Checklist only |  | Pass |  |
| 3.3.4 | Persistence and navigation | Verify terms of service must be accepted before checkout | High | Test case | CART-NAV-004 | See test case |  |
| 3.3.5 | Persistence and navigation | Verify Checkout starts the checkout process | High | Test case | CART-NAV-005 | See test case |  |
| 3.3.6 | Persistence and navigation | Verify direct URL access to checkout with an empty cart | Low | Checklist only |  | Pass |  |

## Checkout

| ID | Area | Checklist item | Priority | Coverage | Test case ID | Status | Defect ID |
| --- | --- | --- | --- | --- | --- | --- | --- |
| 4.1.1 | Checkout flow | Verify guest checkout (as a guest through to a placed order) | High | Test case | E2E-003 | See test case |  |
| 4.1.2 | Checkout flow | Verify login and register options at the start of checkout | Medium | Test case | E2E-001 | See test case |  |
| 4.1.3 | Checkout flow | Verify going back to previous checkout steps keeps the entered data | Low | Checklist only |  | Pass |  |
| 4.2.1 | Billing address | Verify saved billing addresses match account information | Medium | Test case | CHCK-BILL-001 | See test case |  |
| 4.2.2 | Billing address | Verify new billing address with valid data | High | Test case | CHCK-BILL-002 | See test case |  |
| 4.2.3 | Billing address | Verify billing address with mandatory fields only (company, address 2 and fax number are optional) | Medium | Test case | CHCK-BILL-003 | See test case |  |
| 4.2.4 | Billing address | Verify each mandatory field is enforced (submit with each one empty) | High | Test case | CHCK-BILL-004 | See test case |  |
| 4.2.5 | Billing address | Verify email format validation | Medium | Checklist only |  | Pass |  |
| 4.2.6 | Billing address | Verify ZIP/postal code validation | Medium | Test case | CHCK-BILL-005 | See test case |  |
| 4.2.7 | Billing address | Verify phone number validation | Low | Checklist only |  | Fail | DEF-006 |
| 4.3.1 | Shipping address | Verify saved shipping addresses match account information | Medium | Checklist only |  | Pass |  |
| 4.3.2 | Shipping address | Verify adding a new shipping address (valid data, mandatory fields enforced) | Medium | Checklist only |  | Pass |  |
| 4.3.3 | Shipping address | Verify In-store pickup (checked skips the shipping method, unchecked shows it) | Medium | Test case | CHCK-SHIP-001 | See test case |  |
| 4.4.1 | Shipping method | Verify each shipping option can be selected and its cost is added to the order total | Medium | Test case | CHCK-SHIP-002 | See test case |  |
| 4.4.2 | Shipping method | Verify default selection and selection after going back | Low | Checklist only |  | Pass |  |
| 4.5.1 | Payment method | Verify each payment method shows its matching payment information | Medium | Test case | CHCK-PAY-001 | See test case |  |
| 4.5.2 | Payment method | Verify payment method fees are added to the order total | Low | Test case | CHCK-PAY-001 | See test case |  |
| 4.6.1 | Payment information | Verify valid credit card information is accepted | High | Test case | CHCK-PAY-002 | See test case |  |
| 4.6.2 | Payment information | Verify invalid credit card information is handled (number, expiry date, card code) | High | Test case | CHCK-PAY-003 | See test case |  |
| 4.6.3 | Payment information | Verify empty credit card fields are rejected | Medium | Test case | CHCK-PAY-004 | See test case |  |
| 4.6.4 | Payment information | Verify purchase order with a valid number is accepted | Medium | Test case | CHCK-PAY-005 | See test case |  |
| 4.6.5 | Payment information | Verify purchase order with an empty or invalid number is rejected | Medium | Test case | CHCK-PAY-006 | See test case |  |
| 4.6.6 | Payment information | Verify an order can be completed with cash on delivery and with check/money order | Medium | Test case | CHCK-PAY-007, CHCK-PAY-008 | See test case |  |
| 4.7.1 | Order confirmation and completion | Verify entered data matches the confirmation page (addresses, items, shipping, payment method, totals) | High | Test case | CHCK-ORD-001 | See test case |  |
| 4.7.2 | Order confirmation and completion | Verify order is placed successfully (success message, order number) | High | Test case | CHCK-ORD-001 | See test case |  |
| 4.7.3 | Order confirmation and completion | Verify cart is emptied after a successful order | Medium | Test case | CHCK-ORD-001 | See test case |  |
| 4.7.4 | Order confirmation and completion | Verify order details page matches the order (items, prices, addresses, status) | Medium | Test case | CHCK-ORD-001 | See test case |  |
| 4.7.5 | Order confirmation and completion | Verify order appears in order history | Medium | Test case | CHCK-ORD-001 | See test case |  |
| 4.7.6 | Order confirmation and completion | Verify PDF invoice content matches the order | Medium | Test case | CHCK-ORD-002 | See test case |  |
| 4.7.7 | Order confirmation and completion | Verify printable order information | Low | Checklist only |  | Pass |  |
| 4.7.8 | Order confirmation and completion | Verify re-order from order details | Low | Checklist only |  | Pass |  |

## End-to-end customer journeys

| ID | Area | Checklist item | Priority | Coverage | Test case ID | Status | Defect ID |
| --- | --- | --- | --- | --- | --- | --- | --- |
| 5.1.1 | Journeys | Verify new customer journey: register at checkout, place order, download invoice | High | Test case | E2E-001 | See test case |  |
| 5.1.2 | Journeys | Verify returning customer journey: log in, search, place order, write a review | High | Test case | E2E-002 | See test case |  |
| 5.1.3 | Journeys | Verify guest browsing journey: filter, compare, edit cart, place order as a guest | Medium | Test case | E2E-003 | See test case |  |

## Site-wide features

| ID | Area | Checklist item | Priority | Coverage | Test case ID | Status | Defect ID |
| --- | --- | --- | --- | --- | --- | --- | --- |
| 6.1.1 | Navigation and general | Verify main menu and submenu links open the correct pages | Medium | Test case | SWF-001 | See test case |  |
| 6.1.2 | Navigation and general | Verify breadcrumbs show the correct path and their links work | Low | Checklist only |  | Pass |  |
| 6.1.3 | Navigation and general | Verify footer links open the correct pages | Low | Checklist only |  | Pass |  |
| 6.1.4 | Navigation and general | Verify header cart and wishlist counters update correctly | Medium | Test case | PROD-CAT-003, PROD-DET-005 | See test case |  |
| 6.1.5 | Navigation and general | Verify newsletter subscription (valid, invalid, empty email) | Low | Checklist only |  | Pass |  |

## Non-functional

| ID | Area | Checklist item | Priority | Coverage | Test case ID | Status | Defect ID |
| --- | --- | --- | --- | --- | --- | --- | --- |
| 7.1.1 | Compatibility | Verify key pages and journeys in Chrome, Firefox, Edge and Safari (smoke) | High | Test case | NF-001 | See test case |  |
| 7.1.2 | Compatibility | Verify layout and key journeys at mobile and tablet viewports | Medium | Test case | NF-003 | See test case |  |
| 7.1.3 | Compatibility | Verify key pages and journeys on real mobile devices (iOS, Android) | Medium | Test case | NF-002 | See test case |  |
| 7.2.1 | Accessibility | Verify keyboard-only use of key journeys (focus order, visible focus, operable controls) | Medium | Test case | NF-004 | See test case |  |
| 7.2.2 | Accessibility | Verify key pages have no critical issues in an automated accessibility scan | Medium | Test case | NF-005 | See test case |  |
| 7.3.1 | Performance | Verify page load time of key pages (observation only, no load testing) | Low | Test case | NF-006 | See test case |  |
| 7.4.1 | Basic security | Verify the site is served over HTTPS (valid certificate, no mixed content) | Medium | Test case | NF-007 | See test case |  |
| 7.4.2 | Basic security | Verify error pages do not expose technical details | Medium | Checklist only |  | Pass |  |
