# P5 Archive Search

A native macOS application for browsing and searching Archiware P5 Archive Index inventory.

![macOS](https://img.shields.io/badge/macOS-14.6+-blue) ![Swift](https://img.shields.io/badge/Swift-5.9-orange)
<img width="1121" height="852" alt="p5archivesearch-setup" src="https://github.com/user-attachments/assets/f136cbb8-f1f9-4aa1-adf0-6eb19f7d3510" />

## Overview

P5 Archive Search provides a modern SwiftUI interface for exploring the contents of Archiware P5 Archive indexes. Browse through archived directories, recursively analyze entire folder structures, and maintain a local SQLite database of indexed items for fast offline searching.

## Release notes

[Release notes by version](release-notes/README.md) are grouped in their own folder.

## P5 Archive Search 2.31 (build 85)

[Download 2.31](https://github.com/macvfx/p5ArchiveSearch/releases/tag/2.31%2B85) · [Release notes](release-notes/RELEASE-NOTES-2.31.md) · [User guide](USER_GUIDE.md)

- **Fix files from the list.** Right-click files in Browse and choose **Preview & Metadata** to make a new preview, fill empty metadata, or do both.
- **Repairs without a scratch folder.** Files are restored into a hidden folder where the original was, which is removed afterwards. The app warns before you start when a folder is missing.
- **Nothing was restored.** A restore that brings back no files says so, with P5's reason when there is one. Repairs stop restoring from a volume that returns nothing.
- **Caution:** P5 does not create a missing destination folder. Create it first, or restore to another folder.

The universal app is Developer ID signed, and the app and DMG are notarized.

## Features

### Browse Archive Indexes
Navigate through P5 archive index inventory with a familiar file browser interface. Double-click folders to drill down, use breadcrumb navigation to jump back, and view detailed information about each item including archive status, media labels, and modification dates.

### Previews, metadata and table controls

Select a file in Browse or Search DB to inspect its image or video preview and populated metadata
using the index’s labels and order. Movies use native play/pause, seek, volume and full-screen
controls. They start paused and stop when selection changes or the inspector closes. Metadata
appears while the preview downloads. Hide the side panel with its table button or **⇧⌘I**; double-click a file to open a
separate, resizable details window. Folders still open on double-click.

The **Info** column checks visible files in the background: picture and tag icons show attached
previews and populated metadata. Filled means present, outline means checked and absent, a dot is
not yet checked, and a warning means the check failed. Hover for counts and check time. Checks use
a bounded session cache, allow two background operations, and cancel offscreen work. They do not
download images or crawl the whole index. An attached preview is not proof that its image loads;
populated metadata does not imply completeness or verification.

Movie playback uses a private temporary local copy, downloaded through the existing authenticated,
certificate-aware preview loader with redirects refused. AVKit receives no server URL or credentials;
external references, playlists and external playback are disabled. Image previews remain supported.
Limits are 16 MB per image and 256 MB per movie; movie formats/codecs must be playable by macOS.

Data columns sort naturally for text, numerically for sizes, and by parsed dates; unknown values
stay last in either direction. **Columns** saves Browse and Search visibility choices separately;
**Reset Table** restores columns and sorting. Search includes Modified. Hover long paths or use
**Copy Path(s)** from the row context menu. Search’s **Actions** menu groups barcode and local
database maintenance commands.

### Check and repair previews and metadata

- **Check previews and metadata** in any folder, or in folders named Outputs, Exports or Masters during Analyse. Missing, broken, black and unverified previews are separate results.
- **Fix files from the list.** Right-click one or more files in Browse and choose **Preview & Metadata** to make a new preview, fill empty metadata, or do both.
- **Find partly filled metadata.** A button for each empty field lists the files, and **Fill Empty Fields** fills them. Filled fields are never changed.
- **Fix All** repairs every file with a missing or broken preview, no metadata, or both. **Replace Previews** makes new ones for files you select, such as black previews.
- **Originals first.** A matching original on storage is read there. Otherwise P5 restores the file from online media, into a scratch folder if you set one, or a hidden folder where the original was. Offline tapes need loading by hand.
- **Not media.** Finder aliases, symbolic links and items too small to be video are recognised and left out of Fix All. They are not followed to the media they point to.
- **Clear results.** The file being repaired is highlighted, each file says what happened, and logs, batch reports and weekly CSV/HTML reports are saved.

See the [tested workflow and alias limitations](USER_GUIDE.md#tested-workflow-and-fcp-proxy-alias-limitations).

### Recursive Analysis
The **Analyze** feature recursively scans all subdirectories from a starting path, automatically indexing every file and folder to the local database. This allows you to build a complete searchable inventory of your archive without manually browsing each folder.

- Start from any path and scan all subdirectories automatically
- Real-time progress showing current folder, folders scanned, and items indexed
- Stop anytime with the Stop button; tick **Resume** and Analyze the same path again to continue, skipping folders already finished
- Safe on a whole index: the scan runs in the background, so the window stays responsive and memory stays flat
- Folder sizes are saved as each folder finishes, so a stop or crash loses nothing
- An analyzed folder shows the newest archive date and modified date of what is inside it, and the volumes and barcodes its contents are on
- **Archived** on an analyzed folder is its newest date; hover to see the first when it was an earlier day
- **Scan History** (Tools menu) records every Analyze run: the folder, when it started, how long it took and how much it read
- Continues scanning even if individual folders encounter errors
- Rate-limited requests to avoid overwhelming the server

### Restore
Ask P5 to restore a file or a whole folder, to its original location or somewhere else, and watch
the job to completion.

- Before submitting, the app asks P5 which volume the data is on and whether that volume is online,
  so a restore waiting on a tape is known about in advance rather than discovered later
- The volume's **location** field is shown as the operator wrote it, which on sites without a
  barcode reader is the only clue to which tape is needed
- P5 does not create a missing destination folder. Create it first, or restore to another folder
- Long jobs keep being watched, and a restore interrupted by quitting the app is picked up again
- Every restore the app has asked for is kept, including ones that did not finish, with its full path and archive entry, and can be exported as CSV
- Select several files or folders and restore them together to one destination, chosen by typing,
  dropping a folder or **Choose…**
- Restores are queued and sent to P5 one at a time, so you can keep searching while they run
- Choose the P5 client that receives restores and make it the default for that server; `localhost` is preselected when there is no default

### HTTP or HTTPS per server
P5 serves the same REST API in the clear on port 8000 and over TLS on port 8443. Each server has
its own Protocol setting, since TLS is enabled per installation.

- Choosing HTTPS moves the port to 8443
- **Check Certificate** shows the fingerprint and subject of the certificate the server presents,
  and whether macOS trusts it. P5 ships a self-signed certificate that macOS will not accept on its
  own, so trusting it once records that exact certificate
- A server that later presents a different certificate is refused, not quietly accepted
- The setting applies everywhere the app talks to P5, including restores

### Imported Volumes
An index rooted at **volume labels**, such as Imported-Volumes, has no `Volumes` or `mnt` at its top. Its top level is the label of each volume, with the original folders inside. Browsing `/` lists those labels, so you can open one without typing it. Each index is its own server entry, added once per P5 server.

- **Find imported volumes…** in the server sheet opens and searches at once. It lists the top level of the index, which is the labels, in one request, and only falls back to trying each volume's label as a top-level name when the server will not list it. It only reads
- **Add names by hand** takes a pasted list and checks each name against the index, for a label that has no volume record
- The drive-icon menu keeps `Volumes` and `mnt` at the top and lists the labels under **Imported volumes**
- **Scan all imported volumes into search** analyzes each label in turn, because search only covers what has been scanned
- A label two volumes share is flagged, since a label-rooted path cannot tell them apart

### Fast Offline Search
Search your indexed items instantly without making API calls. Filter by:
- File or folder name
- Path
- Server
- Archive index
- Item type (files only, directories only)

### Multiple Server Support
Configure connections to multiple P5 servers, each with their own archive index. Switch between servers easily from the sidebar. Right-click a server for **Edit…** (opens that server’s edit form directly) and **Delete…** (asks whether to also delete that server's indexed inventory).

### Move an index to another Mac
**Tools ▸ Export Database…** saves a server's index, analyzed folder sizes, volume barcodes and, optionally, its scan history and connection details to one `.p5searchdb` file. **Tools ▸ Import Database…** on another Mac reads it, so that Mac can search the archive without scanning it again. Each server in the file can be included, left out or imported under a different name; an import replaces only the server it names, and adds the server to the sidebar when it is not set up there. The file never holds a password.

### Database size
Settings (⌘,) shows how much disk the database takes and what each server holds, with **Compact** to give back the space left behind by deleted items.

### Demo Mode
A server can be flagged as a demo server (Manage Servers → Add) and answer from a built-in scenario instead of a real P5 installation — no address, credentials or network connection needed. The Add Server sheet suggests a name, a Canadian city paired with a production type, with a shuffle button for another. The demo archive index is two to three levels deep and spread across different tapes, so Fetch Barcodes resolves a different barcode per production, and both calculated folder size and barcode bubble up to every level — the same strength Archive Search has over P5's own web GUI, which shows neither until a restore.

### Search DB row/range deletion
Select a single row, a shift-click range, or a scattered cmd-click selection in Search DB, and delete just those by Delete/Backspace, right-click, or **Actions ▸ Delete Selected Records…**. **Actions ▸ Clear Database…** removes the local cached records. Both commands ask for confirmation.

### Export Options
The **Export** menu in Browse and Search DB, and **File ▸ Export List**, save a CSV:

- **This List** - The rows on screen, or only the selected ones; a search can export every match, not just the 1,000 shown
- **Folder List** - The folders below a start folder, down to a level, without their contents
- **Files** - Every file below a start folder
- **All Folder Sizes** - Every analyzed folder at and below a start folder
- **Projects Only** - One row per project folder, with its project number, volumes and barcodes
- **Projects and Barcodes** - One row per project and tape, with what that tape holds of it

Folders carry their size, files, volumes, barcodes, first and last archive dates, full archived path, server, index and scan status. A folder that has not been analyzed is blank, not zero. The file name can be Simple (the same every time), Folder, or Full path.

Other exports:

- **Scan History CSV** - Every Analyze run with its duration in seconds and its size in bytes and TB
- **SQLite Database** - All indexed items stored locally for fast access
- **Database export** - A server's whole index in one `.p5searchdb` file, for import on another Mac

### Secure Credentials
Server passwords are stored securely in the macOS Keychain, never in plain text.

## Requirements

- macOS 14.6 (Sonoma) or later
- Archiware P5 server with REST API enabled
- Network access to the P5 server

Browsing/searching and CSV export do not require `jq`. Preview/metadata repair uses the selected processing worker: local supported stills use built-in ImageIO; video metadata/frame extraction requires configured ffprobe/ffmpeg tools. Restores and staged previews need correctly mapped shared storage when worker, restore client and P5 server use different paths.

## Quick Start

1. **Add a Server** - Click `Manage Servers` in the sidebar, then `Add`
2. **Enter Connection Details**:
   - Alias: A friendly name for the server
   - IP Address: The P5 server IP or hostname
   - Protocol: HTTP or HTTPS (HTTPS moves the port to 8443)
   - Port: Usually `8000`
   - Archive Index: The index to query (e.g., `Example-Archive`)
   - Username/Password: Your P5 credentials
3. **Enter a Starting Path** - Type a path like `/Volumes/Example_Archive`, or leave the path at `/` to list the top of the index. For an imported-volumes index the top is its volume labels: see [Imported Volumes](#imported-volumes)
4. **Browse or Analyze**:
   - Click **Browse** to view the contents of that path
   - Click **Analyze** to recursively scan all subdirectories
5. **Search** - Switch to "Search DB" tab to find indexed items

## User Interface

### Browse Tab

The Browse tab provides an interactive file browser for the P5 archive index.

**Navigation Bar**
- **Back button (←)** - Return to previous location
- **Up button (↑)** - Go to parent directory
- **Path field** - Enter or edit the current path, shown with its leading slash; `/` is the top of the index. Choosing another server in the sidebar returns it to `/`
- **Browse button** - Query the current path
- **Analyze button** - Recursively scan all subdirectories

**Breadcrumb Trail**
Click any path component to jump directly to that location. Click "Root" to list the top level.

**Results Table**
Displays items at the current path with columns for:
- Name (with folder/file icon)
- Type (Directory/File)
- Size
- Volume/Media label
- Archived status and date
- Modification date
- Navigation path

P5 lists many folders without a volume of their own. Such a folder shows its own archive date when
P5 sent one; once analyzed, it shows the newest archive date of what is inside it, and the volumes
and barcodes its contents are on.

Double-click any folder to navigate into it.

### Analyze Mode

When you click Analyze, the app recursively scans all subdirectories:

1. A progress bar appears showing:
   - Current folder being scanned
   - Total folders processed
   - Total items indexed
2. The log panel shows real-time progress for each folder
3. Click **Stop** to halt the analysis at any time
4. When complete, a summary shows total folders and items indexed

**Tips for Analyzing:**
- Start with a specific subfolder rather than the root for faster results
- The analysis can be stopped and resumed later (already-indexed items won't be duplicated)
- Check the log panel if folders are being skipped due to errors

### Search DB Tab

Search through all indexed items in the local database.

**Search Controls**
- **Search field** - Enter keywords to search names and paths
- **Server filter** - Limit results to a specific server
- **Index filter** - Limit results to a specific archive index
- **Type filter** - Show only files or only directories

**Results Table**
Shows matching items with details including which server and archive index they came from.

**Export**
Use the **Export** menu to save the results, the selected rows, or a folder, project or file list.

### Log Panel

The log panel at the bottom shows:
- API query progress and status
- Analysis progress during recursive scans
- Error messages and warnings
- Summary statistics

## Data Storage

### SQLite Database
Location: `~/Library/Application Support/P5ArchiveSearch/P5InventorySearch.sqlite`

Stores all indexed items with the following information:
- Name and path
- Item type (file/directory)
- Size
- Archive status and date
- Media/volume label
- Server and archive index
- Query date

Settings (⌘,) shows the size of the database. The file does not shrink when items are deleted until you use **Compact** there.

### Output Files
List exports are saved where you choose. Scan History exports go to `~/Documents/P5ArchiveSearch/`.

With **Keep a copy of every Browse result** on in Settings (off by default), each browse query also saves there:
- `inventory_{timestamp}.json` - Raw JSON response
- `inventory_{server}_{timestamp}.csv` - Formatted CSV, written by the app

### Server Configurations
- Server settings stored in UserDefaults
- Passwords stored securely in macOS Keychain


<img width="1010" height="269" alt="p5archivesearch-setup2" src="https://github.com/user-attachments/assets/9740bf01-71ab-4d3e-a842-a82526b7147a" />


## API Endpoint

The app queries the P5 Archive Index Inventory REST API:

```
GET http://{server}:{port}/rest/v1/archive/indexes/{archive-index}/inventory/{path}
```

Example:
```
http://p5-search.example.invalid:8000/rest/v1/archive/indexes/Example-Archive/inventory/Volumes/Example_Project
```

## Troubleshooting

### Connection Failed
- Verify the P5 server is running and accessible
- Check the IP address, port, and credentials
- Ensure the P5 REST API is enabled on the server
- Try accessing the API URL directly in a browser
- The log says why a request failed: the HTTP status and what it means, or the cause when there was no answer. P5 answers a wrong password with HTTP 400, not 401, and the log says so
- Every request is also recorded in the unified log; in Terminal, `log show --last 1h --predicate 'category == "requests"'`

### Nothing appears in an imported-volumes index
`Volumes` and `mnt` return nothing there: that index is rooted at volume labels. Browse `/` to list the labels, or open the server and click **Find imported volumes…**, add what it finds, and pick a label in the drive-icon menu.

### No Items Displayed
- Verify the archive index name is correct
- Check if the path exists in the archive (paths are case-sensitive)
- Review the log panel for error messages
- Try a higher-level path (e.g., just "Volumes")

### Analyze Stops or Skips Folders
- Check the log panel for error messages
- Some folders may have permission issues or be inaccessible
- The analysis continues even when individual folders fail
- Error count is shown in the final summary

### Paths with Spaces
The app automatically URL-encodes spaces and special characters. The log panel shows both original and encoded paths when they differ.

### A server's certificate is refused
P5 ships a self-signed certificate macOS will not accept. Edit the server, click **Check
Certificate**, and trust it once. If the message says the server presented a *different*
certificate than the one trusted, it changed — a reinstall or renewal does that; if nothing
changed on the server, do not trust the new one.

## Keyboard Shortcuts

| Action | Shortcut |
|--------|----------|
| Browse/Search | Return |
| Cancel | Escape |
| Export This List | ⌘E |

## Version History

### 2.31 (Build 85) — fix files from the list (beta)

- Right-click files in Browse to make new previews, fill empty metadata, or both.
- Repairs work without a scratch folder, and warn before the start when a folder is missing.
- Restores that bring back no files say so, and repairs stop restoring from a volume that returns nothing.
- The Previews & Metadata list has a File name column, and every column sorts.
- [Full release notes](release-notes/RELEASE-NOTES-2.31.md). Includes the changes from 2.30, which was not published.

### 2.29 (Build 75) — P5 8.0.7 names, restore records and guide sidebar (beta)

- Names with `+` or `:` from P5 8.0.7 are read correctly. Scan 8.0.7 servers again after updating.
- Restore several items from one folder back to that folder with one click.
- Restore History shows the full path and archive entry and exports CSV; restores and mismatched P5 names are written to the daily log.
- The in-app User Guide has a sidebar of topics.
- [Full release notes](release-notes/RELEASE-NOTES-2.29.md). Includes the changes from 2.26 to 2.28, which were not published.

### 2.25 (Build 71) — better previews and partly filled metadata (beta)

- Finds files with some metadata missing, by field, and fills the empty fields.
- Fix All also covers files that need only metadata. Replace Previews remakes black or unwanted previews.
- Good ProRes previews are no longer reported as broken, and new previews avoid black frames.
- Aliases, links and other items that are not media are skipped. The file being repaired is highlighted.
- [Full release notes](release-notes/RELEASE-NOTES-2.25.md).

### 2.24 (Build 62) — previews, metadata and exception reports

- Configurable directory checks, fresh Fix All/Fix Selected sessions, original-first/shared-scratch repair, clear per-file outcomes and saved batch reports.
- Native still-image previews and video PNG-to-ImageIO JPEG generation, with strict validation.
- Weekly saved-result reports, restore diagnostics and documented FCP proxy-alias limitations.
- [Full release notes](release-notes/RELEASE-NOTES-2.24.md).

### 2.21 (Build 51) — video previews (beta)

- Native video-preview controls alongside images, in the inspector and separate details window.
- Metadata appears while media loads; playback starts paused and stops when the inspector closes.
- Existing authentication, certificate trust and redirect refusal retained for media downloads.
- [Full release notes](release-notes/RELEASE-NOTES-2.21.md).

### 2.20 (Build 49) — 2026-12-18 (beta)

- Selected-file preview and metadata inspection, hide/show panel and separate details windows.
- Cached visible-row availability icons, sortable data columns and saved column choices.
- Easier long-path reading/copying and grouped Search Actions.
- Sidebar Edit opens the right-clicked server’s form directly.
- [Full release notes](release-notes/RELEASE-NOTES-2.20.md).

### 2.19 (Build 43) — 2026-11-30 (beta)
- One **Export** menu: This List, Folder List, Files, All Folder Sizes, Projects Only, and Projects and Barcodes, with a save dialog, **Reveal in Finder** and **Open**
- Lists carry volumes, barcodes, archive dates and the full archived path; the file name can be Simple, Folder or Full path
- An analyzed folder shows its newest archive date instead of its first
- **Search DB** no longer shows another server's folder size, volumes and date for the same path
- CSV rows for items on several tapes no longer have shifted columns
- Browse no longer saves a folder of files in Documents each time; Settings can turn that back on

### 2.18 (Build 36) — 2026-11-17 (beta)
- The restore sheet has a labelled **P5 client** row with **Make Default**, remembered per server; without a default, `localhost` (the P5 server itself) is preselected instead of whichever client answered first
- A line under the picker says the folder must exist on that client, and turns orange when it is not `localhost`
- P5's report is shown open in **Tools ▸ Restore Queue…**, so the reason for a failed restore is visible straight away

### 2.17 (Build 35) — 2026-11-17 (beta)
- Select several files or folders in **Browse** or **Search DB** and restore them together to one destination; each is its own P5 job
- **Queue Restore** closes the sheet so you can keep searching; queued restores go to P5 one at a time, and **Tools ▸ Restore Queue…** shows where each one is
- **Choose…** beside the restore destination opens a folder dialog, which can create a folder; it browses this Mac, so type the path for another client
- **Browse** allows selecting more than one row

### 2.16 (Build 32) — 2026-11-15 (beta)
- Choosing another server in the sidebar starts **Browse** at that server's root, instead of asking it for the folder the previous server was in
- The path field shows the path with its leading slash (`/Volumes/Example_Archive`, and `/` for the top of the index) instead of a separate `/` beside it
- **Root** in the breadcrumb lists the top of the index instead of only clearing the path

### 2.15 (Build 31) — 2026-11-15 (beta)
- **Export Database** and **Import Database** (Tools menu) carry a server's index, analyzed folder sizes, barcodes and scan history to another Mac in one file, instead of scanning again; an import adds the server to the sidebar and never carries a password
- Settings shows the size of the database and what each server holds, with **Compact** to reclaim the space left by deleted items

### 2.14 (Build 30) — 2026-11-14 (beta)
- A folder P5 lists without a volume of its own is no longer shown as not archived: it shows a green tick and its archive date, or a dash until analyzed when it has neither
- Analyzed folders fill in Archived date, Volume/Media, Barcode and Modified from their contents, in Browse and Search DB
- **Scan History** (Tools menu) lists every Analyze run with its folder, duration, size read and result, and exports to CSV

### 2.13 (Build 29) — 2026-11-13 (beta)
- Switching from Search DB back to Browse no longer beach-balls after a long scan: the activity log is laid out only for what is on screen
- A cancelled restore shows **Cancelling** and then **Cancelled** instead of staying on Running, including after quitting and reopening the app
- A job that disappears from P5, and a cancel request P5 refuses, each say what that means

### 2.12 (Build 27) — 2026-11-11 (beta)
- Analyzing a whole index, even from a root-level volume, no longer freezes the window or grows memory: the scan runs in the background and the on-screen log is capped (the full log is kept in a file per day)
- **Resume** checkbox next to Analyze continues an interrupted scan, skipping folders already finished; folder sizes are saved as each folder finishes
- A folder with an unreadable subfolder is saved as Partial instead of Complete
- Faster database writes (WAL mode) and a faster Fetch Barcodes

### 2.11 (Build 26) — 2026-10-27
- **Demo Mode** — flag a server as a demo server and explore a built-in scenario with no address, credentials or network needed; the Add Server sheet suggests a Canadian-city name
- Right-click a server in the sidebar for **Edit…** and **Delete…**
- Search DB supports selecting and deleting a single row, a range, or a scattered selection, without wiping the whole database
- The demo archive index is two to three levels deep across different tapes, so Fetch Barcodes resolves a different barcode per production, and folder size and barcode both bubble up to every level

### 2.9 (Build 22) — 2026-10-14
- Browsing the root of an index lists it, so an imported-volumes index shows its volume labels as folders without typing one. **Find imported volumes…** lists the root first and searches as soon as it opens
- A server pinned to one certificate that presents a different one is explained, with the trusted and presented fingerprints and what the server last reported, and offers **Review Certificate…**. The app remembers each server's P5 release and certificate and logs a change
- Restore works against P5 8.0.6, which returns an archive entry's ID in a different form
- Double-click a server in Manage Servers to edit it

### 2.8 (Build 19) — 2026-09-25
- Find the volume labels of an imported-volumes index, and offer them as browse roots and scan paths, so they need not be typed. **Scan all imported volumes into search** covers them
- A failed request says why: the HTTP status and what it means, or the cause when there was no answer. A wrong password reads as one instead of as an unreachable server
- Every P5 request the app makes is recorded in the unified log (category `requests`), without the password

### 2.7 (Build 18) — 2026-09-18
- Each server chooses HTTP or HTTPS. P5 serves the same REST API over TLS on port 8443
- Certificate checking, with pinning for the self-signed certificate P5 ships. A server that later presents a different certificate is refused
- The setting applies to every request the app makes, including restores

### 2.6 (Build 17) — 2026-09-17
- No P5 password reaches a process's arguments. Every read went through a shell script carrying the password; all of it now happens in-process
- `jq` is no longer required for the CSV written alongside a browse

### 2.5 (Build 15) — 2026-09-17
- A restore says which volume it needs and whether that volume is online, before it is submitted
- The volume's operator-written location is shown, which on sites without a barcode reader is the only clue to which tape is needed
- Long restores keep being watched, and one interrupted by quitting is resumed

### 2.4 (Build 13) — 2026-09-17
- Restore a whole folder, not only a single file
- The job's current resource is shown while a restore runs

### 2.3 (Build 12) — 2026-09-17
- **Restore** — ask P5 to restore a file to its original location or somewhere else, and watch the job

### 2.2 (Build 11) — 2026-09-16
- In-app user guide and What's New
- Identify Orphaned Servers — find cached items whose server was renamed, and adopt them
- Server identity recorded by address rather than by alias, so renaming a server no longer orphans its cache
- Configuration log of every server and cache change

### 2.1.1 (Build 9) — 2026-08-10

- **Reviewed server discovery** — `P5Servers.json` is shown in a review sheet before any new connections are added.
- **Decision controls** — add the new servers, defer with **Not Now**, or ignore that exact file revision.
- **Stable identity** — matches host, port, username, and archive index without using the editable alias.
- **Revision memory** — accepted and ignored manifests are remembered by SHA-256 fingerprint, preventing repeated prompts and unwanted re-creation of deleted configurations.

### 2.1.0
### New Features
- **Manage Servers sheet** — new dedicated dialog for all server management: Add, Edit, Duplicate, Delete, Import JSON, and Export JSON; replaces scattered sidebar controls
- **Duplicate Server** — clone an existing server configuration including Keychain password, archive index, and scan settings in one click; lastScanDate is reset on the copy

### UI Changes

- **Cleaner sidebar** — now shows only the server list, a single Manage Servers button, and database stats
- **Add/Edit Server form** — IP Address and Port inputs now on separate rows for clearer spacing
- **Manual import warning** — importing JSON now warns before proceeding when duplicates are detected, then imports only new entries

### Import/Export Improvements

- **Duplicate detection refined** — a server is duplicate only when alias, IP address, port, and archive index all match, so the same host can serve multiple archive indexes
- 
### 2.0.0
- Fixed **multi-volume barcode resolution** — when a P5 archive job spans leader + follower tapes, the volume field is returned as an array; previously parsed as nil with no barcode displayed; now handles both String and Array volume fields

### 1.9.0
- **Sidebar header** now shows "P5 Archive Search" and the current version number (read from app bundle) instead of plain "Servers" label

### 1.8.0
- Added **About window** — shows app name, version, build number, copyright, and link to code.matx.ca
- Added **Help menu item** — opens the About window from the Help menu
  
### 1.7.0
- Import Servers JSON and **Export Servers JSON** buttons in the server sidebar.
- Auto-detection of `P5Servers.json` at launch from `/Users/Shared/` and `~/Documents/`.

### 1.6.0
Browse in search mode

### 1.5.0
Barcode now shown (resolution from P5 volumes)

### 1.4.0
Folder sizes background scan per server

### 1.3.0
Sort by size fixed

### 1.2.0
- Added recursive Analyze feature for automatic subdirectory scanning
- Real-time progress tracking during analysis
- Stoppable analysis with summary statistics
- Improved error handling for failed folders

### 1.1
Adjusted minimum macOS to 14.6 Sonoma

### 1.0.0
- Initial release
- Browse and search P5 Archive Index inventory
- SQLite database for offline searching
- CSV and JSON export
- Multi-server support with secure credential storage

## License

Apache 2.0 License

## Acknowledgments

Built for use with [Archiware P5](https://www.archiware.com/)

## 2026 code.matx.ca - P5 Archive Tools for macOS & iOS
[For feedback, reach out via GitHub](https://github.com/macvfx) and [Support this project by optional donation](https://www.paypal.com/ncp/payment/ZX52VNS49SRZA)

## License

Free to use for your own business or work, including on client jobs. You may not sell,
redistribute or sublicense the software. The terms are the
[PolyForm Internal Use License 1.0.0](LICENSE). Copies obtained earlier under Apache-2.0 keep that license.
