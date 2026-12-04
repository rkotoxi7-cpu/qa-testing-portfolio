# TC-009: Verify File Renaming After Compression and Replacement

- **Test Case ID:** TC-009
- **Test Scenario:** Verify that the renamed compressed file retains its updated filename after replacing the original file.
- **Application:** Panda Compressor
- **Feature:** File Compression / Rename / Replace
- **Test Type:** Functional Testing

## Preconditions
- Panda Compressor is installed and accessible.
- An existing video file is available on the device.
- The application has permission to access and replace files.

## Test Steps
1. Open Panda Compressor.
2. Select an existing video file for compression.
3. Compress the selected video.
4. Observe the original and compressed file sizes.
5. Select the filename editing option.
6. Change the compressed file's name.
7. Select the option to replace the original file.
8. Grant the requested file access permission.
9. Wait for the replacement process to complete.
10. Open the device's gallery or file manager.
11. Locate the replaced video and open its details.
12. Check whether the updated filename is displayed.

## Test Data
- An existing video file.
- Compressed output video.
- A modified filename.

## Expected Result
After successful replacement, the file should retain the updated filename entered by the user. The new filename should also be reflected in the device's gallery or file manager.
