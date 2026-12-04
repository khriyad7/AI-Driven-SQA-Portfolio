
# Week 01 - Test Execution Log

## Test EX-001: Checkbox Functionality

**Website:** https://the-internet.herokuapp.com/checkboxes

**Test Objective:** Verify that both checkboxes work correctly.

**Test Steps:**
1. Open the Checkboxes page.
2. Click the first checkbox.
3. Verify its selection.
4. Click the second checkbox.
5. Verify its selection.

**Expected Result:**
Both checkboxes should be selectable.

**Actual Result:**
Both checkboxes were selected successfully.

---

## Test EX-002: Dropdown Functionality

**Website:** https://the-internet.herokuapp.com/dropdown

**Test Objective:** Verify that both dropdown options can be selected.

**Test Steps:**
1. Open the Dropdown page.
2. Select Option 1.
3. Verify the selected option.
4. Select Option 2.
5. Verify the selected option.

**Expected Result:**
Both options should be selectable.

**Actual Result:**
Option 1 and Option 2 were selected successfully.

**Status:** PASS

**Bug Found:** No

**Conclusion:**
The dropdown functionality worked as expected.

---

## Test EX-003: Add/Remove Elements

**Website:** https://the-internet.herokuapp.com/add_remove_elements/

**Test Objective:** Verify that elements can be added and removed.

**Test Steps:**
1. Open the Add/Remove Elements page.
2. Click Add Element.
3. Verify that a Delete button appears.
4. Click Add Element again.
5. Verify that two Delete buttons appear.
6. Click one Delete button.
7. Verify that one Delete button remains.

**Expected Result:**
Elements should be added and removed correctly.

**Actual Result:**
The Add and Delete operations worked successfully.

**Status:** PASS

**Bug Found:** No

**Conclusion:**
The Add/Remove Elements functionality worked as expected.


**Status:** PASS

**Bug Found:** No

## Test EX-004: Forgot Password

**Website:** https://the-internet.herokuapp.com/forgot_password

**Test Scenarios:**
1. Submit without entering an email.
2. Submit with an invalid email address.

**Actual Result:**
Both scenarios displayed:
"Your e-mail's been sent!"

**Status:** Observed — Further Verification Required

**Bug Found:** Not confirmed.

**Conclusion:**
The application displayed the same confirmation message
for both test scenarios.

---


---

## Test EX-005: Login with Invalid Password

**Website:** https://the-internet.herokuapp.com/login

**Test Objective:** Verify that login fails with an incorrect password.

**Test Steps:**
1. Open the Login page.
2. Enter username: tomsmith
3. Enter an incorrect password.
4. Click Login.

**Expected Result:**
The application should reject the login and display an error message.

**Actual Result:**
The application displayed:
"Your password is invalid!"

**Status:** PASS

**Bug Found:** No

**Conclusion:**
The application correctly rejected the invalid password.


**Status:** Further Verification Required

**Bug Found:** Not confirmed.

**Conclusion:**
The checkbox functionality worked as expected.
