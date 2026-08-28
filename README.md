# assrender

ASS/SSA subtitle renderer for Android Media3/ExoPlayer.

**The problem:** ExoPlayer's built-in ASS/SSA support strips all styling (fonts, colors, positioning, animations). Subtitles render as plain text.

**The solution:** Intercept raw ASS data from ExoPlayer's extraction pipeline and render it with libass, preserving full styling. No FFmpeg needed — works with any source ExoPlayer supports (HTTP, HLS, DASH, local files, torrents).

## Architecture

```
MKV/MP4 Container
    |
    v
AssMatroskaExtractor (extends MatroskaExtractor)
    |--- extracts font attachments --> AssHandler.onFontAttachment() --> libass
    |--- wraps ExtractorOutput via reflection
    v
AssTrackOutput (eavesdrops on raw ASS data)
    |--- captures ASS headers from initializationData
    |--- captures dialogue events from sampleData
    |--- forwards everything to ExoPlayer unchanged
    v
AssHandler (coordinates libass rendering)
    |--- stores events per track for instant track switching
    |--- syncs with ExoPlayer's track selection
    |--- 30fps render loop using player.currentPosition
    v
SubtitleOverlayView (transparent bitmap canvas on top of video)
```

## Usage

```kotlin
val assHandler = AssHandler(SubtitleOverlayView(context))
assHandler.player = player

val player = ExoPlayer.Builder(context, AssRenderersFactory(context, assHandler))
    .setMediaSourceFactory(
        DefaultMediaSourceFactory(dataSourceFactory, AssExtractorsFactory(assHandler))
    )
    .build()
assHandler.player = player

// REQUIRED: mirror ExoPlayer's text-track selection into the handler.
// The handler collects every ASS track's header and events but selects
// nothing by itself — without this listener, activeTrackId stays -1,
// no event is ever fed to libass, and nothing renders (with no error).
player.addListener(object : Player.Listener {
    override fun onTracksChanged(tracks: Tracks) {
        var selected: Format? = null
        for (g in tracks.groups) {
            if (g.type != C.TRACK_TYPE_TEXT || !g.isSelected) continue
            for (i in 0 until g.length) {
                if (g.isTrackSelected(i)) { selected = g.getTrackFormat(i); break }
            }
        }
        if (selected != null) assHandler.selectTrackByFormat(selected)
        else assHandler.clearOverlay()   // subtitles switched off
    }
})
```

> **Don't skip the listener.** The two factory swaps alone produce a library
> that detects tracks, extracts fonts, and then renders nothing at all —
> the most-reported integration failure. Also remember to actually attach
> `SubtitleOverlayView` above your video surface, and to hide ExoPlayer's
> built-in `subtitleView` while an ASS track is active, or dialogue renders
> twice (once typeset, once as plain text underneath).


## Features

- Full ASS/SSA styling: fonts, colors, positioning, animations, karaoke
- Embedded font extraction from MKV containers
- Instant track switching with event replay
- No FFmpeg dependency for playback
- Works with any ExoPlayer source (HTTP, HLS, local, torrent)
- Minimal integration: two factory swaps

## Target Architectures

- `arm64-v8a` — modern Android TV, phones
- `armeabi-v7a` — budget Android TV sticks

## Building Native Libraries

Only needed for development. The AAR includes prebuilt native libraries.

Requires Android NDK + WSL (on Windows).

```bash
export ANDROID_NDK_HOME=~/android-ndk-r27c
./scripts/build-libass.sh arm64
./scripts/build-libass.sh arm
```

## License

Apache License 2.0
