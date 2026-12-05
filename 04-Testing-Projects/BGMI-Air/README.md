# BGMI Air – Mobile Game Testing Project

## 1. Project Overview

This project documents my independent testing of BGMI Air, focusing on gameplay behaviour, weapon ammunition handling, respawn mechanics, and character movement.

I explored different gameplay scenarios, reproduced unexpected behaviour, and documented the findings using structured test cases, test executions, and bug reports.

## 2. Testing Scope

The testing activities covered:

- Weapon ammunition and magazine capacity.
- Reload behaviour after respawning.
- Character movement after respawning.
- Player input and gameplay behaviour.

## 3. Testing Approach

I used exploratory and functional testing to investigate gameplay behaviour.

The testing process involved:

1. Identifying specific gameplay scenarios.
2. Performing the required in-game actions.
3. Observing the resulting behaviour.
4. Comparing actual behaviour with expected results.
5. Reproducing unexpected behaviour.
6. Documenting findings with supporting evidence.

## 4. Identified Bugs

### BR-022 – Incorrect AKM Ammunition Count After Respawn

After respawning, firing two shots and reloading resulted in an unexpected ammunition count of `41/117` instead of the expected `40/118`.

### BR-023 – Character Moves Automatically After Respawning

After respawning, the character continued moving without any movement input until the movement was interrupted.

## 5. Supporting Documentation

### Test Cases

- [TC-015 – AKM Magazine Capacity After Respawn](../../02-Test-Cases/TC-015-BGMI-AIR-AKM-Magazine-Capacity-After-Respawn.md)
- [TC-016 – Automatic Movement After Respawn](../../02-Test-Cases/TC-016-BGMI-Air-Automatic-Movement-After-Respawn.md)

### Test Executions

- [TE-015 – AKM Magazine Capacity After Respawn](../../03-Test-Execution/TE-015-BGMI-AIR-AKM-Magazine-Capacity-After-Respawn.md)
- [TE-016 – Automatic Movement After Respawn](../../03-Test-Execution/TE-016-BGMI-Air-Automatic-Movement-After-Respawn.md)

### Bug Reports

- [BR-022 – Incorrect AKM Ammunition Count After Respawn](../../01-Bug-Reports/BR-022-BGMI%20AIR/Bug-Report.md)
- [BR-023 – Character Moves Automatically After Respawning](../../01-Bug-Reports/BR-023-BGMI-Air/Bug-Report.md)

**Evidence:** Supporting screenshots and recordings are included in the respective test execution and bug report documents.

## 6. Project Notes

This is an independently performed mobile game testing project. The findings represent issues observed during my testing and do not represent professional employment experience.
