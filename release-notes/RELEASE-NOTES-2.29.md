# P5 Archive Search 2.29 (build 75)

[Download DMG](https://github.com/macvfx/p5ArchiveSearch/releases/download/2.29%2B75/P5-Archive-Search-2.29.dmg) · [SHA-256](https://github.com/macvfx/p5ArchiveSearch/releases/download/2.29%2B75/P5-Archive-Search-2.29.sha256.txt) · [User guide](../USER_GUIDE.md)

The last published version was 2.25. These notes cover everything since then, including 2.26, 2.27 and 2.28.

## Fixed

- **File names from P5 8.0.7.** P5 8.0.7 lists a name with `+` as if it had a space, and the app saved that name. A restore could miss the file or pick a different one, and folders with `+` in the name were not scanned, so sizes came out low. Names with `:` had the same problem.
- A file or folder name with a carriage return in it broke its row in the scan history CSV.

## New

- **User Guide with a sidebar.** The guide under Help (⌘?) has a sidebar of topics, in sections, instead of one long page. It opens at the topic you last read.
- **Use the original folder** now appears when you restore several items that all came from the same folder. It was only there for a single item.
- **Restore History** shows each restore's full path and P5 archive entry, and exports every restore as CSV.
- **Restores in the daily log.** A `[RESTORE]` line gives the path asked for and the entry P5 returned.
- **Mismatched names in the daily log.** Scans and browsing write a `[NAME]` line when P5's name and path disagree. At most 200 per folder are listed; the rest are counted.
- **Tools ▸ Reveal Logs** shows today's log file in the Finder.

## After updating

- If you scanned a P5 8.0.7 server with an earlier version, delete those results and scan again. A new scan alone does not remove the wrong names. Results from 8.0.6 and earlier are fine.

## Known limits

- P5 sends no path for some folders above an archived selection. If such a folder has `+` in its name, P5 8.0.7 gives the app no way to find it, and it is reported as an error.
- Items from different folders have no single original folder, so they still need a destination you type or choose.

## Requirements

macOS 14.6 or later, on Apple silicon or Intel. The app and DMG are Developer ID signed and notarized. Repairing video previews and metadata needs ffmpeg and ffprobe.
