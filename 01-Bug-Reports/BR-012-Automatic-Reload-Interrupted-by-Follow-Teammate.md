# BR-012: Automatic Reload Interrupted by Follow Teammate Feature

- **Game / Application:** Garena Free Fire
- **Game Mode / Feature:** Battle Royale – Automatic Reload / Follow Teammate
- **Platform:** Android
- **Category:** Gameplay / Functional
- **Status:** Observed – Not Reported

## Bug Description

When the weapon's magazine becomes empty and the player activates Follow Teammate, the character repeatedly switches between the reload and follow animations. The reload process does not complete while the Follow Teammate feature remains active.

## Steps to Reproduce

1. Enter a Battle Royale match with at least one teammate nearby.
2. Equip a weapon with a loaded magazine.
3. Fire until the weapon's magazine becomes empty.
4. Activate Follow Teammate while automatic reload is triggered.
5. Observe the character's behaviour.

## Actual Result

The character repeatedly switches between the reload and follow animations without completing the reload. This behaviour continues until the Follow action is interrupted or cancelled.

## Expected Result

The weapon should reload successfully without being interrupted by the Follow Teammate feature. The character should continue following the selected teammate once reloading is complete.

## Frequency

Observed during the test execution. 

## Evidence

[Watch Gameplay Recording](https://github.com/user-attachments/assets/8f0f3d7f-8d66-41a0-a182-f7b4f61ff7e2)
