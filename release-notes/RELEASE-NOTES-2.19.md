# P5 Archive Search 2.19 (Build 43)

Released 2026-11-30. Beta.

Improved exports: lists of folders and projects, with the tapes they are on and when they were
archived. It includes everything in 2.18 (Build 36).

## One Export menu

The **Export** menu in Browse and Search DB, and **File ▸ Export List**, offer:

| Export | What it holds |
|---|---|
| This List | The rows on screen, or only the selected ones. A search can export every match, not just the 1,000 shown |
| Folder List | The folders below a start folder, down to a level, without their contents |
| Files | Every file below a start folder |
| All Folder Sizes | Every analyzed folder at and below a start folder |
| Projects Only | One row per project folder, with its project number, volumes and barcodes |
| Projects and Barcodes | One row per project and tape, with what that tape holds of it |

The sheet counts the rows first and says which folders have not been analyzed. It asks where to
save, then offers **Reveal in Finder** and **Open**. Before, Export in Browse gave no sign that it had
worked.

## What a list says

- Size, files, volumes, barcodes, full archived path, server, index and scan status.
- **Archived** is the newest archive date of the files inside, with the first and last beside it.
  It says some files are archived, not that all of them are.
- **Date Source** says where that date came from: read from the files, kept by Analyze, or P5's date
  on the folder.
- A folder that has not been analyzed is blank, not zero.
- Folders analyzed before 2.14 have no volumes until they are analyzed again, with Resume off.

## File names

**Simple** is the same name every time, for a saved import. **Folder** and **Full path** say where the
list is from, and when.

## Project lists

Projects Only and Projects and Barcodes read a project number from the folder name, with a pattern
you can change. Their column names are letters and digits only, so they can be field names in a
database such as FileMaker Pro, and they end with keys for updating the same records on a later
import. Importing is still being tested, so these columns may change.

## Fixed

- An analyzed folder shows its newest archive date. It showed the folder's own, which is usually its
  first file's, so anything added later did not show. Hover to see the first date.
- Search DB could show the size, volumes and date of the same path on another server.
- A CSV row for an item on several tapes, or with a line ending in its name, had shifted columns.
- Sizes in exports are counted as the tables count them. A size P5 did not send is blank.
- A folder's barcodes stay in step with its volumes; a volume without one says (none).
- Search says when it shows only the first 1,000 results.

## Changed

- Browse no longer saves a folder of JSON and CSV in Documents each time. **Keep a copy of every
  Browse result**, in Settings, turns that back on. Existing folders are not touched.
- All Folder Sizes exports one server at a time.

This is a beta: if an export misbehaves, the day's log file in
`~/Library/Application Support/P5ArchiveSearch/Logs/` is the thing to look at.
