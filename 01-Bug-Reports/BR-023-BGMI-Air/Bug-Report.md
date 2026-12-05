# Character Moves Automatically After Respawning Without Player Input

- **Game / Application:** BGMI Air
- **Game Mode / Feature:** Character Movement / Respawning
- **Platform:** Android
- **Category:** Functional / Character Movement
- **Status:** Observed – Not Reported

## Bug Description

After the character is eliminated and respawns in BGMI Air, the character automatically starts moving without any movement input from the player.

The movement continues even though the movement joystick is not being operated. It stops only after another action interrupts the movement.

Camera adjustments may be performed during this behaviour, but they do not represent character movement input.

## Steps to Reproduce

1. Enter a match in BGMI Air.
2. Allow the character to be eliminated.
3. Wait for the character to respawn.
4. Do not provide any movement joystick input.
5. Observe the character's movement after respawning.
6. Adjust the camera if necessary without touching the movement joystick.
7. Observe whether the character continues moving automatically.
8. Perform another action and check whether the automatic movement stops.

## Actual Result

The character automatically moves after respawning without player movement input. The movement continues until another action interrupts it.

## Expected Result

The character should remain stationary after respawning until the player provides movement input. Camera adjustments alone should not cause character movement.

## Frequency

Observed during normal gameplay.

## Evidence

[View Gameplay Evidence](https://github.com/user-attachments/assets/cf957abc-17c5-4956-9f15-f6c0b93620b6)

## Related Test Execution

TE-016 – Automatic Character Movement After Respawning
