# Manual QA Test Suite — Automation Exercise (Login Module)

Manual testing project covering the login flow of [automationexercise.com](https://automationexercise.com), 
a public e-commerce demo site. Built as part of my preparation for a manual QA internship.

## Scope
- **Covered:** Login (valid login, invalid credentials, empty fields, malformed email, case sensitivity, 
session behavior after logout).
- **Not covered:** Cart, checkout, product search, signup. (Planned as a future addition.)

## Environment
- Browser: Chrome 158.0.8127.37
- OS: Windows
- Dates tested: 27-Nov-2026

## Results summary
- Test cases written and executed: 9
- Passed: 7
- Failed: 2
- Defects logged in Jira: [1 or 2 — match your final count]

## Defects found
1. **Stale "Logged in as" header after Logout + Back button** — Jira: [SCRUM-11] — Priority: Low
2. **Login rejected when email entered with different letter case** — Jira: [SCRUM-12] — Priority: Low 
(usability note, not a confirmed spec violation)

## Files
- [`test-cases/login_cart_test_cases.xlsx`](test-cases/login_cart_test_cases.xlsx) — full test case sheet
- [`bug-reports/`](bug-reports/) — exported Jira tickets and screenshots

## Notes
This is a learning project to practice manual test case design, execution, and defect reporting. 
Feedback welcome.
