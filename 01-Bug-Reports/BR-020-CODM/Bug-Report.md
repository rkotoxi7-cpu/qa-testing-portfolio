# BR-020: Enemy Player Model Intermittently Becomes Invisible in Impact Gameplay

- **Game / Application:** Call of Duty: Mobile (CODM)
- **Feature:** Multiplayer / Impact Gameplay
- **Platform:** Android
- **Category:** Visual / Rendering
- **Status:** Observed – Not Reported

## Bug Description

During post-match Impact Gameplay, enemy player models intermittently become invisible while the gameplay recording continues.

The issue does not occur consistently. It has been observed that rapid player movements may be associated with the enemy becoming invisible, although this possible triggering condition has not been confirmed.

## Steps to Reproduce

1. Open Call of Duty: Mobile.
2. Enter and complete a Multiplayer match.
3. Open the post-match Impact Gameplay recording.
4. Observe enemy players during the gameplay sequence.
5. Pay attention to enemy visibility during rapid player movements.
6. Check whether any enemy player model unexpectedly becomes invisible.

## Actual Result

An enemy player model intermittently becomes invisible during the Impact Gameplay recording.

## Expected Result

Enemy player models should remain properly visible throughout the Impact Gameplay recording, including during rapid player movements.

## Frequency

Intermittent. The issue does not occur consistently.

## Additional Notes

Rapid player movement is a suspected triggering condition, but the exact cause has not been confirmed. The underlying rendering or synchronization mechanism is unknown.



## Evidence

[Watch Impact Gameplay Recording](https://github.com/user-attachments/assets/cfdca3d6-5bc5-48f0-8900-8f766b478952)
