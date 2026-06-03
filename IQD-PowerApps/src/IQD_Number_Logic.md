IQD Number Generation — detailed logic

Requirements recap
- Format: IQD/{SITE}/{FY}/{Sequence4}
- FY: financial year spanning Apr-Mar, format YY-YY (e.g., 26-27)
- Sequence: resets every month per site
- Must be unique and concurrency-safe

Option A — Power Fx (quick, non-concurrent safe)
1. On New screen OnVisible:
Set(varSite, ddSite.Selected.Value);
If(Month(Today()) >= 4, Set(varFYStart, Year(Today())), Set(varFYStart, Year(Today()) - 1));
Set(varFYLabel, Right(Text(varFYStart),2) & "-" & Right(Text(varFYStart+1),2));
Set(varYM, Text(Today(), "yyyy-mm"));
ClearCollect(colMonthSeq, Filter('IQD Tracker', Site = varSite && Text(IQD_Date, "yyyy-mm") = varYM));
Set(varSeqNum, CountRows(colMonthSeq) + 1);
Set(varIQDNo, "IQD/" & varSite & "/" & varFYLabel & "/" & Text(varSeqNum, "0000"));

Problems:
- CountRows on large SharePoint lists is non-delegable. Concurrency conditions may cause duplicates.

Option B — Power Automate (recommended)
Flow outline:
- Trigger: Power Apps (send Site and current month-year)
- Action: Send an HTTP request to SharePoint or use "Get items" with OData filter: `Site eq 'KES' and substringof('yyyy-mm', IQD_Date)` and `Top Count = 1` ordered by Created desc
- Parse returned `IQD No` to extract last sequence, increment or set to 1
- Return generated IQD No to Power Apps
- Power Apps receives number and uses it in Patch/SubmitForm immediately

Concurrency protection
- Use Flow to create the item as well (Flow creates the item after computing IQD) and return the created item ID to Power Apps. This centralizes the number generation on the server side.

Example OData filter for Flow Get items
Site eq 'KES' and IQD_Date ge '2026-06-01T00:00:00Z' and IQD_Date lt '2026-07-01T00:00:00Z'

