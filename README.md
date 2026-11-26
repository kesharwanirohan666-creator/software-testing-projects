# software testing projects
Manual QA testing portfolio with test cases, bug reports, and functional documentation for Login/Registration (Expand Testing) and E-commerce Cart & Checkout (SauceDemo).
# Manual QA Testing Portfolio

Hands-on manual testing projects by **Rohan Kesharwani** covering functional testing, negative validation, defect reporting, and QA documentation.

## Projects

### 1. Login & Registration – Manual QA Test Suite
- **Target Application:** [Expand Testing (Login & Register)](https://practice.expandtesting.com/login)
- **Scope:** Positive/negative login, blank-field checks, username format validation, password mismatch, duplicate username, password masking, and logout/session termination (`/secure`).
- **Results:** 10 test cases executed (8 Passed, 2 Failed) and 3 bugs logged (`BUG-01`–`BUG-03`), including misleading invalid-username error messaging and missing required-field prompts.
- **Files:**
  - `ExpandTesting_Login_Register_Test_Cases_and_Bug_Report.xlsx`
  - `ExpandTesting_Login_Register_Documentation.docx`

### 2. E-commerce Cart & Checkout – Functional Testing
- **Target Application:** [SauceDemo](https://www.saucedemo.com/)
- **Scope:** Authentication (`standard_user`, `locked_out_user`, `problem_user`), 4-way product sorting, add/remove cart state, and two-step checkout with 8% tax calculation.
- **Results:** 10 test cases executed (6 Passed, 4 Failed) and 5 bugs logged (`BUG-01`–`BUG-05`), including a Critical/P1 checkout blocker where **Last Name** overwrites **First Name** under `problem_user`.
- **Files:**
  - `SauceDemo_Test_Cases_and_Bug_Report.xlsx`
  - `SauceDemo_Site_Documentation.docx`

## Skills Demonstrated
- Test case design & execution (ID, steps, test data, expected vs. actual results)
- Defect reporting with severity/priority classification and reproduction steps
- Positive/negative testing, field validation, smoke testing, and session security checks