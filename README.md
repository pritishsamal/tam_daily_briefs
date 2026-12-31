# tam_daily_briefs

## NS-4: James bond test

Simply Travel registration test cases

Project: Nixon Scrum   |   Sprint: NS Sprint 1   |   Priority: Highest   |   Status: To Do  
Reporter: TAM_pritish   |   Blocked by: NS-3  
Updated 31 Dec 2026: added TS31 to TS37  

### Story

**Summary:** Create test cases for new user registration on Simply Travel

**Issue type:** Story

**User story:** As a QA engineer, I want test cases covering the Simply Travel sign-up flow, so that registration defects are caught before users hit them.

**Description:** A visitor on [simply-travel.testsigma.com](http://simply-travel.testsigma.com/) selects Login or Sign Up, chooses Signup, completes the Register Account form and selects Register. The form states that the user must then log in to continue.

### Scope

**In scope**

- Home page entry point and the Login or Signup popup
- All Register Account fields, defaults and buttons
- Profile picture upload and removal
- Registration result, and first login with the new account

**Out of scope:** flight search and booking, password recovery, and detailed login testing.

### Acceptance criteria

1. Every scenario below has at least one test case with preconditions, steps, test data and expected result.
2. Given a visitor on the home page, when they select Login or Sign Up, then a popup offers Login and Signup.
3. Given the popup, when they select Signup, then the Register Account form opens with its default values.
4. Given valid data in all required fields, when they select Register, then the account is created and they can log in.
5. Given missing or invalid data, when they select Register, then no account is created and the field errors are shown.
6. Each case is tagged positive, negative or UI, and given a priority.

### Test scenarios

Expected behaviour that the screenshots don’t show is assumed and needs product confirmation.

| ID | Area | Scenario | Type | Priority |
|---|---|---|---|---|
| TS01 | Entry | Login or Sign Up opens the popup with both options | Positive | High |
| TS02 | Entry | Signup opens the Register Account form | Positive | High |
| TS03 | Entry | Close (X) on the popup and form returns to the home page | UI | Medium |
| TS04 | Defaults | DOB 01/01/2000, US flag, Only Vacation and Air Asia are preset | UI | Low |
| TS05 | Registration | Register with all fields valid | Positive | High |
| TS06 | Registration | Register with required fields only, no passport or picture | Positive | High |
| TS07 | Registration | Submit an empty form | Negative | High |
| TS08 | Registration | Leave each required field blank in turn | Negative | High |
| TS09 | Name | Spaces only, digits, symbols, very long values, non-Latin names | Negative | Medium |
| TS10 | Email | Invalid formats are rejected | Negative | High |
| TS11 | Email | An already registered email is rejected, ignoring letter case | Negative | High |
| TS12 | Mobile | Country selector changes the code and validation | Positive | Medium |
| TS13 | Mobile | Letters, too few digits and too many digits are rejected | Negative | High |
| TS14 | Date of birth | Invalid dates such as 30 Feb, and leap-day handling | Negative | Medium |
| TS15 | Date of birth | Future date and minimum age limit | Negative | Medium |
| TS16 | Passport | Valid value accepted; invalid characters or length rejected | Negative | Medium |
| TS17 | Preferences | Travel Frequency and Airline allow one choice each | Positive | Medium |
| TS18 | Preferences | Class and Food allow none, one or several choices | Positive | Medium |
| TS19 | Preferences | Conflicting food choices, such as Vegan with Non-Veg | Negative | Low |
| TS20 | Password | Minimum length and complexity rules are enforced | Negative | High |
| TS21 | Password | Mismatched Confirm Password is rejected | Negative | High |
| TS22 | Password | Both password fields mask the input | UI | High |
| TS23 | Picture | Upload a supported image; file name is shown | Positive | Medium |
| TS24 | Picture | Unsupported type, oversized or corrupt file is rejected | Negative | Medium |
| TS25 | Picture | Remove clears the file; with no file it does nothing | UI | Low |
| TS26 | After submit | Success message appears and the new account can log in | Positive | High |
| TS27 | After submit | Double-clicking Register creates only one account | Negative | Medium |
| TS28 | After submit | Server or network failure shows an error and keeps input | Negative | Medium |
| TS29 | Security | Script and SQL injection strings in text fields are handled safely | Negative | High |
| TS30 | Usability | Keyboard navigation, labels, small screens and major browsers | UI | Medium |
| TS31 | Mobile | An already registered mobile number is rejected (new) | Negative | Medium |
| TS32 | Entry | Closing a part-filled form and reopening it shows default values and creates no account (new) | UI | Medium |
| TS33 | Email | Leading and trailing spaces in the email are trimmed (new) | Positive | Medium |
| TS34 | Registration | Correcting rejected fields clears the errors and registration succeeds (new) | Positive | High |
| TS35 | Password | First login with the password in a different letter case is rejected (new) | Negative | High |
| TS36 | After submit | Browser Back and resubmit after success creates no second account (new) | Negative | Medium |
| TS37 | Password | Editing Password after Confirm Password matches is caught as a mismatch (new) | Negative | Medium |

### Test case details for the new scenarios

Expected results are assumed and need product confirmation. Test data is illustrative.

| ID | Preconditions | Steps and test data | Expected result |
|---|---|---|---|
| TS31 | An account exists with mobile +1 202 555 0143 | Fill all required fields with a new email and that mobile number, then select Register | No account is created; the mobile field shows an already-registered error |
| TS32 | Visitor is on the home page | Open the form, enter name and email, change Travel Frequency, close with X, reopen Signup | Fields are empty and defaults are restored; no account exists for that email |
| TS33 | qa.trim@example.com is not registered | Enter the email with two spaces before and after, fill other fields validly, register, then log in without the spaces | Account is created with the trimmed email and login succeeds |
| TS34 | Register Account form is open | Enter email qa.fix@ and a mismatched Confirm Password, select Register, correct both, select Register again | First attempt shows errors and creates nothing; errors clear and the second attempt creates the account |
| TS35 | A new account was just registered with password Travel@2026 | Log in with the same email and password travel@2026 | Login is rejected; the exact password still works |
| TS36 | Registration has just succeeded | Select browser Back, then select Register again if the form is shown | No second account is created; a resubmit is rejected as already registered |
| TS37 | Form is filled with matching passwords Travel@2026 | Change Password to Travel@2027 and select Register | No account is created; a mismatch error is shown |

### Open questions and observed issues

**Confirm with product**

- Which fields are required? Only Passport Number is marked optional.
- What are the password rules, minimum age, and allowed picture types and size?
- Can an email or mobile number be used on more than one account? (TS31 assumes a mobile number cannot.)

**Seen in the screenshots, possible defects to log separately**

- Departure defaults to 18 Nov 2026, although the screenshot was taken on 22 Dec 2026.
- The food option reads “Eggean”; “Eggetarian” may be intended.
- “Remove” appears while no file is chosen.
