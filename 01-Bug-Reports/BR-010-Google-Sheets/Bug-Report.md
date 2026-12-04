BR-010: Adjacent Cell Affected by Google Drive Link in Google Sheets

Application: Google Sheets
Platform: Android
Category: UI / Cell Rendering
Status: Reported

Bug Description

A Google Drive link in a cell causes the immediately adjacent cell to be affected by its link-related behaviour.

This issue also occurs when the adjacent cell contains a plain numeric value without any hyperlink.

The affected cell does not need to contain a Google Drive link or any other hyperlink.

Steps to Reproduce

1. Open the affected spreadsheet in Google Sheets.
2. Locate a cell containing a Google Drive link.
3. Enter a plain numeric value in the cell immediately after the link.
4. Observe the adjacent cell.
5. Check whether the Google Drive link affects the adjacent cell despite it containing no hyperlink.

Actual Result

The cell immediately after the Google Drive link is affected, even when it contains only a plain numeric value and has no hyperlink of its own.

Expected Result

The Google Drive link should only affect its own cell. The adjacent cell should retain its independent content and behaviour without being affected by the link.

Frequency

Observed: Once.

Reported by: 3 people — the spreadsheet owner, another user, and myself.

## Evidence

**Screenshot:**

[View Evidence](../../05-Evidence/BR-010-EVIDENCE.jpg)
