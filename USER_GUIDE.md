# P5 Archive Search — user guide

Version 2.31 (build 85). This mirrors the in-app guide under **Help ▸ P5 Archive Search User Guide** (⌘?).
Change both together: the in-app guide is what most people read, and a guide that disagrees with
the app is worse than none.

## Contents

- **Start here:** [What it's for](#what-its-for) · [Quick start](#quick-start) · [Demo Mode](#demo-mode) · [Getting help](#getting-help)
- **Find files:** [Browsing](#browsing) · [Table columns, sorting and paths](#table-columns-sorting-and-paths) · [Preview and metadata](#preview-and-metadata) · [Movie previews](#movie-previews) · [Tapes and barcodes](#tapes-and-barcodes) · [Imported volumes](#imported-volumes)
- **Restore:** [Restoring](#restoring)
- **Previews & Metadata:** [Previews & Metadata and weekly reports](#previews--metadata-and-weekly-reports)
- **Servers:** [Servers and their names](#servers-and-their-names) · [HTTP or HTTPS](#http-or-https) · [When a server's certificate changes](#when-a-servers-certificate-changes) · [Scheduled scans](#scheduled-scans)
- **Export and records:** [Exporting](#exporting) · [Where things are kept](#where-things-are-kept) · [The two logs](#the-two-logs)

## What it's for

P5 Archive Search reads the inventory of your P5 archive indexes into a local database, so you can
search across every server you have configured without waiting on P5 — including archives whose
server is switched off. For each item it can show the volume and the printed barcode, so you know
which tape to fetch.

It can also **restore** files and folders, one at a time or several together: see [Restoring](#restoring).

## Quick start

1. **Add a server.** Manage Servers ▸ Add. Enter an alias, address, port, username, API version and
   archive index, and save the password. The alias is a display name; two servers cannot share one.
   Right-click a server in the sidebar for **Edit…** (opens that server’s edit form)
   and **Delete…** (asks whether to also delete that server's indexed inventory).
2. **Pick a starting point.** In Browse, use the drive icon beside the path field to start at
   `Volumes` or `mnt` — the usual mount points for macOS and Linux clients. Or leave the path at `/`
   and click **Browse** to list the top of the index. An imported-volumes index has its volume
   labels at the top: see [Imported volumes](#imported-volumes).
3. **Browse or analyze.** Browse lists one level at a time. Analyze scans a whole subtree
   recursively and saves it locally, which is what makes searching fast later.
4. **Search the database.** Switch to Search DB to search everything scanned, across every server,
   by name or path. Results show the volume and barcode when known. **Delete just some rows** by
   selecting them — click one, shift-click a range, or cmd-click a scattered selection — then
   Delete/Backspace, right-click, or the trash button that appears while something is selected.
5. **Resolve barcodes.** These resolve automatically after an analyze. *Fetch Barcodes* re-runs it
   for the current results.

## Demo Mode

Manage Servers ▸ Add, then turn on Demo Mode and pick a scenario. A demo server answers with
made-up index contents instead of talking to a real P5 server — no address, credentials or
network connection needed. Analyze and Search work exactly as they would against a real server;
only where the data comes from is different. Useful for a presentation or a screenshot; a demo
server never leaves this Mac and connects nowhere.

## Getting help

The in-app guide has a sidebar of topics and opens at the one you last read. **Help ▸ What's New** lists the highlights of each version. Its **Release Notes** button opens the
full notes for every release in your browser, and **User Guide** opens the in-app guide
(**Help ▸ P5 Archive Search User Guide**, ⌘?). The website is code.matx.ca.

## Browsing

- **Browse and Search DB.** The orange switch at the top left changes what the window shows: *Browse* lists
  the index on the P5 server, and *Search DB* searches what has been scanned. The blue **Browse** button
  beside the path lists that folder.
- **Starting roots.** `Volumes` covers external volumes and production storage on macOS clients;
  `mnt` covers P5 and other Linux clients. A site using something else can type it in.
- **The path field shows the path with its leading slash**, `/Volumes/MyServer`, and `/` alone is
  the top of the index. A path typed or pasted without the slash is accepted and gains one. Stored
  paths (scan paths, the database, exports) omit it, because the request supplies one.
- **Each server starts at its own top.** Choosing another server in the sidebar clears the path
  and the listing, so Browse lists that server's root, not the folder the last server was in.
- **File Size and Folder Size.** Only one is filled per row: a file has a file size, a directory has
  a folder size once analyzed.
- **Folders and the Archived, Volume/Media, Barcode and Modified columns.** P5 lists many folders
  without a volume of their own, even though everything in them is archived. Such a folder shows a
  green tick with its own archive date when P5 sent one; without one, Archived is a dash. Once the
  folder has been analyzed, Archived shows the newest archive date of what is inside, because a
  folder's own date is usually that of its first file. Hover to see the first date when it was an
  earlier day. Analyzing also
  fills in the volumes and barcodes those entries are on and the newest modification date of its
  files. Hover a cell to see that it came from the last scan. An orange x
  appears only on a file the index lists without a volume. Folders analyzed before version 2.14
  need analyzing again (Resume off) to fill these in.
- **Analyze** reports folders scanned, items indexed and total size, then resolves barcodes for the
  volumes it found.
- **Scan History.** **Tools ▸ Scan History…** lists every Analyze run, newest first: when it was
  started, the folder, how long it took, the size it read, folders, items and errors, and whether it
  completed, was stopped, or was interrupted by a quit or crash (no duration is known for those).
  **Export CSV** saves the list with the duration in seconds and the size in bytes and TB. A resumed
  run counts only what it read itself, not the folders it skipped. Runs from before version 2.14 are
  not listed.
- **Moving an index to another Mac.** **Tools ▸ Export Database…** saves one server's index, or
  every server's, to a single `.p5searchdb` file: the inventory, the analyzed folder sizes and
  what was found in them, the volume barcodes and, if you leave them ticked, the scan history and
  the server's connection details. On the other Mac, **Tools ▸ Import Database…** reads the file
  and lists the servers in it. Each one can be included or left out and given a different name.
  Importing under a name that already has items replaces them, and the sheet says how many; other
  servers are left alone. A server that is not set up on that Mac is added to the sidebar from the
  connection details, with an orange dot until you enter its password in **Manage Servers**; an
  HTTPS server will ask you to check its certificate the first time, as any new server does.
  Importing under a new name adds a second entry for the same P5 server. The file holds every
  path and file name in the index, so treat it as you would the archive index, and with
  connection details it also names the server's address and user. It never holds passwords,
  restore history or the configuration log. Without connection details nothing is added to the
  sidebar: the items are in Search DB, and browsing or restoring needs the server added under the
  same name. An import is a copy
  of what the other Mac knew when the file was made, and browsing or analyzing brings it up to
  date. Import is unavailable while Analyze is running.
- **Analyzing a whole index.** Pointing Analyze at a root takes as long as it takes, and the app stays
  usable while it runs. Each folder's size is saved as soon as that folder is finished, so Stop (or a
  crash, or quitting) loses nothing already done. Tick **Resume** next to Analyze and run it again
  from the same path to continue: folders the interrupted run finished are skipped. Leave Resume off
  for a fresh scan, which also refreshes everything. A folder with an unreadable subfolder is saved as
  *Partial* and is walked again on resume.
- **Analyze or Resume?** Both keep everything they find, and neither creates duplicates: rows are
  keyed on server, index, path and name, so running Analyze again updates rows that already exist
  and adds new ones. Nothing is deleted when a run starts, so an item removed from the archive
  since stays in the local database until you delete it. The only difference is which folders are
  asked of P5 again:

  | Situation | Use | Why |
  |---|---|---|
  | You pressed Stop, or the app quit, partway through | **Resume** | Skips the folders the interrupted run finished; only the rest are read |
  | A scan finished and you want anything archived since | **Analyze** (Resume off) | Resume would skip every folder as already finished and find nothing new |
  | A scan finished with *Partial* folders and you want to retry them | **Resume** | Only folders that were not complete are read again |

  A skipped folder still adds its saved size and file count to the totals, so the roll-up numbers
  come out the same. Resume only applies to the same server, index and starting path; for any
  other path there is nothing to resume and Analyze starts fresh, saying so in the log. Running
  Analyze with Resume off starts a new run, and that run replaces the resume point of the earlier
  one for that path.
- **The log** shows the most recent lines only. Everything is also written to a file per day in
  `~/Library/Application Support/P5ArchiveSearch/Logs/`.

### Names with + from P5 8.0.7

P5 8.0.7 can list `A+B.mov` as `A B.mov`. Since version 2.26 the app reads names from P5's `path`,
which is right. If you scanned an 8.0.7 server with an earlier version, delete those results and scan
again: a new scan alone does not remove the wrong names. Results from 8.0.6 are fine.

## Table columns, sorting and paths

Click a data-column header to sort; click again to reverse it. Names, types, paths, sizes,
volumes, barcodes and dates are sortable in Browse; Search also sorts Server and Index and now
includes Modified. **Info** stays unsortable because it checks only visible files. Sizes use
numeric byte counts, names/barcodes use natural ordering, and dates use parsed timestamps.
Unknown values remain last in both directions. Folder size, dates, volumes and barcodes use
the same scan aggregates shown in the cells, including values updated by a new scan.

Use **Columns** to show or hide optional columns. Browse and Search save their choices
separately; Name stays visible. **Reset Table** restores the default columns and sort. Hiding an
active sort column removes it from sorting; if no sort remains, Name becomes the sort column.

Paths have more default space and truncate in the middle. Hover to see the full path, or
right-click selected rows and choose **Copy Path / Copy Paths** to copy complete paths in table
order. Search groups **Fetch Barcodes**, **Delete Selected Records…**, and **Clear Database…**
in **Actions**; deletion still requires its existing confirmation and affects local records.
Selection counts show only rows in the current results.

## Preview and metadata

The **Info** column checks visible file rows in the background after scrolling settles. A filled
picture icon means P5 lists an attached preview; a filled tag means at least one metadata field
has a value. Faint outlines mean the check found neither for that indicator. A tiny dot means not
yet checked, and a warning icon means the check failed. Hover for the populated-field count,
check time, or error. An attached preview has not yet been downloaded or validated as an image.

Checks continue with the side panel hidden. They use a shared, bounded session cache: successful
availability checks are reused for five minutes, and failed checks have a 30-second retry cooldown.
Stale results are checked when the row becomes visible again. Opening or refreshing the inspector
updates the same indicators. Up to two background checks run together; offscreen work is cancelled.
The icons do not download preview images, fetch field labels, or crawl the entire index. Folders
are not checked. Metadata availability means populated fields, not completeness or verification.

Use the **Preview and Metadata** button beside the table’s export menu to hide or show the side
panel and reclaim space for long paths. The setting is shared between Browse and Search and is
remembered between launches. **View ▸ Show Preview and Metadata** (⇧⌘I) does the same.
Double-click a file to open its preview and metadata in a separate, resizable window, even with
the side panel hidden. Double-clicking a folder still navigates into it; **Browse parent folder**
remains available in a Search result’s context menu.

Select one file in **Browse** or **Search DB**. The right-hand panel checks its entry on the
source P5 server and shows the attached preview and populated metadata fields, using the index's
labels and field order. Turn on **Show empty fields** to include fields without values. Hover a
field label to see its underlying key.

Use the refresh button to check again after another app changes the entry. A preview can be
attached even when its image cannot be loaded; the panel reports that separately and keeps the
metadata visible. Missing passwords, unavailable servers and entries removed since the last scan
are reported without changing the cached search results. Folders and multiple selections are not
inspected. Demo servers do not supply preview images.

The panel itself only shows what P5 has. To make a new preview or fill empty metadata, right-click the file
in Browse and choose **Preview & Metadata**. For everything in a folder, use **Check Previews & Metadata**.
See [Previews & Metadata](#previews--metadata-and-weekly-reports). The panel and the icons read the file
again when the repair window closes.

## Movie previews

Select a file whose P5 clip is a video, or double-click it to open a details window. Once the preview
has downloaded, use the native controls for play/pause, seeking, volume and full screen. Playback
starts paused. Selecting another file, hiding the inspector or closing its window stops playback.
Metadata appears before the media has finished loading; an image or video error leaves it visible.

Images still display as before. Movies must be self-contained and playable by macOS; streaming
playlists and external media references are unsupported. A video preview may take longer to load
than a still. The limits are 16 MB per image and 256 MB per video. Playback uses a private temporary
copy, which is removed after the preview is released. Authentication and certificate settings remain
the same as for other preview requests. The Info column does not download videos.

## Tapes and barcodes

- The **volume** is P5's identifier for the medium; the **barcode** is what is printed on the tape
  and what you use to find it on the shelf.
- **An item spanning two tapes** is reported by P5 as two volume IDs in one field, such as
  `11041 11042`. Both barcodes are shown, comma separated. Both tapes are needed to restore it.
- **A partly resolved span shows no barcode** rather than one standing in for two. A half answer
  would be worse than none.
- **Tools ▸ Repair Multi-Volume Barcodes** combines spanned barcodes from data already cached. It
  contacts no server, so it also works for servers that are no longer configured.

## Imported volumes

An index rooted at **volume labels**, such as Imported-Volumes, has no `Volumes` or `mnt` at its top:
those return nothing. Its top level is the label of each volume, with the original folders inside.
Browsing an empty path lists those labels, so you can open one without typing it. (P5 answers the
bare index root with an error, so the app asks for it with an explicit `/`, which works.)

Each index is its own server entry, so an imported-volumes index is added once per P5 server, the
same way as any other index:

1. **Add a server entry for the index.** Manage Servers ▸ Add. Use the same address, port, user and
   password as your P5 server, and set **Archive Index** to `Imported-Volumes` (or whatever the
   index is called). Give it its own alias, such as `Production P5 (Imported)`, because two servers
   cannot share an alias and the cache is kept per alias and index.
2. **Find the volumes.** In the same sheet, under Scan Paths, click **Find imported volumes…**. It
   opens and searches at once. It lists the top level of the index, which is the labels, in one
   request. If the server will not list it, the app falls back to trying each volume's label and
   barcode as a top-level name, which takes a minute or two on a couple of hundred volumes and has a
   **Stop** button. It only reads.
3. **Add what it missed.** Only the fallback can miss a label (one with no volume record). If one is
   missing, open **Add names by hand**, paste them one per line (copying the Name column from the index in the P5 web
   interface works) and each is checked against the index. A name the index does not list is flagged
   and left unticked.
4. **Keep the ones you want.** Tick the labels and click **Add N as volumes**. They appear in Scan
   Paths. A label two volumes share is flagged, because a label-rooted path cannot tell them apart.
   Then **Save**.
5. **Browse them.** The drive icon beside the path field keeps `Volumes` and `mnt` at the top and
   lists this server's labels under *Imported volumes*. Pick one to open it.
6. **Scan them into search.** Search only covers what has been scanned, so finding the labels does
   not by itself make their files searchable. In the drive menu, **Scan all imported volumes into
   search** analyzes each label in turn. Or Analyze from one label, or set a Background Scan
   frequency so the scan paths are rescanned on a schedule.
7. **Search.** Search DB then finds the files, filed under the server entry and its index.

The labels belong to the server entry. Another P5 server with its own imported-volumes index gets
its own entry and its own Find. Run **Find imported volumes…** again after new volumes are imported.

- **A failed request says why**: the HTTP status and what it means, or the cause when there was no
  answer. P5 answers a wrong password with HTTP 400, not 401, and the message says so.

## Restoring

Right-click an archived file or folder, in Browse or in Search DB, and choose **Restore from P5**.
Select several with shift- or command-click to restore them together: the menu then reads
**Restore N items from P5…**, one sheet confirms them all with one destination, and each becomes
its own P5 job.
The item is looked up in the archive first, so what you confirm is something that was actually
found rather than something the app hopes exists. The sheet shows the server, index, source client,
path and archive entry.

- **The destination is on the P5 client, not necessarily this Mac.** You choose which client
  receives it and type, drop or choose a folder. **Choose…** opens the Finder's folder dialog,
  which can create a folder, but it names a folder on this Mac, so use it when the client is this
  Mac and type the path for any other. `localhost` means the P5 server itself.
- **Pick the restore client once.** The **P5 client** row chooses which client receives the files,
  and the folder must exist on that client. **Make Default** remembers the choice for that server.
  Without a default the sheet preselects `localhost`, the P5 server itself, when the server has one.
  A restore to a client that does not have the folder fails in P5 with "no files or folders found".
- **Restores are queued.** **Queue Restore** closes the sheet so you can keep searching. Queued
  restores are sent to P5 one at a time, in order. **Tools ▸ Restore Queue…** shows each one's
  status and progress, lets you remove one that is still waiting, and asks P5 to cancel one that
  has been submitted. Items still waiting when you quit are not remembered; restores already with
  P5 are picked up again next launch.
- **Caution: a missing folder is not created again.** P5 does not create the destination folder. If the
  original folder was deleted, renamed or moved, *Use the original folder* still fills in its path, but the
  restore fails and nothing is restored. Create the folder on that client first, or restore to another folder.
- **Nothing is restored in place by default.** There is no default destination. *Use the original
  folder* fills in the folder the items were archived from, and warns that anything there with the
  same name is replaced. It appears when everything selected came from the same folder.
- **A folder restores its whole subtree.** One request is sent and P5 does the recursion, including
  items this app has never scanned — so a folder restore can be larger than the folder looks here.
  It lands as a folder of its own name inside the destination.
- **It is submitted once, and never retried.** A second request would be a second job and P5 would
  run both. A submission that times out is reported as *delivery uncertain* rather than as a
  failure; check P5's job list before asking again.
- **Watching is not the job.** Progress shows P5's own phase and the tape or drive the job is
  working on, because a tape restore spends most of its life finding, loading and spooling before
  any bytes move. The app stops watching after a
  while and says so; the job carries on. Asking P5 to cancel is a request, and P5 accepting it is
  not the same as the job having stopped. Once P5 accepts, the queue shows *Cancelling*, and then
  *Cancelled* when P5 stops listing the job, which is how P5 reports a cancellation. If P5 refuses
  the request, the job was not cancelled and may still run.
- **It tells you which tape it needs.** Before you queue it, the sheet asks P5 which volume the item
  is on, whether it is online, and where it is. A restore from an offline tape is still worth
  starting — P5 waits and asks for the tape — but you will know that is what is happening rather
  than watching nothing move. An item spanning tapes needs all of them.
  P5's **location** field is shown in its own right, not folded into the status: it is
  operator-editable, and a site without a barcode reader may use it to record which cassette this
  is, in which case it is the only thing identifying the tape someone has to fetch.
- **It carries on without you.** A restore still running when you close the app is picked up again
  next time it opens: the P5 job number is recorded as soon as P5 accepts it, so there is something
  concrete to ask about. A job P5 has since pruned is reported as no longer listed, not as a
  failure.
- **Tools ▸ Restore History** lists every restore asked for, including the ones that did not finish,
  with its full path and archive entry. **Export CSV** saves every restore on record.
- **Nothing was restored** means P5 finished the job but no file came back. Check the job and the log in P5 for the
  reason. The destination folder may be missing. P5 can also list a disk volume as online while its storage is not connected, so check that too.

### Settings (⌘,)

How long to keep watching a restore, and how often to check. The defaults suit a tape restore
rather than a single file: watch for eight hours, check every four seconds at first and less often
as the job goes on, down to once a minute. Set the watch to `0` to keep watching until the job
finishes. Checking less often matters on a long job — over eight hours it is a few hundred requests
rather than several thousand, to a server that is busy doing the actual work.

The **Database** section shows how much disk the database takes, counting the recent changes kept
beside the main file, and the items and scanned folders stored for each server. **Show in Finder**
reveals the file. **Compact** gives back the space left behind by deleted items; a database that
has had a lot deleted from it can be many times larger than what it still holds. The window may
pause while it runs, and it is unavailable during Analyze.

Not yet: checking the restored files against the catalogue.

## Previews & Metadata and weekly reports

In Settings (⌘,), enable **Check matching folders during Analyse**. Folder names are comma-separated
exact components, such as `Outputs`, `Exports`, or `Masters`. Rules apply to every server/index
being analysed, within that Analyse root. Choose descendants, exact case, exclusions and applicable
file extensions. With no required P5 field IDs, metadata presence means any populated field;
with IDs configured, each must have a nonblank value. IDs are index keys, not display labels.

The rules apply to manual Analyse and existing scheduled scans. One entry check runs at a time,
using the existing authenticated, certificate-aware reader and its short detail cache. Preview
bytes are not downloaded. Unsupported extensions are not applicable, disabled checks are not
requested, and failed reads are unknown. A missing field or attachment is not a damaged archive.
Coverage-enabled Resume revisits inventory folders (including already indexed folders) to finish
coverage; stop retains observations and marks the audit incomplete. Depth-limited scans are partial.

**Check P5 volumes and tape availability** saves volume IDs, barcodes, labels, locations, online and
enabled flags, raw state and check time. A per-run cache avoids repeat volume reads for up to one
minute. All listed volumes must be online/enabled with a recognized state to show **all listed media
online**. Offline media needed for missing enrichment is flagged for operator tape loading; disabled
or suspect media is blocked, and incomplete flags or failed reads stay unknown. Missing barcodes
retain label, volume ID and location. Availability is advisory and can change: exact-version media,
alternative copies, drive health, scratch capacity and source paths still need validating before a
future restore. Fully enriched offline entries remain in saved results but do not create a missing-
enrichment exception solely because their tapes are offline.

Open **Tools ▸ Previews & Metadata** for saved results, initially filtered to exceptions. Turn the filter
off to see present/not-applicable results too. Click a column heading, such as **File name**, to sort; sorting covers
every file listed, then the table shows the first 500. Unsorted, it shows the latest 500 observations. Reports
include all saved observations and run summaries. The ledger is
`~/Library/Application Support/P5ArchiveSearch/ArchiveCoverage.sqlite` (plus SQLite WAL/SHM while
open). It is separate from inventory reset, compaction and `.p5searchdb` transfer; those operations
do not export, erase or certify coverage. Copying a live SQLite file is not a supported backup.

Enable **Generate weekly reports while the app is running**, then select day, hour, time zone and
output folder. The default is Thursday 07:00 in the Mac's configured zone. Enablement starts the
schedule; **Generate Report Now** is available immediately. Reports default to
`~/Documents/P5ArchiveSearch/Coverage Reports`. Each completed report folder contains an `index.html`
and separate per-connection/index `exceptions.csv` and `report.html` files. Archived paths are included;
keep the destination appropriate for that client's data. Nothing is emailed or published.

Reports use saved results, not a new server crawl. They carry unresolved older exceptions forward,
flag observations older than seven days, preserve unknowns and incomplete runs, and include volume
readiness and operator next actions. Resolved rows disappear only after a fresh successful check;
a vanished file is not inferred to be repaired. Changed policy/connection observations retain their
fingerprints so old evidence is not presented as new policy coverage. Interrupted/running/partial
runs cannot establish full-scope coverage. A presence-only preview check is not a decode test; metadata
presence is not value correctness; neither is post-archive restore verification.

The app must remain running to generate scheduled reports. After quitting or a missed schedule,
the next launch generates one current snapshot rather than inventing reports for each missed week.
Report failures leave previous completed folders intact and show an error in Settings/results.
Analyse and weekly reports do not restore or update P5. The explicit repair workflow below performs those steps only from its repair controls. No schema fields are created.

### Check any directory

Choose **Check Previews & Metadata…** beside Analyze to check the current directory and its descendants, or right-click a folder in Browse or database Search and choose **Check Previews & Metadata Here…**. These commands temporarily bypass named-folder matching and enable preview, metadata and volume checks. Extension eligibility, exclusions and the scan depth limit still apply. Search uses the cached record's original configured server UUID and index; it does not silently substitute the sidebar server. These commands do not change saved Analyse rules.

To work on files straight from the Browse list, select one or more, right-click and choose **Preview & Metadata**:

- **Make New Preview…** makes a missing preview or replaces the one in P5. Metadata is not changed.
- **Fill Empty Metadata…** fills only empty fields. Previews and existing values are not changed.
- **Make New Preview and Fill Empty Metadata…** does both.

The app reads the files from P5 first, then opens the repair window. Nothing is restored or changed until you choose **Fix** there. Files with nothing to do are listed with the reason. A choice is grey when it does not fit the selection, such as a preview for a sound file. For a folder, use **Check Previews & Metadata Here…**. In Search DB, find the file with **Browse parent folder** first; the menu is only in Browse. Existing metadata values cannot be overwritten.

For recurring Analyse checks across all directories, enable **Check all folders within the selected directory** in Settings, or leave the folder-name list blank. Use named rules such as Outputs for a narrower recurring scope. Existing 2.22 observations and rules remain readable.

### Restore and fix previews and metadata

Open Settings with the top-right gear, the app menu or ⌘,. Settings uses a light left sidebar: **General**, **Database**, **Restores**, **Previews & Metadata**, **Repair Scratch** and **Weekly Reports**. It reopens on the last category. Existing preference values are retained.

1. Use **Check Previews & Metadata** for the current directory, or right-click a folder and check there. Without a completed folder Analyse in the last 24 hours, the app offers **Analyse & Check**. The empty state explains when no check has run. A recent inventory can be rechecked; **Analyse Again** discovers newly archived files. Named Outputs rules remain available for recurring Analyse checks.
2. The folder check downloads and validates attached previews. Missing attachments, confirmed broken previews and access failures are separate results. Authentication/network failures stay **unknown**. For recurring Analyse, enable **Validate attached previews (download and decode)** when needed; presence-only checks remain the lighter default.
3. Choose **Fix All N Files…** for every file with a missing or broken preview, missing metadata, or both. **Fix Only** limits the run to files needing a preview or files needing metadata; a file that needs both is fixed completely in either. You can also select specific rows and choose **Fix Selected**. Reading metadata can need a full restore when no matching original is accessible, so check the media line in the repair window first. The repair session keeps its original file list, so completing a test does not remove its controls. Work with one connection/index at a time.
4. **Use accessible originals first** is enabled by default. A readable regular original must match the archived size/date. If archive and mounted paths differ, configure the archive-to-worker prefix mapping under **Locations, tools and metadata mappings**. Map the P5-server view separately if needed. A hidden `.p5-search-enrichment` folder beside the original holds an owned per-file staging directory; the original is never changed. Accessible matching originals can be enriched while their tapes are offline.
5. A scratch folder is optional. With none set, a file whose original cannot be read is restored into a hidden `.p5-search-enrichment` folder where the original was, never over a file there, and that folder is removed afterwards. This needs the original folder to exist, because P5 does not create it. The repair window says before the run starts when it is gone. To set or clear the scratch folder, open **Settings ▸ Repair Scratch** and choose **Save Scratch Setup**; **Clear Scratch Folder** empties all three paths. An open repair window takes the change over and shows the folder it will use above its buttons. The same fields are in the repair window, in the closed section **Locations, tools and metadata mappings**. If a scratch folder is set but missing, the repair window warns and those files are not restored; no other folder is used. The setup is kept when you trust a new certificate for the same server. Set the same shared folder as seen by the worker/Mac, restore client and P5 server, plus the restore client ID and ffmpeg/ffprobe paths. The picker uses a hidden `.p5-search-scratch` folder. Paths and permissions must allow P5 to write restored files and consume staged previews. Optional **Test Scratch Access** checks an owned marker; it is no longer a required checkbox step. A local temporary folder works only when all participating services share that filesystem.
6. Choose **320, 640 or 1280 px** for **JPEG long edge** in Settings ▸ Previews & Metadata or the repair window. The default is **640**. Aspect ratio is preserved and small sources are not enlarged. For example, a 1920×1080 source becomes 640×360; a 1080×1920 source becomes 360×640. The selected size is saved with each repair plan.
7. Review the automatically suggested mappings to existing P5 text fields, or adjust them in the disclosure. ffprobe supplies supported technical facts; populated metadata and protected CopyTrust fields are preserved. No schema is created, and ExifTool is not run. Coordinate other writers targeting the same entries before starting.
8. The blue primary action is **Fix All N Files** before a run; **Fix One File** is available for a trial when there is more than one file; with one file the button is **Fix File**. After that run, use **Retry/Continue** for unfinished work, or the blue **Done** button to close. Each file advances through fresh identity checks, original access or online restore, preview generation, metadata extraction, one combined update, readback and owned staging cleanup. There is no 20-file batch cap. Per-file held/skipped reasons remain visible. **Fix All** keeps working previews; only **Make New Preview** and **Replace Previews** replace one, and the old picture is not kept. A broken attachment is replaced only after its path and broken state are freshly reconfirmed.
9. Restores require every referenced volume to be freshly confirmed online, enabled and healthy. Offline tapes remain exceptions with barcodes for manual loading; unknown or blocked media also hold the restore. A successful job must produce a matching size/date source at the worker path. This identity check allows up to 4096 bytes of archive-size overhead and rejects multiple instances; it is not checksum recovery proof.
10. **Stop After Current Request** stops further progression without canceling a P5 job or replaying an uncertain write. Restarting or running the remaining files resumes saved states. If two restores in a row from one volume return nothing, its remaining files are held and nothing more is submitted for them. Check that the volume's storage is connected to the P5 server and that the restore folder is writable, then choose **Retry/Continue**. Files that already failed are tried again in a new repair window. An uncertain restore requires its verified P5 job ID from the unique repair description; an uncertain update offers **Verify Update — Read Only**. Unconfirmed work retains staging. Successful P5 readback plus consumption of the staged JPEG is required before cleanup. Cleanup failures offer a retry and never delete originals.

Saved observations reflect confirmed repairs; generate a new weekly report to see the latest exceptions. Existing reports remain historical snapshots. Fields that cannot be extracted or mapped remain exceptions even when a preview repair succeeds. Private JSON receipts and generated JPEGs remain in `~/Library/Application Support/P5ArchiveSearch/PreviewRepairs`; review client paths before sharing them.

### Repair status and saved logs

Aliases, symbolic links and `._` files are not media, so the check marks them **Not media — skipped** and **Fix All** leaves them out. The rules are: anything in a `Final Cut Relink Aliases` folder, names starting with `._`, items P5 records as 0 bytes, and videos under 4 KB. A very small video can also be an empty or damaged file, so choose **Show N not media** to review them. **Fix Selected** can still try one. Run **Analyse Again** to apply the size rules to results saved by an earlier version.

The preview comes from 10% into the video, or 30 seconds in for a long one. If that frame is black, the app tries the middle, 25%, 75% and then the first frame. **Only black frames were found** means every frame it tried was black, and the brightest was used.

**Some metadata missing** counts files that have metadata in P5 but not in every field their type can fill: kind, frame size, codec, frame rate and duration for video; kind, codec, duration and audio for audio; kind, frame size and codec for stills. Timecode, reel, camera, capture date and description are never counted, because many files do not contain them. Each empty field has a button with its count, such as **Duration 14**. Choose one to list only those files, or **All**; choose it again to go back. Settings ▸ Previews & Metadata lets you choose which fields count, and the list updates without another check. **Fix All** leaves these files out. Choose **Fill Empty Fields in N Files…** to fill every empty field in the listed files, or select some rows first to fill only those. Nothing starts until you confirm in the repair window, which shows the archived size and how many files are on offline media. Only empty fields are written. Reading them needs the whole file, so P5 restores all of it if there is no matching original on storage. **Nothing more to add** means the file was read but has no value for its empty fields. They are then shown as **Not in this file** and stop counting until the file is archived again. Results from earlier versions say **Present, fields not checked** until you check the folder again.

When **Validate attached previews** is on, a check reports **Black preview** for a picture that is almost completely black. Choose **Show N black** to list them. To make new ones, select the files and choose **Replace N Previews…**. The old pictures are not kept. **Fix All** never replaces a working preview.

During a run, the file being worked on is blue with a spinner and its current step. A green tick means finished in this session, and an orange triangle means it needs attention. Dimmed rows are still waiting; **Last attempt** under a dimmed row is the result of an earlier session, not of this run. **Follow current file** keeps the live row in view; turn it off to read other rows while files are processed.

Before a repair run, **Fix All** is the blue primary button and **Cancel** is secondary. The initial results listing highlights **Fix Selected** when eligible rows are selected, otherwise **Fix All**. Only after work stops or finishes does **Done** become the blue primary button; it closes the repair window. A finished run can include files needing attention. The per-file results distinguish:

- **Waiting to start**: a local plan was saved; no preview or P5 update has been submitted.
- **Blocked — not submitted**: a preflight failed; select the row for its reason.
- **Generated — not submitted**: extraction finished and the update has not yet been sent.
- **Update unconfirmed**: inspect or verify the saved write intent; never resubmit it blindly.
- **Done — verified in P5**: the requested generated preview/update was confirmed by readback.
- **No preview possible**: the available tools could not decode a visual frame. Empty/corrupt files and unsupported decoding can cause this. The diagnostic explains the observed failure; it is not a claim that no other tool could ever read the media.
- **Metadata saved · no preview possible**: usable metadata was applied, while the preview still needs attention. This is counted separately from a successful preview repair.

**Show Repair Logs** opens `~/Library/Application Support/P5ArchiveSearch/PreviewRepairs`. Each attempt has a private JSON receipt. Starting with build 59 it also has a chronological `.log` recording state changes, tool attempts, bounded failure output and confirmation. Select a row to open its log or receipt. Generated JPEGs are retained there only when successfully created; a JPEG file alone does not prove attachment to P5. Historical attempts retain their original receipts; no tool history is invented for them. The general daily activity logs are in `~/Library/Application Support/P5ArchiveSearch/Logs`.

No-preview attempts are not repeatedly retried in the same captured session. Correct the media/tools and open a new repair session to retry; recheck the folder if archive contents changed. Weekly exceptions retain failed preview diagnostics; metadata-only success does not clear a missing-preview exception. Logs and receipts can contain archive paths, so review them before sharing.

### Still-image tools and restore diagnostics (build 60)

Local JPEG/PNG/TIFF and other supported stills use built-in **ImageIO** for source inspection, metadata and orientation-aware thumbnail generation. ffprobe/ffmpeg are not required for this native path. Source dimensions/type and available TIFF make/model/description can fill mapped empty fields; unsupported metadata is not invented. ExifTool is not required by this implementation.

Videos use **ffprobe** for metadata and **ffmpeg** to extract a bounded RGB PNG frame. ImageIO then encodes the final JPEG. The same strict JPEG validation remains in place. This avoids the observed case where ImageIO rejected a direct ffmpeg-generated JPEG while accepting the PNG frame and native JPEG. Remote workers use ffprobe/ffmpeg as needed, with final JPEG encoding on the Mac. Per-file results identify the tool path actually used.

Every result shows its explanation directly under the filename; select the row to expand details in place. Metadata-only outcomes no longer claim a generated JPEG was retained when none exists. Restore failures save P5 status/completion, error/resource where supplied, and completed-job protocol/report. **Refresh P5 Failure Reason — Read Only** updates existing failed attempts without submitting another restore. A server that reports only an exception and incomplete file count has not supplied a detailed cause; the app says so rather than inferring one from online tape availability.

Terminal failed restores are not retried repeatedly within the same captured session. Resolve the server/media issue, recheck the folder and explicitly run a new repair to retry. Unknown restore/update intents retain the existing reconciliation rules and are never automatically replayed.

### Fresh Fix All sessions and batch reports (build 61)

Fix All and Fix Selected now open a single identified session carrying its file list. They use the same per-file worker. A new session freshly attempts each selected unresolved file; historical no-preview/generation/restore failures do not suppress that attempt because of their timestamps. **Retry/Continue** skips files processed in this session only, so it does not repeat a file already done with **Fix One File**.

Old unsubmitted plans are superseded with a new receipt, retaining their history and any old owned staging. Running restores resume their saved job IDs. Uncertain restore/update intents are retained for monitoring/readback or reconciliation and are never blindly resubmitted. Before repeating a completed preview repair, fresh P5 checks can identify it as Already healthy without another write.

Open **This Batch Report** after a run to inspect fresh attempts, resumed work, preflight blocks and files already processed in this session. Reports are saved in `~/Library/Application Support/P5ArchiveSearch/PreviewRepairs/Batches`. A blocked or corrupt file does not prevent later files from being attempted. Recheck/Analyse remains necessary to discover newly archived files or changed archive instances; it is not a mandatory way to clear a historical failure cache.

### Tested workflow and FCP proxy-alias limitations

The operator trial found the build-61 UI usable after the fresh-session corrections. It exercised directory checks, Fix All/Fix Selected, per-file explanations, logs/history and Done. A selected playable file was successfully repaired; intentionally corrupt/empty sources produced no-preview diagnostics. Mixed batches, fresh retry sessions and no-replay behavior also have automated regression coverage. This evidence does not certify every file format, remote worker, NAS mapping or LTO recovery path.

Use this operating sequence:

1. For a few files, right-click them in Browse and choose **Preview & Metadata**. For a folder, **check the directory** or accept **Analyse & Check** when no recent inventory is available. Use **Analyse Again** to discover newly archived files or changed instances. Confirm the server, index and scope.
2. Inspect missing/broken previews, missing metadata and media availability. **Fix Selected** is primary for eligible selected rows; otherwise choose **Fix All**. Opening Repair History is a separate read-only review action.
3. Keep accessible originals first when appropriate. Configure original/server mappings if the paths differ, and a shared scratch folder if you want one; source size/date must match the archived instance. Verify that the worker, restore client and P5 server can use their configured views.
4. Start with **Fix One File** if a trial is useful, then **Retry/Continue** for the rest of that session. A new repair session makes fresh attempts at historical failures. Running jobs and uncertain writes retain their durable state instead of being blindly resubmitted.
5. Review **Done — verified in P5**, **Already healthy**, partial metadata results, no-preview outcomes and restore failures separately. Inspect the tool sequence, inline explanation and per-file log/receipt. **Open This Batch Report** records fresh, resumed, blocked and session-skipped work.
6. **Done** becomes primary after a run finishes. It dismisses the window; it does not mean every selected file succeeded. Generate a new weekly report for the latest saved exceptions; earlier reports remain historical snapshots.

FCP proxy references need special interpretation:

- A POSIX symbolic link or Finder alias is a reference to media and may not contain video/image bytes that ImageIO or ffmpeg can decode. A media-looking filename does not change the object type.
- The original-first path requires a readable regular, non-symlink source with matching archive size/date. Native ImageIO source access uses no-follow opening. The app does not automatically resolve/relink Finder aliases, follow symbolic links to unrelated targets, or replace an archived alias with its referenced media for enrichment.
- A restored reference can therefore end as **No preview possible**, a source-validation hold, or **Restore failed — see P5 reason** before preview processing. The check marks the aliases and links it recognises as **Not media — skipped**; these outcomes apply to any it does not recognise, or that you choose with **Fix Selected**.
- None of those results, on their own, proves that the referenced media is corrupt. Inspect the original/reference and locate the actual archived media entry when its preview/metadata needs repair. Repairing a preview does not repair an FCP proxy relationship.
- Use **Refresh P5 Failure Reason — Read Only** for a failed restore when available. P5 can return only an exception and an incomplete file count, with no detailed per-file cause. The app preserves what P5 supplied and states that limit; it cannot infer the missing cause from online media status.

Offline tapes still require manual loading. Missing previews/metadata, an alias outcome, online volume flags and successful enrichment are separate from checksum-based archive recovery verification. Coordinate other writers targeting the same entries.

## Servers and their names

Cached items record which server they came from by identity — an internal id plus the address they
were scanned through — not only by name. That is what lets you rename a server without losing them.

- **Renaming** offers to bring the cached items along. Accepting keeps one name for that server.
  Declining leaves them under the old name, where they become orphaned and the next scan stores a
  second copy of every file under the new name.
- **Two servers with one name** is refused. Items are stored per name, so they would overwrite each
  other's records.
- **Tools ▸ Identify Orphaned Servers…** finds items naming a server you no longer have, asks each
  configured server whether it holds a sample of their paths, and offers to adopt only an
  unambiguous result — one plausible server, and no other answering server matching anything. A
  server that does not answer is reported as *not ruled out* rather than counted as a miss, and
  each result can be expanded to show every server tried and each path with whether it resolved.
- **Filing under one name.** Once adopted, items keep their old name until you file them under the
  server's current one. That removes duplicates, where the same file was cached under two names,
  keeping whichever copy was scanned more recently. It discards rows, so it asks first.
- **A server added by Import Database** is a new entry on this Mac: it has the address, user and
  index from the export but no password and no trusted certificate, and it scans manually until
  you set a frequency. The imported items are filed under it straight away.

## HTTP or HTTPS

P5 answers the same requests two ways: in the clear on port 8000, and over TLS on port 8443. Which
one a server offers is decided when P5 is installed, so **each server has its own Protocol
setting** rather than there being one switch for the whole app.

| | |
|---|---|
| **Leave it on HTTP** | What P5 uses unless TLS was deliberately enabled, and what every server added before 2.7 is set to. If you reach your servers over a VPN such as Tailscale or WireGuard, that connection is already encrypted before P5 sees it. |
| **Switching to HTTPS** | Moves the port to 8443. A port you typed yourself is left alone. The server has to actually offer TLS there — not all do. |
| **Check Certificate** | P5 ships a self-signed certificate macOS will not accept on its own, so HTTPS needs one decision from you. This shows the fingerprint and subject of the certificate the server really presents, and whether macOS trusts it. |
| **Trusting it once** | Records that exact certificate for that server. If the server later presents a different one the connection is refused rather than quietly accepted. |
| **A real certificate** | Needs nothing. Ordinary verification succeeds, nothing is pinned, and renewals keep working without asking again. |

The setting applies everywhere the app talks to P5 — browsing, scanning, restoring and the
orphaned-server check — not only to the screen it was set on.

Sharing a server list carries the protocol but never a trusted certificate: that is a decision made
on one machine about one server, and inheriting someone else's silently would defeat the point of
making it.

## When a server's certificate changes

A server pinned to one certificate that presents a different one is refused. The app shows a sheet
once per server per session with the trusted and presented fingerprints, and what the server last
reported (its P5 release and build, and when). **Review Certificate…** opens the certificate sheet;
trust the new certificate only if you know why it changed. A P5 upgrade, a reinstall or a renewal
can replace it, and so can something between this Mac and the server.

The first time a server is selected in a session, the app reads its P5 release and build and, over
HTTPS, its certificate, and keeps them with the server entry. A change is written to the
configuration log. This is stored locally and sent to nobody.

Double-click a server in **Manage Servers** to edit it.

## Scheduled scans

Each server carries a scan frequency and a list of paths. Daily and weekly scans run in the
background; Manual means only when you ask. Scan paths are stored without a leading slash.

## Exporting

The **Export** menu in Browse and Search DB, or **File ▸ Export List** (⌘E for This List), saves a CSV:

| Export | What it holds |
|---|---|
| **This List** | The rows on screen, or only the selected ones |
| **Folder List** | Folders below the start folder, down to a level, without their contents |
| **Projects Only** | One row per project folder, with its volumes and barcodes |
| **Projects and Barcodes** | One row per project and tape, with what that tape holds of it |
| **Files** | Every file below the start folder |
| **All Folder Sizes** | Every analyzed folder at and below the start folder |

- **Levels.** Level 1 is the folders directly inside the start folder. From `/Volumes/NAS/Projects`
  with a folder per year, the projects are at level 2. **Only level 2** leaves the years out.
- **File name.** *Simple* is the kind of list alone, the same every time, for a saved import that looks
  for one name; the Save dialog asks before replacing the last file. *Folder* adds the server, the last
  folder, and the date and time; *Full path* adds every folder. A Folder List also says how many levels
  deep it goes, and a search its words and filters. The sheet shows the name.
- **Show accents correctly in Excel** adds a marker Excel needs to read accented names. Turn it off for
  imports into other apps.
- **Project number.** A pattern reads it from the start of the folder name. The default takes
  a whole number or none: 2024-001A and 2024-001-02 give no number. A folder that does not match is
  still exported.
- **Blank is not zero.** A folder that has not been analyzed has no size, and the sheet says how many
  there are. A folder analyzed before 2.14 has no volumes until it is analyzed again.
- **Archived** is the newest archive date of the files inside, date only. *First Archived* and *Last
  Archived* have the times. It says some files are archived, not that all of them are.
- **Date Source** says where Archived came from. *Files*: read from the files, all of which are in the
  database. *Scan total*: kept by Analyze; the first date is then the folder's own. *Folder entry*: P5's
  date on the folder, which is usually its first file's, because it has not been analyzed.
- **Sizes and dates per tape** need exactly the files of a complete scan in the database. Without
  them, a project on one tape gets the project's own totals, and one on several tapes is left blank
  there. The project's dates are always given where they are known.
- **A file on several volumes** counts in full on each, and *FilesAlsoOnOtherVolumes* says how
  many there are, so sizes per tape can add up to more than the project.
- **Archived Path** is the path in P5's index. It is usually where the files were archived from. The
  P5 client is not recorded.
- **Volume** is P5's volume ID.
- **Importing into a database.** Project list columns are letters and digits only, so they can be field
  names. In FileMaker, match on the last column, *ImportKeyTape* in Projects and Barcodes or
  *ImportKeyProject* in Projects Only, keep every number and barcode as text, and to import
  again show all records and use "update matching records". *ExportDate* shows which records the
  latest import did not touch. The keys are built from the server name, so renaming a server changes
  them. A project missing from an export is not proof that it was never archived.

The scan history has its own CSV export in **Tools ▸ Scan History…**.

**Tools ▸ Export Database…** is a different kind of export: not a report to read, but the index
itself in one `.p5searchdb` file, for **Tools ▸ Import Database…** on another Mac. See *Moving an
index to another Mac* under Browsing.

## Where things are kept

| What | Where |
|---|---|
| Local database | `~/Library/Application Support/P5ArchiveSearch/P5InventorySearch.sqlite` |
| Analyze logs | `~/Library/Application Support/P5ArchiveSearch/Logs/` |
| List exports | Wherever you save them |
| Scan history CSV, and Browse results if Settings keeps them | `~/Documents/P5ArchiveSearch/` |
| Database exports | Wherever you save them |
| Server list | Application preferences |
| Passwords | The login Keychain, one entry per server |

The database holds everything scanned and can be large; Settings shows its size and what each
server holds. It is worth including in a backup, and worth exporting (Tools ▸ Export Database…)
before a maintenance action that discards rows. The file does not shrink when rows are deleted
until you use **Compact** in Settings.

## The two logs

- **Activity Log** (Tools) — what the app has done this session: scans, browses, barcode lookups,
  maintenance. It goes when the app quits, and also appears in the pane at the bottom of the main
  window. Both views remain selectable and responsive when the session has accumulated many lines.
  Scans and restores are also written to a dated file in
  `~/Library/Application Support/P5ArchiveSearch/Logs/`, which **Tools ▸ Reveal Logs** shows. In it,
  `[RESTORE]` lines give the path asked for and the entry P5 returned, and `[NAME]` lines list files
  whose name P5 reports differently from their path. To check a restore, compare its `[RESTORE]` line
  with the full path in **Tools ▸ Restore History**.
- **Configuration Log** (Tools) — what has been changed, and when: servers added, renamed, edited or
  removed, field by field, plus items identified, merged or repaired, and every database export
  and import. It persists. **Passwords are never recorded**; a password change appears as an event
  with no value, old or new.
