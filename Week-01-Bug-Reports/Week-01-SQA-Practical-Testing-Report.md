# Week 01 — SQA Foundation & Practical Testing Report

**Portfolio:** AI-Driven-SQA-Portfolio  
**Week:** 01  
**Practice period:** December 2026  
**Practice website:** https://the-internet.herokuapp.com/  
**Student status:** Practical exercises recorded; final review pending

---

## 1. Objectives

- Explore a public software-testing practice website.
- Practise basic manual testing.
- Record test steps, expected results, actual results, and outcomes.
- Distinguish a passed test from a confirmed software defect.
- Maintain testing evidence in the GitHub portfolio.

## 2. Test Execution Summary

| Test ID | Feature / Scenario | Observed result | Result |
|---|---|---|---|
| EX-001 | Checkbox functionality | Both checkboxes were selected successfully. | PASS |
| EX-002 | Dropdown functionality | Option 1 and Option 2 were selected successfully. | PASS |
| EX-003 | Add/Remove Elements | Add and Delete operations worked as expected, according to the learner's observation. | PASS |
| EX-004 | Forgot Password — empty and invalid email | Both submissions displayed: “Your e-mail's been sent!” | NEEDS FURTHER VERIFICATION |
| EX-005 | Login with invalid password | The application rejected the login and displayed: “Your password is invalid!” | PASS |

**Execution count:** 5 scenarios  
**Passed:** 4  
**Needs further verification:** 1  
**Confirmed defects:** 0

> Note: EX-004 is not marked as a pass or a confirmed bug. The same confirmation message appeared for an empty email and an invalid email. The behavior needs further investigation against the intended requirements and, if possible, server-side behavior. A generic confirmation message can be intentional for privacy/security reasons.

## 3. Detailed Test Records

### EX-001 — Checkbox Functionality

**Website:** https://the-internet.herokuapp.com/checkboxes

**Objective:** Verify that both checkboxes can be selected.

**Steps performed:**
1. Opened the Checkboxes page.
2. Selected the first checkbox.
3. Selected the second checkbox.
4. Observed the selection state.

**Expected result:** Both checkboxes should be selectable.  
**Actual result:** Both checkboxes were selected successfully.  
**Status:** PASS  
**Confirmed bug:** No.

### EX-002 — Dropdown Functionality

**Website:** https://the-internet.herokuapp.com/dropdown

**Objective:** Verify that both dropdown options can be selected.

**Steps performed:**
1. Opened the Dropdown page.
2. Selected Option 1.
3. Selected Option 2.
4. Observed the selected option.

**Expected result:** Both available options should be selectable.  
**Actual result:** The learner reported that both options worked.  
**Status:** PASS  
**Confirmed bug:** No.

### EX-003 — Add/Remove Elements

**Website:** https://the-internet.herokuapp.com/add_remove_elements/

**Objective:** Verify that elements can be added and removed.

**Steps performed:**
1. Opened the Add/Remove Elements page.
2. Clicked Add Element.
3. Checked that a Delete button appeared.
4. Added another element.
5. Checked that two Delete buttons appeared.
6. Deleted one element.
7. Checked that one Delete button remained.

**Expected result:** Add should create an element; Delete should remove the selected element.  
**Actual result:** The learner reported that the operations worked as expected.  
**Status:** PASS  
**Confirmed bug:** No.

### EX-004 — Forgot Password

**Website:** https://the-internet.herokuapp.com/forgot_password

**Objective:** Observe the response to empty and invalid email submissions.

**Scenarios performed:**
1. Submitted the form with the email field empty.
2. Submitted the form with an invalid email address.

**Actual result:** Both scenarios displayed:

`Your e-mail's been sent!`

**Status:** NEEDS FURTHER VERIFICATION  
**Confirmed bug:** Not confirmed.

**Analysis:** The same generic confirmation may be intentional to avoid revealing whether an email address is registered. However, the empty-field behavior should be checked further. No defect should be reported without a clear requirement and reproducible evidence.

### EX-005 — Login with Invalid Password

**Website:** https://the-internet.herokuapp.com/login

**Test data:**
- Username: `tomsmith`
- Password: `WrongPassword123`

**Steps performed:**
1. Opened the Login page.
2. Entered the valid username.
3. Entered an incorrect password.
4. Clicked Login.

**Expected result:** Login should be rejected and an error message should be displayed.  
**Actual result:** The page displayed:

`Your password is invalid!`

**Status:** PASS  
**Confirmed bug:** No.

---

## 4. Defect Summary

No confirmed software defects were identified during these five exercises.

This does not prove that the tested website is defect-free. It only means that no confirmed defect was recorded in the scenarios performed.

The Week 01 study plan mentioned preparing five bug reports. The practical exercises completed so far produced five test execution records, not five confirmed bug reports. Do not invent defects to satisfy a numerical target. Continue exploring additional features if the course requires more defect-reporting practice.

## 5. What I Learned

- How to navigate a practice website and test individual features manually.
- How to write basic test objectives and test steps.
- How to compare expected and actual results.
- How to record PASS results when observed behavior matches expectations.
- Why an unusual response is not automatically a confirmed bug.
- Why further verification and evidence are important before raising a defect.

## 6. Evidence to Keep in This Folder

Recommended folder contents:

```text
Week-01-Bug-Reports/
├── README.md
├── bug-reports.md
├── test-execution-log.md
├── week-01-summary.md
└── screenshots/
```

- `README.md`: short introduction to the week's work.
- `bug-reports.md`: only confirmed defects; currently no confirmed defects.
- `test-execution-log.md`: the five test execution records.
- `week-01-summary.md`: this report.
- `screenshots/`: genuine screenshots captured during testing, if available.

Do not create or claim screenshots that were not actually captured.

## 7. Final Review Checklist

- [ ] Review all five test records for accuracy.
- [ ] Add genuine screenshots if available.
- [ ] Investigate EX-004 further before classifying it.
- [ ] Keep `bug-reports.md` clear that no confirmed defects were found.
- [ ] Commit and push the Week 01 folder to GitHub.
- [ ] Open the repository online and verify the uploaded files.

## 8. Conclusion

Week 01 practical testing exercises were completed across checkbox, dropdown, add/remove, forgot-password, and invalid-password scenarios. Four scenarios were recorded as PASS, and one requires further verification. No confirmed defects were identified. The work demonstrates basic manual test execution and result documentation; it is not evidence that the entire website has been fully tested.
