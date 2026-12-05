# AKM Magazine Exceeds Configured Capacity After Reloading Following Respawn

- **Game / Application:** BGMI Air
- **Game Mode / Feature:** TDM / AKM / Ammunition Management
- **Platform:** Android
- **Category:** Functional / Ammunition Management
- **Status:** Observed – Not Reported

## Bug Description

In BGMI Air TDM, the AKM loadout is configured with a 40-round magazine. After respawning and performing an action such as firing ammunition, reloading can cause the magazine to exceed its configured capacity.

For example, after firing two rounds, the ammunition count is 38/120. After reloading, it changes to 41/117 instead of the expected 40/118.

## Steps to Reproduce

1. Enter a TDM match in BGMI Air.
2. Equip the AKM with the configured 40-round magazine.
3. Die and respawn.
4. Immediately perform an action after respawning, such as firing ammunition.
5. Attempt to reload the AKM.
6. Observe the magazine and reserve ammunition counts.

## Actual Result

The AKM magazine intermittently exceeds its configured capacity after reloading. In the recorded instance, the ammunition count changed from **38/120 to 41/117**.

## Expected Result

The AKM magazine should never exceed its configured 40-round capacity. After reloading, it should contain a maximum of 40 rounds, with the reserve ammunition adjusted accordingly.

## Frequency

Intermittently reproducible. Observed approximately 4–5 times during normal gameplay and exploratory testing.

## Verification Notes

- The AKM loadout used in this observation is configured for a maximum magazine capacity of 40 rounds.
- The recorded result of 41 rounds exceeds that configured capacity.
- The issue can be cross-checked against the AKM's magazine configuration, in-game weapon information, and applicable BGMI ammunition mechanics.
- The ammunition count changing from 38/120 to 41/117 indicates that three rounds were transferred into the magazine despite only two rounds being required to refill it.

## Evidence

[View Gameplay Evidence](https://github.com/user-attachments/assets/28bb08a2-9bee-4969-a897-3f1eea8192e2)
