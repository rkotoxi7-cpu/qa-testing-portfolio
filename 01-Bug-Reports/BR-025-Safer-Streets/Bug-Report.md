# BR-025 – Map Spot Count Does Not Match Displayed Locations

**Bug ID:** BR-025  
**Project:** Round Robin Solutions – Safer Streets  
**Module:** Map  
**Severity:** Medium  
**Priority:** Medium  
**Status:** Open

### 1. Bug Summary
The spot count displayed on the Map screen does not consistently match the number of visible location markers when zooming in and out.

### 2. Description
While exploring reported locations on the Map screen with a safety-issue filter applied, the displayed spot count became inconsistent with the number of visible markers.

During the recorded test, the counter displayed 5 spots while only 2 location markers were visible. Repeated zooming in and out caused the displayed count and markers to change inconsistently.

This makes it difficult for users to determine how many reported locations are actually represented on the map.

### 3. Preconditions
- Safer Streets application is accessible.
- The user can access the Map screen.
- Multiple reported locations are available in the selected area.
- A safety-issue filter can be applied.

### 4. Steps to Reproduce

1. Open the Safer Streets application.
2. Navigate to the Map screen.
3. Select a safety-issue filter.
4. Navigate to an area containing multiple reported locations.
5. Observe the displayed spot count and visible location markers.
6. Zoom in on the map.
7. Compare the displayed count with the visible markers.
8. Zoom out and repeat the observation.
9. Repeat the zooming actions to check whether the inconsistency occurs again.

### 5. Expected Result
The displayed spot count should accurately represent the reported locations shown on the map for the selected filter and visible area.

The count and location markers should update consistently when the user zooms in or out.

### 6. Actual Result
The displayed spot count does not consistently match the visible location markers.

In the recorded instance, the counter displayed 5 spots while only 2 markers were visible. The count and displayed markers also changed inconsistently during repeated zooming.

### 7. Reproducibility
Observed during the recorded test and repeated zooming actions.

### 8. Impact
- Users may receive an inaccurate impression of how many reported locations are visible.
- Users may have difficulty identifying and reviewing reported safety concerns.
- The reliability of the map's location information may be affected.

### 9. Supporting Evidence
**Screen Recording:** [View Bug Evidence](https://github.com/user-attachments/assets/718702ed-241b-405b-89ed-fdb37a882447)

### 10. Related Documentation
### Test Cases
- [TC-018 – Map Spot Count Consistency During Zooming](../../02-Test-Cases/TC-018-Safer-Streets-Map-Spot-Count-Consistency.md)

### Test Executions
- [TE-018 – Map Spot Count Consistency During Zooming](../../03-Test-Execution/TE-018-Safer-Streets-Map-Spot-Count-Consistency.md)


