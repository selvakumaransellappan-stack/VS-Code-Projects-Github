Collections & Variables — recommended

Collections
- `colDALProducts` — store DAL Product List
  Collect(colDALProducts, 'DAL Product List')

- `colProductsForSite` — filtered products for selected Site
  ClearCollect(colProductsForSite, Filter('DAL Product List', Site = varSite));

- `colIQDTrackerLocal` — local cache of recent IQDs for dashboard (limited via Filter and Top)
  ClearCollect(colIQDTrackerLocal, FirstN(Sort(Filter('IQD Tracker', Site = varSite), IQD_Date, Descending), 500));

Variables
- `varSite` — selected site
- `varUserRole` — role from Office365Users or a SharePoint permission list
- `varIQDNo` — generated IQD number
- `varFYLabel` — financial year string (e.g., "26-27")
- `varSeqNum` — sequence number for current month

Usage patterns
- Set site at start of user session: Set(varSite, "KES")
- Centralize lookups in App OnStart to minimize repeated calls.

Caching & refresh
- Use `Refresh('DAL Product List')` after updates via admin screens.
- Limit cached records to recent 500-2000 rows depending on size to avoid memory pressure.
