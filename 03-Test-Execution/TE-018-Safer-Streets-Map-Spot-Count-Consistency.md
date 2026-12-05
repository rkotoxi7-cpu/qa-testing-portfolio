# TE-018 – Map Spot Count Consistency During Zooming

**Test Execution ID:** TE-018  
**Test Case ID:** TC-018  
**Project:** Round Robin Solutions – Safer Streets  
**Module:** Map  
**Execution Status:** Failed

### Test Environment
- **Application:** Safer Streets
- **Platform:** Mobile application
- **Location Tested:** Delhi NCR / Delhi area
- **Filter:** Relevant safety-issue filter

### Execution Steps and Results

| Step | Action | Actual Result |
|---|---|---|
| 1 | Open the Safer Streets application | Application opened successfully |
| 2 | Navigate to the Map screen | Map screen displayed |
| 3 | Select a safety-issue filter | Filter was applied |
| 4 | Navigate to an area containing reported spots | Reported locations appeared on the map |
| 5 | Observe the spot count and visible markers | The displayed count did not consistently match the visible markers |
| 6 | Zoom in on the map | The counter showed 5 spots while only 2 markers were visible in the recorded instance |
| 7 | Zoom out on the map | The displayed count and markers changed inconsistently |
| 8 | Repeat zooming actions | The count varied during repeated zooming |

### Expected Result
The map should accurately display the number of reported locations represented by the visible markers. The count and markers should remain consistent when zooming in and out.

### Actual Result
The spot count and visible location markers did not consistently match. During the recorded test, the counter displayed 5 spots while only 2 markers were visible. The displayed count also changed inconsistently during repeated zooming.

### Final Result
**FAILED**

The observed behaviour does not meet the expected result.

### Evidence
[View Test Execution Recording](https://github.com/user-attachments/assets/718702ed-241b-405b-89ed-fdb37a882447)

### Related Bug Report
BR-025 – Map Spot Count Does Not Match Displayed Locations
