# BR-019: Achievement Notifications Appear Before Corresponding Player Actions

- **Game / Application:** Call of Duty: Mobile (CODM)
- **Feature:** Multiplayer / Impact Gameplay / Achievement Notifications
- **Platform:** Android
- **Category:** Functional / Synchronization
- **Status:** Observed – Not Reported

## Bug Description

During post-match Impact Gameplay, achievement notifications appear before the player performs the corresponding actions that earn them.

The notifications are displayed ahead of the gameplay actions instead of appearing after those actions occur, resulting in a synchronization mismatch between the gameplay sequence and achievement notifications.

## Steps to Reproduce

1. Open Call of Duty: Mobile.
2. Enter a Multiplayer match.
3. Participate in the match and perform actions that trigger achievement or medal notifications.
4. Complete the match.
5. Open the post-match Impact Gameplay recording.
6. Observe the timing of achievement notifications in relation to the corresponding player actions.

## Actual Result

Achievement notifications appear before the corresponding player actions are performed in the Impact Gameplay recording.

## Expected Result

Achievement notifications should appear after the player performs the corresponding actions that earn them.

## Frequency

Observed in the recorded gameplay.

## Evidence

[Watch Impact Gameplay Recording](https://github.com/user-attachments/assets/ca15945f-81bc-4c3f-ae19-d1fd569a95f5)

## Additional Notes

A possible server-side synchronization issue is suspected. However, the exact root cause has not been confirmed.
