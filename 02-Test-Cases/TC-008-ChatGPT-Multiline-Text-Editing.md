# TC-008: Verify Character Deletion in Existing Multiline Text

- **Test Case ID:** TC-008
- **Test Scenario:** Verify correct character deletion and cursor positioning when editing existing multiline text in ChatGPT.
- **Application:** ChatGPT
- **Feature:** Message Composer / Text Editing
- **Test Type:** Functional Testing

## Preconditions
- ChatGPT is accessible.
- The message composer is available.
- Existing multiline text is available to paste into the message composer.

## Test Steps
1. Open ChatGPT.
2. Paste existing multiline text into the message composer.
3. Leave some blank spaces or lines after the existing text.
4. Type a new sentence, such as "I found a bug in JAIN student portal."
5. Place the cursor within the newly typed sentence.
6. Press Backspace to delete characters.
7. Observe the deleted characters, cursor position, and the text in the previous paragraph.

## Test Data
- Existing multiline text.
- Additional sentence: "I found a bug in JAIN student portal."

## Expected Result
Backspace should delete only the characters immediately before the cursor. The remaining text should retain its original position and formatting. Characters should not unexpectedly appear in or merge with the previous paragraph.
