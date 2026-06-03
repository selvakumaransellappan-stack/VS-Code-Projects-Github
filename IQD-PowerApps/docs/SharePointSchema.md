SharePoint Schema — IQD Management

Lists

1) DAL Product List (list name: DAL Product List)
- Item_Name: Single line of text
- Site: Choice (KES, UDH, SND)
- Product_Name: Single line of text
- SKUs: Single line of text
- Brand: Single line of text
- Category: Choice (RM, PM, SFG, FG, Process, Machn./Equip., Others)
- Unit: Single line of text
- Item_Name_SKU: Calculated (concatenate Item_Name & " - " & SKUs)
- Technical_Name: Single line of text
- Remarks: Multiple lines of text (plain text)

Indexing suggestions: create indexes on `Site`, `Product_Name`, and `Category`.

2) IQD Trends (list name: IQD Trends)
- Trend: Single line of text
- Nature: Choice (Critical, Major, Minor)

3) IQD Tracker (list name: IQD Tracker)
Core columns (recommended SharePoint column types):
- IQD No: Single line of text (unique, required)
- IQD: Title (single line) — optional duplicate of IQD No if you prefer Title usage
- IQD_Date: Date and Time (date only)
- Site: Choice (KES, UDH, SND, ALL)
- Unit: Single line of text
- Product_Details: Single line of text
- SKU: Single line of text
- PRD: Person or Group (optional — use as "Product Owner")
- Batch No.: Single line of text
- Observation Description: Multiple lines of text (enhanced rich text optional)
- Category: Choice (RM, PM, SFG, FG, Process, Machn./Equip., Others)
- Trend: Lookup (IQD Trends -> Trend)
- Nature: Choice (Critical, Major, Minor)
- Raised by Dept.: Choice (QA, QC)
- Received by Dept.: Choice (PRD, WH/STR, PROC, QC, MNT, OTHERS)
- RCA: Multiple lines of text
- RCA Status: Choice (Open, WIP, Completed)
- RCA Date: Date and Time
- Impact on: Choice (Quality, Packing, Legal NC, Process, C.Complaint, Others)
- IQD Type: Choice (Unique, Repeated)
- Correction: Choice (Done, Pending, Not Applicable)
- Corrective Action: Multiple lines of text
- TCD for CA: Date and Time
- CA Status: Choice (Implemented, Partially Implemented, Pending)
- CA Implemented Date: Date and Time
- Time Taken for RCA: Number (days/hours) — optional calculated in Power Fx
- Time taken for CA: Number
- Observation-RCA: Number (days) — computed
- RCA-TCD CA: Number
- RCA-CA: Number
- Remarks: Multiple lines of text
- Attachments: Default SharePoint attachments (enabled)

List settings and views
- Enable versioning (recommended) for audit.
- Create views: All IQDs, Open RCA, Pending CA, This Month, By Site.
- Add indexed columns on `IQD_Date`, `Site`, `IQD No`.

Delegation note
- Filtering large datasets in Power Apps over SharePoint is subject to delegation limits. For counting and sequence generation avoid naive CountRows(Filter(...)) on large sets; prefer server-side logic (Power Automate) or pre-filtered views.
