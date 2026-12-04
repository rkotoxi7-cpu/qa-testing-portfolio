# TC-006: Verify CAPTCHA Validation After Automatic Logout

- **Test Case ID:** TC-006
- **Test Scenario:** Verify CAPTCHA validation when the login page reappears after automatic logout.
- **Application:** JAIN Chain Student Portal
- **Feature:** Login / CAPTCHA Validation

## Preconditions

- The user has valid student portal login credentials.
- The student portal is accessible.
- A CAPTCHA is displayed on the login page.

## Test Steps

1. Open the JAIN Chain Student Portal.
2. Enter the correct email address and password.
3. Enter the CAPTCHA displayed on the login page.
4. Log in successfully.
5. Navigate to the attendance section and check attendance.
6. Exit the portal.
7. Return to the portal after some time.
8. Observe the login page after automatic logout.
9. Enter the login credentials and the displayed CAPTCHA.
10. Observe the CAPTCHA validation response.

## Test Data

- Valid student email address.
- Valid student password.
- CAPTCHA displayed on the login page.

## Expected Result

After automatic logout, the login page should display a fresh CAPTCHA. The currently displayed CAPTCHA should be accepted when entered correctly along with valid login credentials.
