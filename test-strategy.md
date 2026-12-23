# Test Strategy

Demo Web Shop

| **Product** | Demo Web Shop Tricentis e-commerce demo |
| --- | --- |
| **URL** | [https://demowebshop.tricentis.com/](https://demowebshop.tricentis.com/) |
| **Author** | Medea Shartava |
| **Version** | 1.1 – 23 Dec 2026 |

## 1. Context

Demo Web Shop is a public practice e-commerce website where customers can browse catalogs of various products, search, filter by category, sort, manage a cart, register, check out and download or print an invoice.

There’s no written specification, so I derived requirements from the live site, common e-commerce behavior and recognized standards (OWASP, WCAG). All testing is manual and done by one tester.

## 2. Objectives

1. Verify that the in-scope functionality works as expected, starting with the highest-risk areas.

2. Observe the page load time of key pages (observation only, no load testing).

3. Validate basic security and data protection (input handling, account enumeration, access control, HTTPS).

4. Check cross-browser and cross-device compatibility and basic accessibility.

## 3. Scope of testing

| **In scope** | **Out of scope** |
| --- | --- |
| Functional testing of registration, login and account management, catalog, search, product details, wishlist and compare list, cart, checkout and order confirmation | API testing for backend services |
| UI testing on desktop and on mobile and tablet viewports | Third-party system internal functionality |
| Basic security and access control testing (SQL and XSS input, account enumeration, direct URL access, HTTPS) | Penetration testing beyond basic input checks |
| Cross-browser testing (Chrome, Firefox, Edge, Safari) and cross-device testing | Email delivery (registration, password recovery, Email a friend, newsletter) |
| Basic accessibility testing (keyboard-only use and an automated scan) | Admin or back-office |
| Page load time observation | Load and stress testing |

## 4. Test levels and types

| **Level / type** | **How** |
| --- | --- |
| **Functional, positive and negative** | Scripted UI test cases |
| **Boundary and validation** | Equivalence partitioning and boundary values |
| **End-to-end journeys** | Customer scenarios across several pages (new customer, returning customer, guest) |
| **Exploratory** | Time-boxed sessions with a charter |
| **Checklist-only checks** | Simple, low-risk checks marked pass or fail directly on the checklist, with no separate test case |
| **Security (basic)** | SQL and XSS input, account enumeration, access control by direct URL, HTTPS |
| **Compatibility** | Cross-browser and cross-device smoke test (BrowserStack), mobile and tablet viewports (Chrome DevTools device mode) |
| **Accessibility** | Keyboard-only use and an automated Lighthouse scan |
| **Performance** | Page load time observation with Chrome DevTools |
| **Regression** | Not applicable: single baseline run, no fixes to re-test on the demo site |

## 5. Approach

- **Risk first. **Every checklist item and test case has a priority. High means a failure blocks a core journey (register, log in, find a product, cart, checkout, payment) or exposes accounts, money or data. Medium means an important feature or validation with a workaround or limited impact. Low means an edge case, a rarely used feature or a cosmetic issue. High-priority cases are executed first.

- **Checklist first. **The checklist is the master list of conditions to verify. Each item is covered by a test case, an exploratory session or a checklist-only check, or is marked not testable with a reason. The Test case ID column in the checklist shows which cases cover each item, and the Checklist ref column in the test cases names the main item of each case.

- **Test design. **Equivalence classes and boundary values for inputs with rules (quantity, password length, card fields). When several fields share a rule, one representative field is tested in depth and the others only if they have a rule of their own. A decision table is used for login outcomes.

- **Expected results. **Without a specification, expected results are based on common e-commerce behavior and recognized standards. The basis is noted when it is not obvious.

- **Data. **Every run uses new, clearly fake customers (firstname.lastname+&lt;timestamp&gt;@example.com), one fixed password and public test card numbers. Cases that change an account (email or password) use a dedicated account. Test accounts are not deleted.

- **Defects. **Findings are classified as defect, observation or enhancement and rated for severity and priority (see section 8).

## 6. Environment and tools

| **Environment** | Production demo site (no separate test environment exists) |
| --- | --- |
| **Browsers** | Chrome, Firefox, Edge, Safari – latest (BrowserStack) |
| **Mobile and tablet** | Chrome DevTools device mode (emulation); real devices through BrowserStack |
| **Accessibility** | Lighthouse (Chrome DevTools) and keyboard-only use |
| **Performance** | Chrome DevTools Network tab |
| **Tracking** | Excel workbooks for the checklist, test cases and defects |

## 7. Entry and exit criteria

| **Entry** | Website reachable; test data prepared; test cases reviewed (self-review). |
| --- | --- |
| **Exit** | All High-priority cases executed; no open critical defects; every failed case has a defect ID; every checklist item has a coverage decision, and items that are not testable have a reason; results summary published with pass and fail figures and open items. |
| **Suspension** | Testing is paused if the website is unreachable or if registration or login is broken for all accounts, and resumes when it is restored. |

## 8. Defect management

### Classification

| **Type** | **Meaning** |
| --- | --- |
| **Defect** | Behavior contradicts a reasonable expectation or a recognized standard (for example OWASP, WCAG), or the site’s own rules. The related test case fails. |
| **Observation** | Acceptable for a demo but weak in production, or not verifiable. The related test case passes and the finding is noted. |
| **Enhancement** | A missing feature, not a malfunction. |

### Severity and priority

| **Severity** | **Meaning** | **Example** |
| --- | --- | --- |
| **Critical** | Blocks a core journey, no workaround | Cannot place an order |
| **Major** | Feature wrong, workaround exists | Cannot search for a product |
| **Minor** | Small functional or data issue | Duplicate categories in a list |
| **Trivial** | Cosmetic | Typo in a label |

| **Priority** | **Meaning** |
| --- | --- |
| **High** | Fix first: a core journey, money, accounts or data is at real risk. |
| **Medium** | Fix in the normal course: visible to many users, or a security or compliance concern, but no core journey is blocked. |
| **Low** | Fix when time allows: rare, cosmetic, or has an easy workaround. |

Severity is the technical impact; priority is how soon the issue should be fixed. They can differ: missing currency on prices is Trivial in severity but Medium in priority, because it appears on every page of a shop.

Statuses: New, Open, Fixed, Closed, Rejected. All findings are logged in the defects workbook.

## 9. Risks and mitigations

| **Risk** | **Impact** | **Mitigation** |
| --- | --- | --- |
| Shared public site; data and behavior can change at any time | Results are not repeatable | Note the test period in the results summary |
| Only one environment (production) | Tests create real records | Use clearly fake data and dedicated accounts for cases that change an account |
| No specification | Expected results may be disputed | Base expectations on common behavior and standards, and note the basis |
| Orders never leave the pending state | Features that depend on completed or paid orders cannot be tested | Mark them Not testable or Blocked with the reason |
| Limited cloud browser and device access | Compatibility coverage is a small smoke test | Run a fixed set of key cases and record what was covered |
| One tester and limited time | Low-priority items get less depth | Risk-based priorities; Low-priority items use checklist-only checks |

## 10. Deliverables

| **Deliverable** | **Location** |
| --- | --- |
| **Test strategy** | This document |
| **Test plan** | [Test plan](test-plan.md) |
| **Checklist** | [Checklist](checklist.md) |
| **Test cases** | [Test cases](test-cases/README.md) |
| **Defects** | [Defects](defects.md) |
| **Traceability** | Checklist ref column (test cases) and Test case ID column (checklist) |
| **Results summary** | Test Plan, section 8 |
