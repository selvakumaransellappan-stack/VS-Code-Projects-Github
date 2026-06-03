Power Fx Formulas — Key snippets

Variables and collections
- OnStart (app):
Collect(colDALProducts, 'DAL Product List');
Set(varUserEmail, User().Email);

- When Site selected (e.g., Screen OnVisible or OnChange of Site dropdown):
ClearCollect(colProductsForSite, Filter('DAL Product List', Site = ddSite.Selected.Value));

Dependent dropdowns
- Product dropdown (Items):
SortByColumns(colProductsForSite, "Product_Name", Ascending)

- When product selected (OnSelect or OnChange):
Set(varProductDetails, LookUp('DAL Product List', Product_Name = ddProduct.Selected.Value));
Set(varSKU, varProductDetails.SKUs);
Set(varBrand, varProductDetails.Brand);
Set(varCategory, varProductDetails.Category);
Set(varUnit, varProductDetails.Unit);
Set(varTechnicalName, varProductDetails.Technical_Name);

IQD Number generation (Power Fx approach — simple, may hit delegation and concurrency limits)
- On New form (e.g., NewIQDScreen OnVisible):
Set(varSite, ddSite.Selected.Value);
// compute financial year (FY format: YY-YY)
If(Month(Today()) >= 4,
    Set(varFYStart, Year(Today()));
    Set(varFYStart, Year(Today()) - 1)
);
Set(varFYLabel, Right(Text(varFYStart),2) & "-" & Right(Text(varFYStart+1),2));
Set(varMonthKey, Text(Month(Today()),"00"));
// count existing IQDs for this Site + FY + Month
ClearCollect(colSeq, Filter('IQD Tracker', Site = varSite && Text(IQD_Date, "[$-en-US]yyyy-mm") = Text(Today(), "[$-en-US]yyyy-mm")));
Set(varSeqNum, CountRows(colSeq) + 1);
Set(varIQDNo, "IQD/" & varSite & "/" & varFYLabel & "/" & Text(varSeqNum, "0000"));

Note: The above uses Text(IQD_Date, "yyyy-mm") to compare year-month; this may be non-delegable. For robust unique generation and concurrency-safe numbering, use a Power Automate flow (recommended).

Power Automate recommended flow for IQD numbering (summary)
1. Trigger: Power Apps (pass Site)
2. Action: Query SharePoint list view filtered by Site and month-year (using OData filters), sort by created desc, take top 1.
3. Parse result to extract last sequence number, increment or set to 1.
4. Compose IQD number and return to Power Apps.
5. Power Apps calls flow, gets IQD number, then submits form with the returned IQD number.

Attachment handling
- Use SharePoint list attachments control in Power Apps for multiple files.
- To preview/download: use `Attachment control` gallery or `Attachment` field of the item.
- For advanced handling (structured storage in document library), use Power Automate to move attachments after item creation.

Filtering and Search (Gallery Items)
- Search by IQD No or Product:
Filter('IQD Tracker',
    (IsBlank(txtSearch.Text) || StartsWith(IQD_x0020_No, txtSearch.Text) || StartsWith(SKU, txtSearch.Text)) &&
    (ddSite.Selected.Value = "ALL" || Site = ddSite.Selected.Value)
)

Delegation tips
- Use indexed columns for filters (Site, IQD_Date, IQD No).
- Avoid non-delegable functions (e.g., CountRows on large Filter results). Use Power Automate for server-side counting when strict uniqueness needed.

Conditional formatting examples
- Overdue RCA (label Fill property):
If(RCA_Status = "Open" && DateDiff(IQD_Date, Today(), Days) > 14, RGBA(255,0,0,0.2), Transparent)

