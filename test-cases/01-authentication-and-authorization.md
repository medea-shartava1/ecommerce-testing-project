# Authentication & Authorization

| ID | Title | Priority | Status |
| --- | --- | --- | --- |
| AUTH-REG-001 | Register with valid data | High | Pass |
| AUTH-REG-002 | Register with mandatory fields only | Medium | Pass |
| AUTH-REG-003 | Register with empty mandatory fields | High | Pass |
| AUTH-REG-004 | Register with invalid email format | High | Pass |
| AUTH-REG-005 | Register with passwords below and at the minimum length | Medium | Pass |
| AUTH-REG-006 | Register with an already registered email | High | Pass |
| AUTH-REG-007 | Register with mismatched password and password confirmation | High | Pass |
| AUTH-REG-008 | Register with SQL injection input | Medium | Pass |
| AUTH-REG-009 | Register with XSS injection input | Medium | Fail |
| AUTH-REG-010 | Check password masking in the registration form | Medium | Pass |
| AUTH-REG-011 | Register again after navigating back from the success page | Medium | Fail |
| AUTH-LOG-001 | Log in with valid credentials | High | Pass |
| AUTH-LOG-002 | Log in with a wrong password | High | Pass |
| AUTH-LOG-003 | Log in with an unregistered email | High | Pass |
| AUTH-LOG-004 | Log in with empty fields | Medium | Pass |
| AUTH-LOG-005 | Log out and check that the session ends | High | Pass |
| AUTH-LOG-006 | Recover password for a registered email | Medium | Pass |
| AUTH-LOG-007 | Recover password for an unregistered email | Medium | Fail |
| AUTH-LOG-008 | Log in with "Remember me" checked | Medium | Pass |
| AUTH-ACC-001 | Edit account information with valid data | Medium | Pass |
| AUTH-ACC-002 | Edit email to an already registered email | High | Pass |
| AUTH-ACC-003 | Change password with valid data | High | Pass |
| AUTH-ACC-004 | Change password with a wrong old password | High | Pass |
| AUTH-ACC-005 | Change password to the same password | Low | Fail |
| AUTH-ACC-006 | Add an address | Medium | Pass |
| AUTH-ACC-007 | Edit an address | Medium | Pass |
| AUTH-ACC-008 | Delete an address | Medium | Pass |
| AUTH-ACC-009 | Open account pages by direct URL while logged out | High | Pass |
| AUTH-ACC-010 | Open another customer's order by direct URL | High | Pass |

## AUTH-REG-001: Register with valid data

| Field | Value |
| --- | --- |
| Feature | Registration |
| Checklist ref | 1.1.1 |
| Priority | High |
| Test type | Functional |
| Positive / negative | Positive |
| Preconditions | User is logged out; email used is not registered yet |
| Test data | Gender: Female; First name: Firstname; Last name: Lastname; Email: firstname.lastname+&lt;timestamp&gt;@example.com; Password: Password123; Password confirmation: Password123 |

**Steps**

1. Click "Register" in the header
2. Select gender and enter first name, last name, email, password and password confirmation
3. Click "Register"

**Expected result:** Account is created; "Your registration completed" message is displayed; header shows the new account email; "Continue" button is available

**Actual result:** As expected

**Status:** Pass

## AUTH-REG-002: Register with mandatory fields only

| Field | Value |
| --- | --- |
| Feature | Registration |
| Checklist ref | 1.1.2 |
| Priority | Medium |
| Test type | Functional |
| Positive / negative | Positive |
| Preconditions | User is logged out; email used is not registered yet |
| Test data | First name: Firstname; Last name: Lastname; Email: firstname.lastname+&lt;timestamp&gt;@example.com; Password: Password123; Password confirmation: Password123 |

**Steps**

1. Click "Register" in the header
2. Enter first name, last name, email, password and password confirmation
3. Click "Register"

**Expected result:** Account is created; "Your registration completed" message is displayed; header shows the new account email; "Continue" button is available

**Actual result:** As expected

**Status:** Pass

## AUTH-REG-003: Register with empty mandatory fields

| Field | Value |
| --- | --- |
| Feature | Registration |
| Checklist ref | 1.1.3 |
| Priority | High |
| Test type | Validation |
| Positive / negative | Negative |
| Preconditions | User is logged out |
| Test data | One mandatory field left empty per run (the rest valid); First name: Firstname; Last name: Lastname; Email: firstname.lastname+&lt;timestamp&gt;@example.com; Password: Password123; Password confirmation: Password123 |

**Steps**

1. Click "Register" in the header
2. Leave one mandatory field empty and fill in the rest
3. Click "Register"
4. Repeat for each mandatory field

**Expected result:** Account is not created; empty field is highlighted; "First name is required.", "Last name is required.", "Email is required.", "Password is required." and "Password is required." messages are displayed for the corresponding fields

**Actual result:** As expected

**Status:** Pass

## AUTH-REG-004: Register with invalid email format

| Field | Value |
| --- | --- |
| Feature | Registration |
| Checklist ref | 1.1.4 |
| Priority | High |
| Test type | Validation |
| Positive / negative | Negative |
| Preconditions | User is logged out |
| Test data | First name: Firstname; Last name: Lastname; Invalid emails (one per run): firstname.lastname, firstname@, @example.com; Password: Password123; Password confirmation: Password123 |

**Steps**

1. Click "Register" in the header
2. Enter first name, last name, one of the invalid emails, password and password confirmation
3. Click "Register"
4. Repeat for each invalid email

**Expected result:** Account is not created; "Wrong email" message is displayed

**Actual result:** As expected

**Status:** Pass

## AUTH-REG-005: Register with passwords below and at the minimum length

| Field | Value |
| --- | --- |
| Feature | Registration |
| Checklist ref | 1.1.5 |
| Priority | Medium |
| Test type | Validation |
| Positive / negative | Negative |
| Preconditions | User is logged out |
| Test data | First name: Firstname; Last name: Lastname; Email: firstname.lastname+&lt;timestamp&gt;@example.com; Passwords (one per run, entered as password and password confirmation): 1aB#!, 123456 |

**Steps**

1. Click "Register" in the header
2. Enter first name, last name, email, one of the passwords and the same password as confirmation
3. Click "Register"
4. Repeat for each password

**Expected result:** For the 5-character password: account is not created; "The password should have at least 6 characters." message is displayed. For the 6-character password: account is created

**Actual result:** As expected

**Status:** Pass

## AUTH-REG-006: Register with an already registered email

| Field | Value |
| --- | --- |
| Feature | Registration |
| Checklist ref | 1.1.6 |
| Priority | High |
| Test type | Validation |
| Positive / negative | Negative |
| Preconditions | User is logged out; an account with the email used already exists (e.g., created in AUTH-REG-001) |
| Test data | First name: Firstname; Last name: Lastname; Email: email of the existing account; Password: Password123; Password confirmation: Password123 |

**Steps**

1. Click "Register" in the header
2. Enter enter first name, last name, email, password and password confirmation
3. Click "Register"

**Expected result:** Account is not created; "The specified email already exists" message is displayed

**Actual result:** As expected

**Status:** Pass

## AUTH-REG-007: Register with mismatched password and password confirmation

| Field | Value |
| --- | --- |
| Feature | Registration |
| Checklist ref | 1.1.7 |
| Priority | High |
| Test type | Validation |
| Positive / negative | Negative |
| Preconditions | User is logged out |
| Test data | First name: Firstname; Last name: Lastname; Email: firstname.lastname+&lt;timestamp&gt;@example.com; Password: Password123; Password confirmation: 123456 |

**Steps**

1. Click "Register" in the header
2. Enter enter first name, last name, email, password and password confirmation
3. Click "Register"

**Expected result:** Account is not created; "The password and confirmation password do not match." message is displayed

**Actual result:** As expected

**Status:** Pass

## AUTH-REG-008: Register with SQL injection input

| Field | Value |
| --- | --- |
| Feature | Registration |
| Checklist ref | 1.1.8 |
| Priority | Medium |
| Test type | Security |
| Positive / negative | Negative |
| Preconditions | User is logged out |
| Test data | Payload: ' OR '1'='1, entered in one field per run (first name, last name, email, or password with the same value as confirmation); the rest valid: First name: Firstname; Last name: Lastname; Email: firstname.lastname+&lt;timestamp&gt;@example.com; Password: Password123; Password confirmation: Password123 |

**Steps**

1. Click "Register" in the header
2. Enter the payload in one field and valid data in the rest
3. Click "Register"
4. Log out if an account was created
5. Repeat for each field

**Expected result:** Payload is treated as plain text; no SQL error or unexpected behavior occurs; the email field is rejected by email format validation with "Wrong email" message

**Actual result:** As expected

**Status:** Pass

## AUTH-REG-009: Register with XSS injection input

| Field | Value |
| --- | --- |
| Feature | Registration |
| Checklist ref | 1.1.8 |
| Priority | Medium |
| Test type | Security |
| Positive / negative | Negative |
| Preconditions | User is logged out |
| Test data | Payload: &lt;script&gt;alert(1)&lt;/script&gt;, entered in one field per run (first name, last name, email, or password with the same value as confirmation); the rest valid: First name: Firstname; Last name: Lastname; Email: firstname.lastname+&lt;timestamp&gt;@example.com; Password: Password123; Password confirmation: Password123 |

**Steps**

1. Click "Register" in the header
2. Enter the payload in one field and valid data in the rest
3. Click "Register"
4. Log out if an account was created
5. Repeat for each field

**Expected result:** Payload is treated as plain text or rejected by field validation; no script is executed (no alert appears); no error page is displayed

**Actual result:** Payload causes an internal error; error page is displayed

**Status:** Fail · **Defect:** [DEF-001](../defects.md#def-001)

## AUTH-REG-010: Check password masking in the registration form

| Field | Value |
| --- | --- |
| Feature | Registration |
| Checklist ref | 1.1.9 |
| Priority | Medium |
| Test type | Security |
| Positive / negative | Positive |
| Preconditions | User is logged out |
| Test data | First name: Firstname; Last name: Lastname; Email: firstname.lastname+&lt;timestamp&gt;@example.com; Password: Password123; Password confirmation: Password123 |

**Steps**

1. Click "Register" in the header
2. Enter enter first name, last name, email, password and password confirmation
3. Check the password and confirmation fields while typing
4. Click "Register"
5. Check the address bar and browser history

**Expected result:** Password characters are masked while typing; the password is not part of any URL

**Actual result:** As expected

**Status:** Pass

## AUTH-REG-011: Register again after navigating back from the success page

| Field | Value |
| --- | --- |
| Feature | Registration |
| Checklist ref | 1.1.16 |
| Priority | Medium |
| Test type | Functional |
| Positive / negative | Negative |
| Preconditions | User is logged out; email used is not registered yet |
| Test data | First name: Firstname; Last name: Lastname; Email: firstname.lastname+&lt;timestamp&gt;@example.com; Password: Password123; Password confirmation: Password123 |

**Steps**

1. Click "Register" in the header
2. Enter enter first name, last name, email, password and password confirmation
3. Click "Register" (success page is displayed)
4. Click the browser back button
5. Click "Register" again

**Expected result:** No internal error is displayed; the application shows a meaningful message

**Actual result:** Internal error occurs; "We're sorry, an internal error occurred." message is displayed

**Status:** Fail · **Defect:** [DEF-002](../defects.md#def-002)

## AUTH-LOG-001: Log in with valid credentials

| Field | Value |
| --- | --- |
| Feature | Login |
| Checklist ref | 1.2.1 |
| Priority | High |
| Test type | Functional |
| Positive / negative | Positive |
| Preconditions | User is logged out; registered account exists (e.g., created in AUTH-REG-001) |
| Test data | Email: registered email; Password: Password123 |

**Steps**

1. Click "Log in" in the header
2. Enter email and password
3. Click "Log in"

**Expected result:** User is logged in and navigated to the home page

**Actual result:** As expected

**Status:** Pass

## AUTH-LOG-002: Log in with a wrong password

| Field | Value |
| --- | --- |
| Feature | Login |
| Checklist ref | 1.2.2 |
| Priority | High |
| Test type | Functional |
| Positive / negative | Negative |
| Preconditions | User is logged out; registered account exists (e.g., created in AUTH-REG-001) |
| Test data | Email: registered email; Password: 123456 |

**Steps**

1. Click "Log in" in the header
2. Enter email and password
3. Click "Log in"

**Expected result:** Login is refused; "Login was unsuccessful. Please correct the errors and try again. The credentials provided are incorrect" message is displayed

**Actual result:** As expected

**Status:** Pass

## AUTH-LOG-003: Log in with an unregistered email

| Field | Value |
| --- | --- |
| Feature | Login |
| Checklist ref | 1.2.3 |
| Priority | High |
| Test type | Functional |
| Positive / negative | Negative |
| Preconditions | User is logged out; email used is not registered |
| Test data | Email: unregistered.user+&lt;timestamp&gt;@example.com; Password: Password123 |

**Steps**

1. Click "Log in" in the header
2. Enter email and password
3. Click "Log in"

**Expected result:** Login is refused; "Login was unsuccessful. Please correct the errors and try again. The credentials provided are incorrect" message is displayed; the message is identical to the one in AUTH-LOG-002, so the application does not reveal which emails are registered

**Actual result:** As expected

**Status:** Pass

## AUTH-LOG-004: Log in with empty fields

| Field | Value |
| --- | --- |
| Feature | Login |
| Checklist ref | 1.2.4 |
| Priority | Medium |
| Test type | Validation |
| Positive / negative | Negative |
| Preconditions | User is logged out; registered account exists (e.g., created in AUTH-REG-001) |
| Test data | One field left empty per run (the other filled in); Email: registered email; Password: Password123 |

**Steps**

1. Click "Log in" in the header
2. Leave one field empty and fill in the other
3. Click "Log in"
4. Repeat for each field

**Expected result:** Login is refused; "Login was unsuccessful. Please correct the errors and try again. No customer account found" message is displayed for both fields

**Actual result:** As expected

**Status:** Pass

## AUTH-LOG-005: Log out and check that the session ends

| Field | Value |
| --- | --- |
| Feature | Login |
| Checklist ref | 1.2.5 |
| Priority | High |
| Test type | Security |
| Positive / negative | Positive |
| Preconditions | User is logged in |
| Test data | None |

**Steps**

1. Click "Log out" in the header
2. Click the browser back button
3. Reload the page

**Expected result:** User is logged out and the session is ended; the back button and reload do not restore the session

**Actual result:** As expected

**Status:** Pass

## AUTH-LOG-006: Recover password for a registered email

| Field | Value |
| --- | --- |
| Feature | Login |
| Checklist ref | 1.2.8 |
| Priority | Medium |
| Test type | Functional |
| Positive / negative | Positive |
| Preconditions | User is logged out; registered account exists (e.g., created in AUTH-REG-001) |
| Test data | Email: registered email |

**Steps**

1. Click "Log in" in the header
2. Click "Forgot password"
3. Enter the email
4. Click "Recover"

**Expected result:** "Email with instructions has been sent to you." message is displayed

**Actual result:** As expected

**Status:** Pass

## AUTH-LOG-007: Recover password for an unregistered email

| Field | Value |
| --- | --- |
| Feature | Login |
| Checklist ref | 1.2.8 |
| Priority | Medium |
| Test type | Functional |
| Positive / negative | Negative |
| Preconditions | User is logged out; email used is not registered |
| Test data | Email: unregistered.user+&lt;timestamp&gt;@example.com |

**Steps**

1. Click "Log in" in the header
2. Click "Forgot password"
3. Enter the unregistered email
4. Click "Recover"

**Expected result:** A generic message is displayed that does not reveal whether the email is registered

**Actual result:** "Email not found." message is displayed, which reveals that the email is not registered

**Status:** Fail · **Defect:** [DEF-004](../defects.md#def-004)

## AUTH-LOG-008: Log in with "Remember me" checked

| Field | Value |
| --- | --- |
| Feature | Login |
| Checklist ref | 1.2.9 |
| Priority | Medium |
| Test type | Functional |
| Positive / negative | Positive |
| Preconditions | User is logged out; registered account exists (e.g., created in AUTH-REG-001) |
| Test data | Email: registered email; Password: Password123 |

**Steps**

1. Click "Log in" in the header
2. Enter email and password
3. Check "Remember me"
4. Click "Log in"
5. Close and reopen the browser
6. Open the website

**Expected result:** User is still logged in

**Actual result:** As expected

**Status:** Pass

## AUTH-ACC-001: Edit account information with valid data

| Field | Value |
| --- | --- |
| Feature | Account management |
| Checklist ref | 1.3.1 |
| Priority | Medium |
| Test type | Functional |
| Positive / negative | Positive |
| Preconditions | User is logged in with a dedicated account (the email is changed by this case) |
| Test data | Gender: Male; First name: Firstname1; Last name: Lastname2; New email: firstname.lastname+&lt;timestamp&gt;@example.com |

**Steps**

1. Click the account email in the header
2. Edit gender, first name, last name and email
3. Click "Save"
4. Log out and log in with the new email
5. Log out and try to log in with the old email

**Expected result:** Account information is updated; user can log in with the new email and cannot log in with the old email

**Actual result:** As expected

**Status:** Pass

## AUTH-ACC-002: Edit email to an already registered email

| Field | Value |
| --- | --- |
| Feature | Account management |
| Checklist ref | 1.3.2 |
| Priority | High |
| Test type | Validation |
| Positive / negative | Negative |
| Preconditions | User is logged in; a second registered account exists and its email is used in this case |
| Test data | New email: email of the second account |

**Steps**

1. Click the account email in the header
2. Enter the email of the second account in the email field
3. Click "Save"

**Expected result:** Account information is not updated; "The e-mail address is already in use" message is displayed

**Actual result:** As expected

**Status:** Pass

## AUTH-ACC-003: Change password with valid data

| Field | Value |
| --- | --- |
| Feature | Account management |
| Checklist ref | 1.3.4 |
| Priority | High |
| Test type | Functional |
| Positive / negative | Positive |
| Preconditions | User is logged in with a dedicated account (the password is changed by this case) |
| Test data | Old password: Password123; New password: 123456; Confirm password: 123456 |

**Steps**

1. Click the account email in the header
2. Click "Change password" in the "My account" menu
3. Enter old password, new password and confirmation
4. Click "Change password"
5. Log out
6. Log in with the new password
7. Log out
8. Try to log in with the old password

**Expected result:** Password is changed; "Password was changed" message is displayed; user can log in with the new password; the old password is rejected

**Actual result:** Password was changed; "Password was changed" message was displayed; user stayed logged in. After logging out, login with the new password succeeded and the old password was rejected

**Status:** Pass

## AUTH-ACC-004: Change password with a wrong old password

| Field | Value |
| --- | --- |
| Feature | Account management |
| Checklist ref | 1.3.5 |
| Priority | High |
| Test type | Security |
| Positive / negative | Negative |
| Preconditions | User is logged in; account password is Password123 |
| Test data | Old password: WrongOldPassword1; New password: 123456; Confirm password: 123456 |

**Steps**

1. Click the account email in the header
2. Click "Change password" in the "My account" menu
3. Enter the wrong old password, new password and confirmation
4. Click "Change password"

**Expected result:** Password is not changed; "Old password doesn't match" message is displayed

**Actual result:** As expected

**Status:** Pass

## AUTH-ACC-005: Change password to the same password

| Field | Value |
| --- | --- |
| Feature | Account management |
| Checklist ref | 1.3.6 |
| Priority | Low |
| Test type | Validation |
| Positive / negative | Negative |
| Preconditions | User is logged in; account password is Password123 |
| Test data | Old password: Password123; New password: Password123; Confirm password: Password123 |

**Steps**

1. Click the account email in the header
2. Click "Change password" in the "My account" menu
3. Enter old password, new password and confirmation
4. Click "Change password"

**Expected result:** Password is not changed; the application rejects a new password identical to the old one

**Actual result:** Password is changed; "Password was changed" message is displayed

**Status:** Fail · **Defect:** [DEF-003](../defects.md#def-003)

## AUTH-ACC-006: Add an address

| Field | Value |
| --- | --- |
| Feature | Account management |
| Checklist ref | 1.3.9 |
| Priority | Medium |
| Test type | Functional |
| Positive / negative | Positive |
| Preconditions | User is logged in |
| Test data | First name: firstname; Last name: lastname; Email: firstname.lastname@example.com; Company: company; Country: Georgia; State/province: Other (Non US); City: city; Address 1: address1; Address 2: address2; ZIP/postal code: zipcode; Phone number: 123456789; Fax number: 123456789 |

**Steps**

1. Click the account email in the header
2. Click "Addresses" in the "My account" menu
3. Click "Add new"
4. Fill in all fields
5. Click "Save"

**Expected result:** Address is added and displayed in "Addresses"

**Actual result:** As expected

**Status:** Pass

## AUTH-ACC-007: Edit an address

| Field | Value |
| --- | --- |
| Feature | Account management |
| Checklist ref | 1.3.9 |
| Priority | Medium |
| Test type | Functional |
| Positive / negative | Positive |
| Preconditions | User is logged in; an address exists in "Addresses" |
| Test data | First name: newfirstname; Last name: newlastname; Email: newfirstname.newlastname@example.com; Company: newcompany; Country: United States; State/province: Alabama; City: newcity; Address 1: newaddress1; Address 2: newaddress2; ZIP/postal code: newzipcode; Phone number: 987654321; Fax number: 987654321 |

**Steps**

1. Click the account email in the header
2. Click "Addresses" in the "My account" menu
3. Click "Edit" on the address
4. Change all fields
5. Click "Save"

**Expected result:** Address is updated and the new values are displayed in "Addresses"

**Actual result:** As expected

**Status:** Pass

## AUTH-ACC-008: Delete an address

| Field | Value |
| --- | --- |
| Feature | Account management |
| Checklist ref | 1.3.9 |
| Priority | Medium |
| Test type | Functional |
| Positive / negative | Positive |
| Preconditions | User is logged in; an address exists in "Addresses" |
| Test data | None |

**Steps**

1. Click the account email in the header
2. Click "Addresses" in the "My account" menu
3. Click "Delete" on the address
4. Confirm the deletion

**Expected result:** Address is deleted and no longer displayed in "Addresses"

**Actual result:** As expected

**Status:** Pass

## AUTH-ACC-009: Open account pages by direct URL while logged out

| Field | Value |
| --- | --- |
| Feature | Access control |
| Checklist ref | 1.3.13 |
| Priority | High |
| Test type | Security |
| Positive / negative | Negative |
| Preconditions | User is logged out |
| Test data | URLs: https://demowebshop.tricentis.com/customer/info; https://demowebshop.tricentis.com/customer/addresses; https://demowebshop.tricentis.com/customer/orders; https://demowebshop.tricentis.com/customer/changepassword |

**Steps**

1. Open one of the URLs in the address bar
2. Repeat for each URL

**Expected result:** Access is denied and the user is redirected to the login page

**Actual result:** As expected

**Status:** Pass

## AUTH-ACC-010: Open another customer's order by direct URL

| Field | Value |
| --- | --- |
| Feature | Access control |
| Checklist ref | 1.3.14 |
| Priority | High |
| Test type | Security |
| Positive / negative | Negative |
| Preconditions | Two registered accounts (A and B); account B has a placed order |
| Test data | Order details URL of account B: https://demowebshop.tricentis.com/orderdetails/&lt;order ID&gt; |

**Steps**

1. Log in as account B, open "Orders", click "Details" and copy the order details URL
2. Log out and log in as account A
3. Open the copied URL in the address bar

**Expected result:** Access is denied; the order details of account B are not displayed

**Actual result:** As expected

**Status:** Pass
