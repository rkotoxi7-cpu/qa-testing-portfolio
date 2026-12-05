# TC-014: Verify Kill Milestone Counting After Enemy K9 Unit Elimination

- **Test Case ID:** TC-014
- **Test Scenario:** Verify that eliminating an enemy K9 Unit does not incorrectly contribute towards player kill milestones.
- **Application:** Call of Duty: Mobile (CODM)
- **Feature:** Multiplayer / K9 Unit / Kill Milestones
- **Test Type:** Functional Testing

## Preconditions
- Call of Duty: Mobile is installed and accessible.
- The player can participate in a Multiplayer match.
- The player's K9 Unit is available.
- An enemy K9 Unit can appear during the match.
- The Bloodthirsty milestone requires five enemy player eliminations without dying.

## Test Steps
1. Open Call of Duty: Mobile.
2. Enter a Multiplayer match.
3. Activate the player's K9 Unit.
4. Allow the K9 Unit to eliminate enemy players.
5. Observe the number of enemy players eliminated by the player's K9 Unit.
6. Allow an enemy K9 Unit to approach.
7. Eliminate the enemy K9 Unit.
8. Observe whether a kill milestone achievement, such as Bloodthirsty, is triggered.
9. Check whether the achievement is incorrectly triggered despite the player not meeting the required enemy-player elimination condition.

## Test Data
- Player-controlled K9 Unit.
- Enemy K9 Unit.
- Enemy player eliminations.
- Bloodthirsty kill milestone.

## Expected Result
Eliminating an enemy K9 Unit should not count as an enemy player elimination or contribute towards player kill milestones. The Bloodthirsty achievement should only be triggered when the player fulfils its required enemy-player elimination condition.
