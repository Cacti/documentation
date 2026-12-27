# External Links

Use **Console > Utilities > External Links** to add a runbook or service
dashboard to Cacti. Confirm that the destination permits embedding and
that viewers have access to it.

![Existing links and their display locations](images/external-links.png)

## Configure a link

1. Choose the **Style**. For a console menu entry, choose a **Console Menu
   Section** or supply a **New Console Section**. Give the link a
   descriptive **Tab/Menu Name**.
2. For local content, select a file from `include/content/` in
   **Content File/URL**. For a remote page, choose **Web URL Below** and
   enter the full HTTPS URL in **Web URL Location**.
3. Leave **Automatic Page Refresh** disabled unless the content needs
   periodic updates. Check **Enabled** and save.

![Display style, content source and refresh settings](images/external-links-edit1.png)

## Verify access

Open the link with an intended viewer's account. If the entry is missing,
check its placement and the account's [permissions](Permission-Model.md).
If the frame is empty, open the destination directly. A site can allow
direct access while blocking display in a frame.

![External content displayed inside Cacti](images/external-links-example1.png)

---

Copyright (c) 2004-2026 The Cacti Group
