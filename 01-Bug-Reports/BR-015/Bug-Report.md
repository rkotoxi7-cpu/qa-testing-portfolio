# BR-015: Incorrect Character Positioning When Deleting Text in ChatGPT

- **Game / Application:** ChatGPT
- **Feature:** Message Composer / Text Editing
- **Platform:** Android
- **Category:** UI / Text Editing
- **Status:** Observed – Not Reported

## Bug Description

When existing multiline text is pasted into the ChatGPT message composer and additional text is typed after it, pressing Backspace to delete characters can cause characters to appear in unexpected positions or merge with the previous paragraph.

## Steps to Reproduce

1. Open the ChatGPT Android application.
2. Paste existing multiline text into the message composer.
3. Leave some blank spaces or lines after the pasted text.
4. Type a new sentence, such as "I found a bug in JAIN student portal."
5. Place the cursor within the newly typed sentence.
6. Press Backspace to delete characters.
7. Observe the character positioning and surrounding text.

## Actual Result

Characters behave unexpectedly during deletion. They may appear in incorrect positions or merge with the previous paragraph.

## Expected Result

Backspace should delete only the characters immediately before the cursor without changing the position or formatting of other text.

## Frequency

Reproduced successfully 3 times.

## Additional Notes

- The issue was reproduced on Android.
- Testing on the ChatGPT website using Windows did not reproduce the issue.
- iOS has not been tested, so its behaviour is currently unknown.

## Evidence

[Watch Screen Recording](https://github.com/user-attachments/assets/d418e7e5-62be-4252-8ad2-20f528c4288f)
