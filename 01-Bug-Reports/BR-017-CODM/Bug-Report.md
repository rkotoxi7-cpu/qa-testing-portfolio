# BR-017: Win Streak Does Not Reset After Match Defeat

- **Game / Application:** Call of Duty: Mobile (CODM)
- **Feature:** Multiplayer / Win Streak
- **Platform:** Android
- **Category:** Functional / Game Statistics
- **Status:** Observed – Not Reported

## Bug Description

The Multiplayer win streak does not reset after losing a match. Even after multiple defeats, the upper bar continues displaying the previous win streak. When the player wins another match, the displayed streak increases instead of restarting from one.

## Steps to Reproduce

1. Open Call of Duty: Mobile.
2. Navigate to the Multiplayer section.
3. Build an active multiplayer win streak.
4. Play a multiplayer match and lose.
5. Return to the Multiplayer screen.
6. Check the displayed win streak.
7. Repeat the process across multiple matches.
8. Win another multiplayer match.
9. Observe the displayed win streak.

## Actual Result

The win streak remains unchanged after multiple match defeats. After winning another match, the displayed win streak increases instead of resetting.

## Expected Result

The win streak should reset after a match defeat. The next victory should start a new win streak at one.

## Frequency

Observed multiple times. The issue is still recurring and reproducible.

## Evidence

[Watch Bug Recording](https://github.com/user-attachments/assets/5751f6fe-142f-428c-996f-cfccc842699f)
