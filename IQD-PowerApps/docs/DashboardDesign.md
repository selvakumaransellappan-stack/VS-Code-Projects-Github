Dashboard Design & KPIs

KPI cards (use small cards with numeric labels)
- Total IQDs: `CountRows('IQD Tracker')`
- Open RCA: `CountRows(Filter('IQD Tracker', RCA_Status = "Open"))`
- Pending CA: `CountRows(Filter('IQD Tracker', CA_Status = "Pending" || CA_Status = "Partially Implemented"))`
- Unique IQDs: `CountRows(Filter('IQD Tracker', IQD_Type = "Unique"))`
- Repeated IQDs: `CountRows(Filter('IQD Tracker', IQD_Type = "Repeated"))`

Charts (recommend using embedded Power BI for advanced charts; for light charts use Power Apps components):
- Nature Wise IQDs: GroupBy('IQD Tracker', "Nature", "Group"); use CountRows(Group)
- Category Wise IQDs: similar GroupBy on Category
- Month Wise IQDs: AddColumns(GroupBy('IQD Tracker', Text(IQD_Date, "yyyy-mm"), "MonthGroup"), "Count", CountRows(MonthGroup))

Performance tips
- Pre-aggregate with Power Automate or in SharePoint views for large datasets.
- Use `FirstN` + `Sort` to limit dataset before local grouping.
- Consider Power BI for heavy analytics and embed it into the app (requires licensing).

