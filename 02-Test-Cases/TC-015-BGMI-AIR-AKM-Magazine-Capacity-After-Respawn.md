# TC-015: Verify AKM Magazine Capacity After Respawning and Reloading

- **Test Case ID:** TC-015
- **Test Scenario:** Verify that the AKM magazine does not exceed its configured capacity after respawning and reloading in TDM.
- **Application:** BGMI Air
- **Feature:** TDM / AKM / Ammunition Management
- **Test Type:** Functional Testing

## Preconditions
- BGMI Air is installed and accessible.
- The player has selected an AKM loadout with an Extended Magazine.
- The configured magazine capacity is 40 rounds.
- Sufficient reserve ammunition is available.
- The player can participate in a TDM match.

## Test Steps
1. Open BGMI Air and enter a TDM match.
2. Equip the AKM with the configured 40-round magazine.
3. Verify that the magazine contains 40 rounds.
4. Die and respawn.
5. Fire two bullets after respawning.
6. Verify that the magazine contains 38 rounds.
7. Reload the AKM using available reserve ammunition.
8. Observe the magazine and reserve ammunition counts.
9. Check whether the magazine exceeds its configured capacity.

## Test Data
- Weapon: AKM
- Configured magazine capacity: 40 rounds
- Initial ammunition: 40/120
- Ammunition after firing two bullets: 38/120

## Expected Result
After reloading, the AKM magazine should contain a maximum of 40 rounds. It should not exceed its configured magazine capacity.
