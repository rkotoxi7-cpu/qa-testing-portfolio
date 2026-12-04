# TC-007: Verify Background Page Scrolling in Subject Attendance Panel

- **Test Case ID:** TC-007
- **Test Scenario:** Verify that scrolling inside the Subject Attendance Details panel does not scroll the background page.
- **Application:** JAIN Chain Student Portal
- **Feature:** Attendance / Subject Attendance Details Panel

## Preconditions
- The user has valid student portal login credentials.
- The student portal is accessible.
- The attendance section contains subject attendance details.

## Test Steps
1. Open the JAIN Chain Student Portal.
2. Log in using valid credentials.
3. Navigate to the attendance section.
4. Open a subject's attendance details panel.
5. Scroll up and down inside the attendance list.
6. Observe the movement of the background page behind the panel.

## Test Data
Subject attendance list containing attendance records.

## Expected Result
Only the attendance list inside the Subject Attendance Details panel should scroll. The background student portal page should remain stationary while scrolling inside the panel.
