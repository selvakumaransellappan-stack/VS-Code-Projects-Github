Power Automate — sample flows

1) Flow: Generate IQD Number (recommended)
- Trigger: Power Apps (receive `Site`)
- Steps:
  - Initialize `varYM` = formatDateTime(utcNow(),'yyyy-MM')
  - Get items (SharePoint) with OData filter: `Site eq 'KES' and substringof('2026-06', formatDateTime(IQD_Date,'yyyy-MM'))` (construct dynamically)
  - Order by Created desc, Top Count = 1
  - If empty -> seq = 1 else parse last IQD No and increment
  - Compose IQDNo = concat('IQD/', Site, '/', FYLabel, '/', padLeft(seq,4,'0'))
  - Respond to PowerApps with IQDNo

2) Flow: Save attachments to Document Library (optional)
- Trigger: When an item is created in IQD Tracker
- Steps:
  - If attachments exist, for each attachment: Get attachment content -> Create file in Document library under folder IQD/{IQD_No}
  - Update item link column if required

