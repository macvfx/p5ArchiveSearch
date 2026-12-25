# P5 Archive Search 2.24 (build 62)

[Download DMG](https://github.com/macvfx/p5ArchiveSearch/releases/download/2.24%2B62/P5-Archive-Search-2.24.dmg) · [SHA-256](https://github.com/macvfx/p5ArchiveSearch/releases/download/2.24%2B62/P5-Archive-Search-2.24.sha256.txt) · [User guide](../USER_GUIDE.md)

## Preview and metadata checks

Check configured Outputs, Exports or Masters folders during Analyse, or check any selected directory. A missing/stale inventory offers Analyse & Check. Attached-preview validation separates missing attachments, confirmed decode failures and unknown access errors. Metadata presence is separate from completeness; configure required P5 field IDs for the intended scope.

## Repair workflow

Fix Selected is primary for eligible selected rows, otherwise Fix All. Use matching accessible originals first; shared scratch is the fallback when a source must be restored from online media. Configure the worker, restore-client and P5-server views of that storage. Offline tapes need manual loading.

A new repair session makes fresh attempts at previous failures. Fix One followed by Remaining avoids repeating work within that session. Corrupt or blocked files do not prevent later files from being attempted. Before rewriting a stale candidate, fresh P5 checks can identify it as already healthy. Running jobs and uncertain writes retain durable state rather than being blindly resubmitted.

Local supported stills use ImageIO for inspection, available metadata and orientation-aware thumbnails. Video metadata uses ffprobe; ffmpeg extracts an RGB PNG frame and ImageIO encodes the final JPEG. Strict JPEG validation remains enabled. Choose 320, 640 or 1280 pixels on the longest edge, default 640, preserving aspect ratio without upscaling. Existing healthy previews, populated/protected metadata and original files are preserved; no schema is automatically created.

Each file shows the tools and explanation. Results distinguish confirmed repair, partial metadata success, no-preview outcomes, preflight holds and restore failures. Done becomes primary after a run; it dismisses the window without implying every file succeeded. Per-repair receipts/logs and batch reports retain fresh/resumed/blocked/skipped outcomes.

## Reports and restore diagnostics

Weekly local CSV/HTML exception reports use saved observations while the app runs. They do not start a new audit or repair. Generate a new report after repairs; older reports remain historical snapshots. Restore failures retain P5 status/completion and job protocol/report where supplied. Refresh P5 Failure Reason is read-only.

## FCP proxy aliases and known limits

Symbolic links and Finder aliases can be references rather than decodable media. Repair does not automatically follow/relink them or substitute their targets for the archived entry. A reference may produce No preview possible, a source-validation hold or a P5 restore failure before decoding. These are not dedicated automatic alias classifications, and do not alone show that the referenced media is corrupt. Locate the actual archived media entry when it needs enrichment; this workflow does not repair FCP proxy relationships.

P5 sometimes reports an exception and incomplete restore count without a detailed per-file cause. The app preserves that limitation instead of inferring a tape, permission or media fault. Online media and successful enrichment are not checksum-based recovery verification.

## Compatibility and validation

- macOS 14.6 or later; universal Apple Silicon and Intel app.
- Developer ID signed; app and DMG notarized and stapled.
- 132 automated tests passed. Operator feedback covered the usable workflow and intentional bad-input/alias outcomes; a selected playable-file repair succeeded.
- Final build received signature, staple, Gatekeeper, checksum, mounted-package and isolated launch checks. The full GUI/live repair flow was not independently replayed on the documentation-only build 62. Broader media, remote-worker, NAS and LTO acceptance remains site-specific.

SHA-256: `ded56fb3371adbc983da293cb7846b80fc5e43920c7d6b3f7659eb698b81643a`
