# Defects and findings

| ID | Title | Type | Severity | Priority |
| --- | --- | --- | --- | --- |
| DEF-001 | Script tags in input fields cause an internal error | Defect | Minor | Medium |
| DEF-002 | Internal error when registering again after navigating back from the success page | Defect | Minor | Medium |
| DEF-003 | Password change accepts a new password identical to the old one | Defect | Minor | Low |
| DEF-004 | Forgot password reveals whether an email is registered | Defect | Minor | Medium |
| DEF-005 | Manufacturer filter returns no products | Defect | Minor | Low |
| DEF-006 | Billing address accepts invalid ZIP/postal codes and phone numbers | Defect | Minor | Medium |
| DEF-007 | Purchase order payment accepts an empty PO number | Defect | Minor | Medium |
| DEF-008 | Accessibility scan reports issues on key pages | Defect | Minor | Medium |
| DEF-009 | Prices are displayed without a currency | Defect | Trivial | Medium |
| DEF-010 | Leading and trailing spaces are not trimmed in registration | Defect | Trivial | Low |
| DEF-011 | No maximum length on registration fields | Defect | Minor | Low |
| DEF-012 | All shipping methods cost 0.00 | Observation | N/A | Low |
| DEF-013 | Price sorting uses the upper bound of "From" prices | Observation | N/A | Low |
| DEF-014 | Password policy requires only 6 characters | Observation | N/A | Medium |
| DEF-015 | Reviews cannot be edited or deleted and appear at the bottom | Enhancement | N/A | Low |
| DEF-016 | "Add to wishlist" is missing on some products | Observation | N/A | Low |
| DEF-017 | Availability label and "Add to cart" button are inconsistent | Defect | Minor | Low |

## DEF-001

**Script tags in input fields cause an internal error**

| Field | Value |
| --- | --- |
| Type | Defect |
| Severity | Minor |
| Priority | Medium |
| Found in | AUTH-REG-009; PROD-SRCH-005 |
| Status | New |

Entering &lt;script&gt;alert(1)&lt;/script&gt; in a registration field or in the search box shows an internal error page instead of a validation message.

## DEF-002

**Internal error when registering again after navigating back from the success page**

| Field | Value |
| --- | --- |
| Type | Defect |
| Severity | Minor |
| Priority | Medium |
| Found in | AUTH-REG-011 |
| Status | New |

After a successful registration, going back and clicking "Register" again shows "We're sorry, an internal error occurred."

## DEF-003

**Password change accepts a new password identical to the old one**

| Field | Value |
| --- | --- |
| Type | Defect |
| Severity | Minor |
| Priority | Low |
| Found in | AUTH-ACC-005 |
| Status | New |

The password is changed and "Password was changed" is displayed although the new password equals the old one.

## DEF-004

**Forgot password reveals whether an email is registered**

| Field | Value |
| --- | --- |
| Type | Defect |
| Severity | Minor |
| Priority | Medium |
| Found in | AUTH-LOG-007 |
| Status | New |

An unregistered email shows "Email not found.", while the login form uses a generic message for unknown emails.

## DEF-005

**Manufacturer filter returns no products**

| Field | Value |
| --- | --- |
| Type | Defect |
| Severity | Minor |
| Priority | Low |
| Found in | PROD-CAT-006 |
| Status | New |

Filtering by the only manufacturer (Tricentis) lists no products.

## DEF-006

**Billing address accepts invalid ZIP/postal codes and phone numbers**

| Field | Value |
| --- | --- |
| Type | Defect |
| Severity | Minor |
| Priority | Medium |
| Found in | CHCK-BILL-005; checklist 4.2.7 |
| Status | New |

The billing address is accepted with values such as "a", "1" and "!@#" as ZIP/postal code and phone number.

## DEF-007

**Purchase order payment accepts an empty PO number**

| Field | Value |
| --- | --- |
| Type | Defect |
| Severity | Minor |
| Priority | Medium |
| Found in | CHCK-PAY-006 |
| Status | New |

Payment information is accepted without a PO number.

## DEF-008

**Accessibility scan reports issues on key pages**

| Field | Value |
| --- | --- |
| Type | Defect |
| Severity | Minor |
| Priority | Medium |
| Found in | NF-005 |
| Status | New |

Missing image alt text, form labels, html lang attribute and main landmark; small touch targets; low color contrast on checkout.

## DEF-009

**Prices are displayed without a currency**

| Field | Value |
| --- | --- |
| Type | Defect |
| Severity | Trivial |
| Priority | Medium |
| Found in | PROD-CAT-001; PROD-DET-001 |
| Status | New |

Prices in the catalog, on the details page, in the cart and the checkout page show no currency symbol or code.

## DEF-010

**Leading and trailing spaces are not trimmed in registration**

| Field | Value |
| --- | --- |
| Type | Defect |
| Severity | Trivial |
| Priority | Low |
| Found in | Checklist 1.1.10 |
| Status | New |

Spaces entered before or after the value are kept.

## DEF-011

**No maximum length on registration fields**

| Field | Value |
| --- | --- |
| Type | Defect |
| Severity | Minor |
| Priority | Low |
| Found in | Checklist 1.1.13 |
| Status | New |

Very long input is accepted without any limit.

## DEF-012

**All shipping methods cost 0.00**

| Field | Value |
| --- | --- |
| Type | Observation |
| Severity | N/A |
| Priority | Low |
| Found in | CART-TOT-004; CHCK-SHIP-002 |
| Status | New |

Every shipping method shows a rate of 0.00 for every country, so shipping costs in the total cannot be verified.

## DEF-013

**Price sorting uses the upper bound of "From" prices**

| Field | Value |
| --- | --- |
| Type | Observation |
| Severity | N/A |
| Priority | Low |
| Found in | Checklist 2.1.8 |
| Status | New |

Products with price range are sorted using the upper bound of the range rather than visible starting price and are placed after the products with higher set price.

## DEF-014

**Password policy requires only 6 characters**

| Field | Value |
| --- | --- |
| Type | Observation |
| Severity | N/A |
| Priority | Medium |
| Found in | AUTH-REG-005 |
| Status | New |

No other password requirement is enforced (risk, not a malfunction). Current guidance (e.g., NIST SP 800-63B, OWASP ASVS) favors a longer minimum length and blocking common passwords over character-type rules.

## DEF-015

**Reviews cannot be edited or deleted and appear at the bottom**

| Field | Value |
| --- | --- |
| Type | Enhancement |
| Severity | N/A |
| Priority | Low |
| Found in | PROD-DET-006 |
| Status | New |

A new review is shown at the very bottom of the reviews and cannot be changed afterwards.

## DEF-016

**"Add to wishlist" is missing on some products**

| Field | Value |
| --- | --- |
| Type | Observation |
| Severity | N/A |
| Priority | Low |
| Found in | PROD-DET-005 |
| Status | New |

Some products have no wishlist button, regardless of stock.

## DEF-017

**Availability label and "Add to cart" button are inconsistent**

| Field | Value |
| --- | --- |
| Type | Defect |
| Severity | Minor |
| Priority | Low |
| Found in | PROD-CAT-003 |
| Status | New |

Some "In stock" products have no "Add to cart" button, while some "Out of stock" products show it and reject the request afterwards.

## Legend


### Type

- **Defect:** Behavior contradicts a reasonable expectation or a recognized standard (for example OWASP, WCAG), or the site's own rules. The related test case fails.
- **Observation:** Acceptable for a demo but weak in production, or not verifiable. The related test case passes and the finding is noted.
- **Enhancement:** A missing feature, not a malfunction.

### Severity (technical impact)

- **Critical:** Blocks a core journey, no workaround.
- **Major:** Feature wrong, workaround exists.
- **Minor:** Small functional or data issue.
- **Trivial:** Cosmetic.

### Priority (how soon it should be fixed)

- **High:** Fix first: a core journey, money, accounts or data is at real risk.
- **Medium:** Fix in the normal course: visible to many users, or a security or compliance concern, but no core journey is blocked.
- **Low:** Fix when time allows: rare, cosmetic, or has an easy workaround.
- **Note:** Severity and priority are different. For example, missing currency on prices is Trivial in severity but Medium in priority, because it appears on every page of a shop.
