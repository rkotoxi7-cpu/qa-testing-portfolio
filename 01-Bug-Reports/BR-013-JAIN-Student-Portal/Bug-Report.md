# BR-013: Previously Used CAPTCHA Reappears After Automatic Logout

- **Game / Application:** JAIN Chain Student Portal
- **Feature:** Student Login / CAPTCHA Validation
- **Platform:** Web - Android
- **Category:** Functional / Authentication
- **Status:** Reported

## Bug Description

After the student portal automatically logs out the user, the login page displays the previously used CAPTCHA instead of generating a new one. When the user enters the displayed CAPTCHA along with valid login credentials, the portal rejects it and displays an "Invalid CAPTCHA" error.

## Steps to Reproduce

1. Open the JAIN Chain Student Portal.
2. Enter valid student login credentials and the displayed CAPTCHA.
3. Log in successfully.
4. Navigate to the attendance section.
5. Exit the portal and wait for the session to expire.
6. Return to the portal after automatic logout.
7. Observe the CAPTCHA displayed on the login page.
8. Enter the valid login credentials and the displayed CAPTCHA.
9. Attempt to log in and observe the response.

## Actual Result

The previously used CAPTCHA reappears after automatic logout. When entered again with valid login credentials, the portal displays an "Invalid CAPTCHA" error.

## Expected Result

The portal should generate a fresh CAPTCHA after automatic logout. The newly displayed CAPTCHA should be accepted when entered correctly with valid login credentials.

## Frequency

Observed during test execution.

## Evidence

[Watch Screen Recording](https://github.com/user-attachments/assets/f0df0328-b880-4ab5-a861-122a5faa056c)
