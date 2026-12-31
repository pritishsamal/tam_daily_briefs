# tam_daily_briefs

## NS-1: New registration test scenarios (Simply Travel)

Expected results are assumed and need product confirmation. Test data is illustrative.

| ID | Area | Scenario | Type | Priority |
|---|---|---|---|---|
| TS31 | Mobile | An already registered mobile number is rejected | Negative | Medium |
| TS32 | Entry | Closing a part-filled form and reopening it shows default values and creates no account | UI | Medium |
| TS33 | Email | Leading and trailing spaces in the email are trimmed | Positive | Medium |
| TS34 | Registration | Correcting rejected fields clears the errors and registration succeeds | Positive | High |
| TS35 | Password | First login with the password in a different letter case is rejected | Negative | High |
| TS36 | After submit | Browser Back and resubmit after success creates no second account | Negative | Medium |
| TS37 | Password | Editing Password after Confirm Password matches is caught as a mismatch | Negative | Medium |

### Test case details

| ID | Preconditions | Steps and test data | Expected result |
|---|---|---|---|
| TS31 | An account exists with mobile +1 202 555 0143 | Fill all required fields with a new email and that mobile number, then select Register | No account is created; the mobile field shows an already-registered error |
| TS32 | Visitor is on the home page | Open the form, enter name and email, change Travel Frequency, close with X, reopen Signup | Fields are empty and defaults are restored; no account exists for that email |
| TS33 | qa.trim@example.com is not registered | Enter the email with two spaces before and after, fill other fields validly, register, then log in without the spaces | Account is created with the trimmed email and login succeeds |
| TS34 | Register Account form is open | Enter email qa.fix@ and a mismatched Confirm Password, select Register, correct both, select Register again | First attempt shows errors and creates nothing; errors clear and the second attempt creates the account |
| TS35 | A new account was just registered with password Travel@2026 | Log in with the same email and password travel@2026 | Login is rejected; the exact password still works |
| TS36 | Registration has just succeeded | Select browser Back, then select Register again if the form is shown | No second account is created; a resubmit is rejected as already registered |
| TS37 | Form is filled with matching passwords Travel@2026 | Change Password to Travel@2027 and select Register | No account is created; a mismatch error is shown |
