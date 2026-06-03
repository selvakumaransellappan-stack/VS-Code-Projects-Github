UAT/SIT Testing Checklist — IQD Application

Last updated: 2026-06-03

1. SharePoint List Validation

- DB-001: Verify DAL Product List connection — Data loads successfully
- DB-002: Verify IQD Tracker connection — Data loads successfully
- DB-003: Verify IQD Trends connection — Data loads successfully
- DB-004: Create new record in IQD Tracker — Record saved successfully
- DB-005: Update existing IQD — Changes saved
- DB-006: Delete test record — Record removed
- DB-007: Verify mandatory columns exist — No missing fields
- DB-008: Verify attachment column — Files upload successfully
- DB-009: Verify Choice columns — Correct values displayed
- DB-010: Verify large dataset (>5000 records) — No delegation errors

2. Create IQD Screen Testing

Site Selection
- IQD-001: Select KES — Only KES products shown
- IQD-002: Select UDH — Only UDH products shown
- IQD-003: Select SND — Only SND products shown
- IQD-004: Select ALL — All products shown
- IQD-005: Change Site — Product list refreshes

Product Dropdown
- IQD-006: Select Product — Product details auto-populate
- IQD-007: Product SKU mapping — Correct SKU displayed
- IQD-008: Product Brand mapping — Correct Brand displayed
- IQD-009: Product Category mapping — Correct Category displayed
- IQD-010: Product Unit mapping — Correct Unit displayed

3. IQD Number Generation Testing

- NUM-001: First KES IQD in month — IQD/KES/FY/0001
- NUM-002: Second KES IQD — IQD/KES/FY/0002
- NUM-003: First UDH IQD — IQD/UDH/FY/0001
- NUM-004: First SND IQD — IQD/SND/FY/0001
- NUM-005: Month change — Sequence resets
- NUM-006: FY change — FY code changes
- NUM-007: Concurrent users create IQD — No duplicate numbers
- NUM-008: Deleted record — Sequence not reused

4. Dropdown Validation Testing

Nature → Trend Dependency

Critical
- DD-001: Select Critical — Only Critical trends shown

Major
- DD-002: Select Major — Only Major trends shown

Minor
- DD-003: Select Minor — Only Minor trends shown

Validation
- DD-004: Change Nature — Trend refreshes
- DD-005: Save without Nature — Validation error
- DD-006: Save without Trend — Validation error

5. Attachment Testing

- ATT-001: Upload image — Uploaded successfully
- ATT-002: Upload PDF — Uploaded successfully
- ATT-003: Upload multiple files — All files saved
- ATT-004: View attachment — Opens correctly
- ATT-005: Download attachment — Downloads successfully
- ATT-006: Edit IQD attachment — Updated successfully
- ATT-007: Remove attachment — Removed successfully

6. RCA Module Testing

- RCA-001: Save RCA — Saved successfully
- RCA-002: Open Status — Displays Open
- RCA-003: WIP Status — Displays WIP
- RCA-004: Completed Status — Displays Completed
- RCA-005: RCA Date entry — Saved correctly
- RCA-006: Time Taken calculation — Auto calculated
- RCA-007: Overdue RCA — Highlighted

7. Corrective Action Testing

- CA-001: Save CA — Saved successfully
- CA-002: Save TCD — Saved successfully
- CA-003: Implemented status — Displays correctly
- CA-004: Partially Implemented — Displays correctly
- CA-005: Pending — Displays correctly
- CA-006: CA completion date — Saved correctly
- CA-007: Time Taken CA — Auto calculated

8. Dashboard Testing

KPI Cards
- DASH-001: Total IQDs — Matches SharePoint count
- DASH-002: Open RCA — Matches records
- DASH-003: Pending CA — Matches records
- DASH-004: Unique IQDs — Matches records
- DASH-005: Repeated IQDs — Matches records

Charts
- DASH-006: Nature Wise — Counts accurate
- DASH-007: Category Wise — Counts accurate
- DASH-008: Product Wise — Counts accurate
- DASH-009: Impact Wise — Counts accurate
- DASH-010: Month Wise — Counts accurate
- DASH-011: RCA Status — Counts accurate
- DASH-012: CA Status — Counts accurate
- DASH-013: Trend Wise — Counts accurate
- DASH-014: Raised By Dept — Counts accurate
- DASH-015: Received By Dept — Counts accurate

9. Search & Filter Testing

- FIL-001: Search IQD No — Correct record found
- FIL-002: Search Product — Correct record found
- FIL-003: Filter Site — Correct records
- FIL-004: Filter Nature — Correct records
- FIL-005: Filter RCA Status — Correct records
- FIL-006: Multiple filters — Correct records

10. Security Testing

- SEC-001: Read-only user — Cannot edit
- SEC-002: Editor user — Can edit
- SEC-003: Admin user — Full access
- SEC-004: Unauthorized access — Blocked
- SEC-005: Attachment access — As per permissions

11. Performance Testing

- PERF-001: Load 100 records — < 3 sec
- PERF-002: Load 1000 records — < 5 sec
- PERF-003: Dashboard load — < 5 sec
- PERF-004: Save IQD — < 2 sec
- PERF-005: Open IQD — < 2 sec
- PERF-006: Search operation — < 2 sec
- PERF-007: Attachment upload — < 5 sec

12. Mobile & Responsive Testing

- MOB-001: Desktop view — Proper layout
- MOB-002: Tablet view — Proper layout
- MOB-003: Mobile view — Proper layout
- MOB-004: Portrait mode — Proper layout
- MOB-005: Landscape mode — Proper layout
- MOB-006: Touch controls — Working

13. User Acceptance Testing (UAT)

- UAT-001: Create new IQD — Success
- UAT-002: Update RCA — Success
- UAT-003: Close CA — Success
- UAT-004: Upload attachments — Success
- UAT-005: Dashboard validation — Accurate
- UAT-006: Export data — Accurate
- UAT-007: Search historical IQD — Success
- UAT-008: Site-wise filtering — Accurate
- UAT-009: Product-wise reporting — Accurate
- UAT-010: End-to-end workflow — Success

Exit Criteria Before Go-Live

- 100% Critical Test Cases Passed
- 95% Functional Test Cases Passed
- No High Severity Defects Open
- No Duplicate IQD Number Generation
- Dashboard Counts Match SharePoint Data
- Attachment Upload/Download Working
- Mobile & Desktop Responsive Validation Completed
- UAT Sign-off from QA, QC, Production and Management Teams

Notes
- Store test evidence screenshots in `tests/evidence/` and results in `tests/results/`.
- Consider automating repetitive checks (API calls, data counts) via PowerShell or Power Platform test tools.
