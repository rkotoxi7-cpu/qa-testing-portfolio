# TE-017 – ChatGPT Context Limit Across Devices

- **Test Case ID:** TC-017
- **Application:** ChatGPT
- **Test Environment:** Android ChatGPT application and ChatGPT website on Windows laptop.

## Expected Result

The conversation's context-limit status should behave consistently across devices. If the conversation reaches its context limit, users should not be able to continue sending messages from another device without the limitation being reflected consistently.

## Actual Result

1. Opened the same ChatGPT account and conversation on Android and Windows.
2. The Android application displayed a context-window-full message and disabled the message composer.
3. The Windows website still allowed a new prompt to be submitted.
4. The response generated on Windows successfully appeared in the same conversation on Android, despite the Android application continuing to display the context-limit message.

## Execution Status

**FAIL**

## Evidence

[View Test Execution Recording](https://github.com/user-attachments/assets/ded1084c-4fc7-4103-9f7f-c8ccf9e9d32f)

## Related Bug Report

[BR-024 – Context Window Limit Is Inconsistent Across Devices](../../01-Bug-Reports/BR-024-ChatGPT/Bug-Report.md)
