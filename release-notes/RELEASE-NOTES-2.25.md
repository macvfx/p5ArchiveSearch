# P5 Archive Search 2.25 (build 71)

[Download DMG](https://github.com/macvfx/p5ArchiveSearch/releases/download/2.25%2B71/P5-Archive-Search-2.25.dmg) · [SHA-256](https://github.com/macvfx/p5ArchiveSearch/releases/download/2.25%2B71/P5-Archive-Search-2.25.sha256.txt) · [User guide](../USER_GUIDE.md)

## New

- **Some metadata missing.** Before, one filled field was enough for a file to pass a check. Now the check finds files that have some metadata but not every field their type can fill. A button for each field, such as **Duration 14**, lists those files.
- **Fill Empty Fields** fills every listed file, or only the rows you select. Only empty fields are written. The repair window first shows the archived size and how many files are on offline media.
- **Fix All covers metadata too.** It now includes files that have a good preview but no metadata. **Fix Only** limits a run to previews or metadata. Partly filled files are left out; use Fill Empty Fields for those.
- **Black previews.** When previews are validated, a check reports pictures that are almost completely black. **Replace Previews** makes new ones for the files you select. The old pictures are not kept.
- **Not media.** Finder aliases, symbolic links, `._` files and items too small to be video are marked and skipped, with the reason shown.
- **Clearer progress.** The file being repaired is highlighted, a progress bar counts the rest, and results from an earlier session are labelled **Last attempt**.

## Fixed

- Complete previews made by ffmpeg from ProRes and other 4:2:2 or 4:4:4 video were reported as cut short, so Fix All could restore originals to replace good pictures.
- Videos that open on black, or fade up from it, got a black preview. The picture now comes from 10% into the video, and black frames are avoided.
- A file that needed only metadata could be restored when no fields were mapped, so nothing could be saved.
- A metadata-only repair that added nothing said "Preview failed".

## After updating

- Check a folder again to include results saved by an earlier version.
- Use **Analyse Again** to apply the not-media size rules to older results.
- Settings ▸ Previews & Metadata chooses which fields count as missing.

## Known limits

- Filling metadata needs the whole file. Without a matching original on storage, P5 restores all of it, even for one field.
- The repair window counts files on offline media but does not list the tapes to load.
- A very small video can look like an alias. Choose **Show N not media** to review these, and **Fix Selected** to try one.
- Aliases and links are not followed to the media they point to.

## Requirements

macOS 14.6 or later, on Apple silicon or Intel. The app and DMG are Developer ID signed and notarized. Repairing video previews and metadata needs ffmpeg and ffprobe.
