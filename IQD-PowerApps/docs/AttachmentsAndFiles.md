Attachments & File Handling

SharePoint attachments
- Use default Attachment control in Power Apps form for simple multi-file upload.
- When user submits form, attachments are saved to the SharePoint list item automatically.

Previewing
- Use a Gallery bound to ThisItem.Attachments to show files; use `Download()` or `Launch()` to open.

Advanced: Move to Document Library
- Create a Power Automate flow triggered "When an item is created" to move attachments to a document library folder named after IQD No.
- Benefits: better management, metadata, and preview in SharePoint.

Security
- Document library permissions can be set per site or folder; avoid per-file breaking inheritance unnecessarily.

