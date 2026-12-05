# Context Window Limit Is Inconsistent Across Devices

- **Game / Application:** ChatGPT
- **Game Mode / Feature:** Conversation / Context Window / Cross-Device Synchronization
- **Platform:** Android / Windows
- **Category:** Functional / Synchronization
- **Status:** Observed – Not Reported

## Bug Description

When a conversation reaches the context-window limit on the ChatGPT Android app, the mobile interface displays the "Context window full" notice and does not allow the user to continue that conversation.

However, the same conversation remains usable on the Windows laptop when signed in to the same ChatGPT account.

A new prompt can be submitted successfully from Windows, and ChatGPT generates a response. The newly generated response then synchronizes and appears in the Android conversation, despite the mobile app previously displaying the context-window-full notice.

This results in inconsistent context-limit behaviour between the Android app and Windows client for the same conversation.

## Steps to Reproduce

1. Sign in to the same ChatGPT account on an Android device and a Windows laptop.
2. Open the same conversation on both devices.
3. Reach the context-window limit in the conversation.
4. Observe the "Context window full" notice on the Android app.
5. Open the same conversation on the Windows laptop.
6. Submit a new prompt from Windows.
7. Observe whether ChatGPT generates a response successfully.
8. Return to the Android app.
9. Check whether the newly submitted prompt and generated response appear in the mobile conversation.

## Actual Result

The Android app displays the context-window-full notice, while the Windows client still allows the same conversation to continue.

The newly generated response from Windows subsequently appears in the Android conversation despite the context-limit notice.

## Expected Result

The context-window limit should be enforced consistently across devices accessing the same conversation. A conversation that has reached its context limit should not accept additional messages from another device.

## Frequency

Observed twice. The issue is still reproducible.

## Evidence

[View Gameplay / Bug Evidence](https://github.com/user-attachments/assets/ded1084c-4fc7-4103-9f7f-c8ccf9e9d32f)

## Related Test Execution

TE-017 – Context Limit State Across Devices
