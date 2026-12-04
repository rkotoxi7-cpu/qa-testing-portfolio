# TC-010: Verify Win Streak Reset After Match Defeat

- **Test Case ID:** TC-010
- **Test Scenario:** Verify that the multiplayer win streak resets after losing a match.
- **Application:** Call of Duty: Mobile (CODM)
- **Feature:** Multiplayer / Win Streak
- **Test Type:** Functional Testing

## Preconditions
- Call of Duty: Mobile is installed and accessible.
- The player has an active multiplayer win streak.
- The player can participate in multiplayer matches.

## Test Steps
1. Open Call of Duty: Mobile.
2. Navigate to the Multiplayer section.
3. Check the current win streak displayed in the upper bar.
4. Play a multiplayer match.
5. Lose the match.
6. Return to the multiplayer screen.
7. Check the displayed win streak.
8. Play another multiplayer match and win.
9. Check the win streak again.

## Test Data
An active multiplayer win streak and subsequent match results (Defeat and Victory).

## Expected Result
The win streak should reset to zero after a match defeat. If the player wins the next match, the win streak should increase to one.
