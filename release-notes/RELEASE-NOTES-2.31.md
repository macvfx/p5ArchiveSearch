# P5 Archive Search 2.31 (build 85)

[Download DMG](https://github.com/macvfx/p5ArchiveSearch/releases/download/2.31%2B85/P5-Archive-Search-2.31.dmg) · [SHA-256](https://github.com/macvfx/p5ArchiveSearch/releases/download/2.31%2B85/P5-Archive-Search-2.31.sha256.txt) · [User guide](../USER_GUIDE.md)

The last published version was 2.29. These notes cover everything since then, including 2.30.

## New

- **Fix files from the list.** Right-click one or more files in Browse and choose **Preview & Metadata** to make a new preview, fill empty metadata, or do both. The app reads the files from P5 first, and nothing changes until you choose **Fix** in the window that opens. Files with nothing to do are listed with the reason.
- **File name column** in the Previews & Metadata list. Every column can be sorted, and all of them are wide enough to read.
- **No scratch folder needed for repairs.** With none set, files are restored into a hidden folder where the original was, never over a file there, and the folder is removed afterwards. **Clear Scratch Folder** in Settings ▸ Repair Scratch turns this on.
- **A warning before you start** when the scratch folder is missing, or when none is set and the original folder is gone.

## Fixed

- A restore that brings back no files now says **Nothing was restored**. It shows P5's reason when there is one, such as a missing destination folder, or names the volume to check. Before, it said only "Completed with warnings".
- When a volume cannot be read, a repair run stops after two restores in a row that return nothing, and holds the volume's remaining files. Before, it submitted a restore for every file. Connect the storage, then choose **Retry/Continue**. Files on other volumes go on.
- Restore History shows P5's result for a finished restore instead of `<empty>`.
- Trusting a new certificate for a server no longer loses its repair scratch setup.
- A scratch folder changed in Settings reaches a repair window that is already open.
- Buttons and counts read correctly for one file, such as **Fix File**.
- The Browse / Search DB switch is orange, so it no longer looks like the blue Browse button.
- Help and the user guide match the current buttons and menus.

## Known limits

- P5 does not create a missing destination folder. If the original folder was deleted, renamed or moved, a restore to it fails and nothing is restored. Create the folder first, or restore to another folder.
- Existing metadata values are never overwritten. Only empty fields are filled.
- The **Preview & Metadata** menu is in Browse, not in Search DB.
- A volume is held only during repairs. Restores you queue yourself are still submitted one by one.

## Requirements

macOS 14.6 or later, on Apple silicon or Intel. The app is Developer ID signed, and the app and DMG are notarized. Repairing video previews and metadata needs ffmpeg and ffprobe.
