# TC-016: Verify Automatic Character Movement After Respawning

- **Test Case ID:** TC-016
- **Test Scenario:** Verify that the character does not move automatically after respawning without player movement input.
- **Application:** BGMI Air
- **Feature:** Character Movement / Respawning
- **Test Type:** Functional Testing

## Preconditions

- BGMI Air is installed and accessible.
- The player can enter a match.
- Movement controls are available and functioning.

## Test Steps

1. Open BGMI Air and enter a match.
2. Allow the character to be eliminated.
3. Wait for the character to respawn.
4. Do not touch or operate the movement joystick after respawning.
5. Observe the character's movement.
6. If necessary, adjust the camera view without providing movement input.
7. Check whether the character moves automatically without player input.

## Test Data

- Application: BGMI Air
- Action: Character elimination and respawn
- Player movement input after respawn: None
- Camera input: Permitted

## Expected Result

After respawning, the character should remain stationary until the player provides movement input. Camera adjustments alone should not cause character movement.
