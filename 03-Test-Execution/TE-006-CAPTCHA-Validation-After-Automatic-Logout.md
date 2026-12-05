# TE-006: CAPTCHA Validation After Automatic Logout

- **Test Case ID:** TC-006
- **Application:** JAIN Chain Student Portal
- **Test Environment:** Web – Windows laptop (browser and version not recorded)
- **Expected Result:** After automatic logout, the login page should display a fresh CAPTCHA. The currently displayed CAPTCHA should be accepted when entered correctly along with valid login credentials.
- **Actual Result:** After automatic logout, the portal displayed the previously used CAPTCHA instead of generating a new one. When the same CAPTCHA was entered along with valid login credentials, the portal displayed an "Invalid CAPTCHA" error.
- **Execution Status:** FAIL

## Evidence

[Watch Screen Recording](https://github.com/user-attachments/assets/f0df0328-b880-4ab5-a861-122a5faa056c)
