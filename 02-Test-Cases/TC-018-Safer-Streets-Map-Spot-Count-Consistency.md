# TC-018 – Map Spot Count Consistency During Zooming

**Test Case ID:** TC-018  
**Project:** Round Robin Solutions – Safer Streets  
**Module:** Map  
**Test Scenario:** Verify that the map spot count matches the number of visible location markers when zooming in and out.

### Preconditions
- Safer Streets application is accessible.
- The user can access the Map screen.
- A location with multiple reported spots is available.
- A safety-issue filter can be selected.

### Test Steps

1. Open the Safer Streets application.
2. Navigate to the **Map** screen.
3. Select the relevant safety-issue filter.
4. Navigate to the area containing reported locations.
5. Observe the spot count displayed on the map.
6. Count the visible location markers.
7. Zoom in on the map and observe the spot count and visible markers.
8. Zoom out and observe them again.
9. Repeat the zoom-in and zoom-out actions to check consistency.

### Expected Result

- The map should display location markers corresponding to the selected filter and visible map area.
- The spot count should accurately match the locations represented on the map.
- The count and displayed markers should remain consistent when zooming in and out.

### Test Data
- **Location:** Delhi NCR / Delhi area
- **Filter:** Relevant safety-issue filter

### Status
**Pending Execution**
