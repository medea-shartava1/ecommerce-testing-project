# Demo Web Shop: manual testing project

A junior QA portfolio project. I tested the [Demo Web Shop](https://demowebshop.tricentis.com/), a public practice e-commerce site, manually.

## What I tested

Registration and login, product catalog and search, shopping cart, checkout, end-to-end journeys, and basic security, compatibility and accessibility.

The site has no written specification, so expected results are based on common e-commerce behavior and recognized standards (OWASP, WCAG).

## Results

| Item | Count |
| --- | --- |
| Checklist items | 129 |
| Test cases | 90 (81 passed, 9 failed) |
| Findings | 17 (12 defects, 4 observations, 1 enhancement) |

No critical or major defects were found. The main findings:

- Script tags in input fields cause an internal error (DEF-001).
- The Forgot password form reveals which emails are registered (DEF-004).
- Key pages have accessibility issues (DEF-008).

## Documents

- [Test strategy](test-strategy.md)
- [Test plan](test-plan.md)
- [Checklist](checklist.md)
- [Test cases](test-cases/)
- [Defects](defects.md)
- [Word and Excel documents](docs/)

## Techniques and tools

Risk-based prioritization, equivalence partitioning, boundary values, a decision table and exploratory testing. Chrome DevTools, Lighthouse, BrowserStack, Excel.

## Author

Medea Shartava
