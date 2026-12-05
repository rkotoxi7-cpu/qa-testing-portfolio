# TC-017: Verify Conversation Continuity Across Devices After Context Window Limit

- **Test Case ID:** TC-017
- **Test Scenario:** Verify whether a conversation displaying a context-window-full message on one device can continue on another device and synchronize the new messages.
- **Application:** ChatGPT
- **Feature:** Conversation Synchronization / Context Window
- **Test Type:** Functional Testing

## Preconditions

- ChatGPT is accessible on an Android device and a Windows laptop.
- The same ChatGPT account is signed in on both devices.
- The same conversation is accessible on both devices.
- The Android conversation displays the "Context window full" message.

## Test Steps

1. Open the conversation on the Android ChatGPT app.
2. Verify that the conversation displays the "Context window full" message.
3. Open ChatGPT on a Windows laptop using the same account.
4. Access the same conversation.
5. Submit a new prompt in that conversation.
6. Observe whether ChatGPT generates a response on the Windows laptop.
7. Return to the Android ChatGPT app.
8. Check whether the newly submitted prompt and generated response synchronize to the mobile conversation.
9. Observe whether the mobile interface still displays the context-window-full message.

## Test Data

- Mobile device: Android
- Desktop device: Windows laptop
- Account: Same ChatGPT account on both devices
- Conversation: Same conversation on both devices

## Expected Result

The context-limit status should be consistent across devices. If the conversation cannot accept further messages, the interface should communicate that restriction consistently rather than displaying conflicting states across devices.
