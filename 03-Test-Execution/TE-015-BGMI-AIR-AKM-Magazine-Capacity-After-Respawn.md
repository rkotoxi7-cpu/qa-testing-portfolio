# TE-015: AKM Magazine Capacity After Respawn and Reload

- **Test Case ID:** TC-015
- **Application:** BGMI
- **Test Environment:** Android (device and OS version not recorded)
- **Expected Result:** After reloading, the AKM magazine should contain a maximum of 40 rounds, with 118 rounds remaining in reserve.

## Actual Result

After respawning, two rounds were fired, reducing the ammunition count from 40/120 to 38/120.

After reloading, the ammunition count changed to **41/117** instead of the expected **40/118**. The magazine contained one round more than its configured capacity.

## Execution Status

**FAIL**

## Evidence

[View Test Execution Video](https://github.com/user-attachments/assets/28bb08a2-9bee-4969-a897-3f1eea8192e2)

**Evidence Filename:** `TE-015-BGMI-AKM-Magazine-Capacity-After-Respawn.mp4`

## Related Bug Report

BR-022
