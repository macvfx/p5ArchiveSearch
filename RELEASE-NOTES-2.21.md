# P5 Archive Search 2.21 (Build 51)

Beta. Universal Apple Silicon and Intel build for macOS 14.6 or later.
Developer ID signed and notarized by Apple.

### Video preview playback

Attached movie previews now play in the inspector and separate details window with native
play/pause, seek, volume and full-screen controls. Image previews remain supported. Movies start
paused and stop when the selection changes, the side panel is hidden or the details window closes.
Metadata appears while preview media downloads and remains readable if the media cannot be loaded.

The downloader keeps the existing configured-origin, authentication, certificate-trust and
redirect-refusal rules. Movies are downloaded to private temporary files before playback; AVKit
receives no server URL or credentials. External media references, streaming playlists and external
playback are disabled. Temporary files are removed when released.

Limits are 16 MB per image and 256 MB per movie. Movie containers/codecs must be playable by macOS;
there is no transcoding fallback. Availability icons still download no image or video data.
