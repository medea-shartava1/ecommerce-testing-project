# Non-functional

| ID | Title | Priority | Status |
| --- | --- | --- | --- |
| NF-001 | Cross-browser smoke test | High | Pass |
| NF-002 | Cross-device smoke test | Medium | Pass |
| NF-003 | Check mobile and tablet viewports | Medium | Pass |
| NF-004 | Use key journeys with the keyboard only | Medium | Pass |
| NF-005 | Run an automated accessibility scan | Medium | Fail |
| NF-006 | Check page load time | Low | Pass |
| NF-007 | Check that the site is served over HTTPS | Medium | Pass |

## NF-001: Cross-browser smoke test

| Field | Value |
| --- | --- |
| Feature | Compatibility |
| Checklist ref | 7.1.1 |
| Priority | High |
| Test type | Compatibility |
| Positive / negative | N/A |
| Preconditions | Latest Chrome, Firefox, Edge and Safari (BrowserStack) |
| Test data | None |

**Steps**

1. In each browser, run AUTH-REG-001, AUTH-LOG-001, PROD-CAT-001, PROD-CAT-003, CART-CONT-002, CART-NAV-005, CHCK-ORD-001, E2E-001, E2E-002 and E2E-003

**Expected result:** Behavior is the same in every browser; there are no layout problems

**Actual result:** As expected

**Status:** Pass

## NF-002: Cross-device smoke test

| Field | Value |
| --- | --- |
| Feature | Compatibility |
| Checklist ref | 7.1.3 |
| Priority | Medium |
| Test type | Compatibility |
| Positive / negative | N/A |
| Preconditions | iOS, Android, Windows and Mac devices (BrowserStack) |
| Test data | None |

**Steps**

1. On each device, run AUTH-REG-001, AUTH-LOG-001, PROD-CAT-001, PROD-CAT-003, CART-CONT-002, CART-NAV-005, CHCK-ORD-001, E2E-001, E2E-002 and E2E-003

**Expected result:** Behavior is the same on every device; there are no layout problems

**Actual result:** As expected

**Status:** Pass

## NF-003: Check mobile and tablet viewports

| Field | Value |
| --- | --- |
| Feature | Compatibility |
| Checklist ref | 7.1.2 |
| Priority | Medium |
| Test type | Compatibility |
| Positive / negative | N/A |
| Preconditions | Chrome DevTools device mode |
| Test data | None |

**Steps**

1. Open the home, registration, cart and checkout pages at mobile and tablet viewports
2. Run the core customer journeys

**Expected result:** Navigation collapses into a vertical menu; there is no horizontal scrolling; buttons are large enough to tap

**Actual result:** As expected

**Status:** Pass

## NF-004: Use key journeys with the keyboard only

| Field | Value |
| --- | --- |
| Feature | Accessibility |
| Checklist ref | 7.2.1 |
| Priority | Medium |
| Test type | Accessibility |
| Positive / negative | N/A |
| Preconditions | None |
| Test data | None |

**Steps**

1. Use only Tab, Shift+Tab and Enter to fill in and submit forms

**Expected result:** Every field and button is reachable in a logical order with a visible focus indicator

**Actual result:** As expected

**Status:** Pass

## NF-005: Run an automated accessibility scan

| Field | Value |
| --- | --- |
| Feature | Accessibility |
| Checklist ref | 7.2.2 |
| Priority | Medium |
| Test type | Accessibility |
| Positive / negative | N/A |
| Preconditions | Lighthouse |
| Test data | Pages: home; product details; login; checkout |

**Steps**

1. Run the scan on each page

**Expected result:** No critical WCAG 2.1 AA violations; the score and the issues are recorded

**Actual result:** Home: images without \[alt\] attributes; form elements without associated labels; links without a discernible name; &lt;html&gt; element without a \[lang\] attribute; touch targets without sufficient size or spacing; document without a main landmark.<br>Login: form elements without associated labels; &lt;html&gt; element without a \[lang\] attribute; touch targets without sufficient size or spacing; document without a main landmark.<br>Product details: form elements without associated labels; &lt;html&gt; element without a \[lang\] attribute; touch targets without sufficient size or spacing; document without a main landmark.<br>Checkout: form elements without associated labels; background and foreground colors without a sufficient contrast ratio; &lt;html&gt; element without a \[lang\] attribute; touch targets without sufficient size or spacing; document without a main landmark

**Status:** Fail · **Defect:** [DEF-008](../defects.md#def-008)

## NF-006: Check page load time

| Field | Value |
| --- | --- |
| Feature | Performance |
| Checklist ref | 7.3.1 |
| Priority | Low |
| Test type | Performance |
| Positive / negative | N/A |
| Preconditions | Chrome DevTools Network tab; cache disabled; no throttling |
| Test data | Pages: product catalog; product details |

**Steps**

1. Load each page three times
2. Note the DOMContentLoaded time of each load

**Expected result:** DOMContentLoaded is under 3 seconds on average (a sanity check, not a load test)

**Actual result:** As expected

**Status:** Pass

## NF-007: Check that the site is served over HTTPS

| Field | Value |
| --- | --- |
| Feature | Basic security |
| Checklist ref | 7.4.1 |
| Priority | Medium |
| Test type | Security |
| Positive / negative | N/A |
| Preconditions | None |
| Test data | URL: http://demowebshop.tricentis.com/ |

**Steps**

1. Open the http:// address

**Expected result:** Browser is redirected to https:// and shows a valid certificate

**Actual result:** As expected

**Status:** Pass
