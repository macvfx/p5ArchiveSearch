# P5 Archive Search 2.20 (Build 49)

Beta. Universal Apple Silicon and Intel build for macOS 14.6 or later.
Developer ID signed and notarized by Apple.

### Preview and metadata before restoring

Select one file in Browse or Search DB to see its attached preview and populated metadata fields,
using the index’s labels and order. Empty fields can be shown too. Hide the panel with the table
button or **View ▸ Show Preview and Metadata** (⇧⌘I), or double-click a file to open a separate,
resizable details window. Double-clicking folders still navigates into them.

The **Info** column checks visible files in the background and caches their preview and metadata
availability. Filled icons mean present, outlines mean checked and absent, a dot means not yet
checked, and a warning means the check failed. Hover for the metadata count and check time.
These checks do not download images or crawl the whole index. A preview listed by P5 is not yet
proof that its image can be loaded; populated metadata is not a completeness or verification claim.

### Fixes

- Right-click **Edit…** on a server opens that server’s edit form directly, without changing the
  active browse server.

### Tables that make room for the details

- Data columns sort by natural text, numeric sizes or parsed dates. Unknown values stay last in
  either direction. Folder aggregates sort by the values displayed; Info remains unsortable.
- **Columns** saves Browse and Search choices separately; **Reset Table** restores default columns
  and sorting. Name remains visible. Search now includes Modified.
- Long paths have more space, middle truncation and full hover text. Right-click for **Copy Path**
  or **Copy Paths**, in table order.
- Search groups barcode and local database maintenance commands under **Actions**. Existing delete
  confirmations remain. Selection counts stay in step with the current results.
