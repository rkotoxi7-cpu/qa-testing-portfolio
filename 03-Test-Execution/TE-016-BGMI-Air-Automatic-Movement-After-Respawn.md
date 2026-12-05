# TE-016: Automatic Character Movement After Respawning

- **Test Case ID:** TC-016
- **Application:** BGMI Air
- **Test Environment:** Android

## Expected Result

After respawning, the character should remain stationary until the player provides movement input. Camera adjustments alone should not cause character movement.

## Actual Result

After respawning, the character automatically starts moving without any movement joystick input. The movement continues until another action interrupts it. Camera adjustments do not account for the character's movement.

## Execution Status

**FAIL**

## Evidence

[View Gameplay Evidence](https://github.com/user-attachments/assets/cf957abc-17c5-4956-9f15-f6c0b93620b6)
