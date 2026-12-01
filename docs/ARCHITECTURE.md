# Nits Architecture

Background and rationale behind the rules in [`AGENTS.md`](../AGENTS.md). `AGENTS.md` holds the
short, enforceable invariants; this document explains how the pieces fit together and why.

## Mission

Reference-grade playback of HDR and Dolby Vision (Profile 8.1 / HDR10) video on macOS:

- **SDR displays** (external 4K/5K monitors, EDR == 1.0): a custom Metal tone-mapper (ITU-R
  BT.2390 EETF with its black level lift, a reference white set against the XDR picture, Display P3, FidelityFX CAS) instead of the
  washed-out / crushed look of default OS tone mapping.
- **XDR / EDR displays** (EDR > 1.01): decoded frames go straight to `AVSampleBufferDisplayLayer`
  to use the panel's full 1000–1600 nit peak.

## Layers

```
[Presentation UI (NitsUI)]            observes PlayerEngine via @Observable, dispatches actions
              ↓
[Windowing & integration (NitsKit)]   windows, menus, NowPlaying
              ↓
[Engine core (NitsCore)]              PlayerEngineProtocol + PlayerEngine (@Observable, @MainActor)
              ↓
[Pipelines]                           demuxer, decoders, FrameQueue, Metal renderer, synchronizer
```

- **NitsCore** — demuxing, decoding, master clock, Metal rendering, frame queues, EDR/screen
  handover, playback history. No SwiftUI. `PlayerEngine` is `@Observable` directly, so there is no
  intermediate view-model; views re-evaluate only on the properties they read. Exports the
  `NativeVideoHostView` canvas on macOS and `UIKitVideoHostView` on iOS. Builds for macOS and iOS and is kept portable to tvOS
  (see "Platform layer").
- **NitsKit** — `@MainActor` session (`PlayerSession`) and its presentations (`PlayerWindowController` and `PlayerWindow`, `HostWindowPresentation` for a host's window), menu
  commands (`PlayerCommands`), system media integration (`NowPlayingController`), the app's command
  line (`LaunchArguments`).
- **NitsUI** — declarative views (`ContentView`, `ControlsOverlay`, `TimelineSlider`,
  `SettingsView`, `PerformanceHUDView`, `SubtitleOverlayView`). Transient UI state (fullscreen
  transitions, auto-hide, OSD, HUD visibility) lives in `PlayerUIState`.
- **NitsTouchKit** — the iOS session (the Kit's role): `TouchPlayerSession`, which owns the engine and what follows the app's life
  (the file's security-scoped access, the scene's phase), and Now Playing with the remote commands (`TouchNowPlaying`).
  **NitsTouchUI** — the iOS player screen (the UI's role: `PlayerScreen`, the control bar), SwiftUI over the session. Both import
  `NitsCore` only (the UI also the Kit); every file is in `#if os(iOS)`, so macOS builds the targets empty. `NitsUI` and `NitsKit` stay macOS-only.
  The app itself is `Apps/iOS` (an XcodeGen project: `@main`, Info.plist, assets, licenses).

Settings come in three parts, so that the engine sees only its own:

- **`PlayerConfiguration`** (`NitsCore`) holds only what the engine reads: tone mapping, resume, subtitle style,
  track languages, seeking, history exclusions.
- **`AppSettings`** (`NitsUI`) holds the app's: the OSD, action buttons, recent media, yt-dlp and the player window in
  Picture in Picture. `NitsKit` uses most of them, but the type sits in `NitsUI` for `SettingsView` and `OSDManager`
  to reach; `PlayerWindowController.applySettings(_:)` applies them. Both types save in the same `UserDefaults`,
  under the keys `SettingsView` writes through `@AppStorage`; a change only tells `AppDelegate` to load them again.
- **`LaunchArguments`** (`NitsKit`) lays the command line's flags over both, each until the user changes that setting
  in Settings (`dropOverrides(changedFrom:to:)`). The media to open, its headers, start time and tracks are its own
  properties, not settings.

Files opened from anywhere — a drop on the player or the Welcome window, the Open panel, Finder, a
local Recent Media item — go through one path, `MediaOpenRequest` (`NitsUI`): subtitle files come apart
from the media and attach to the video they came with (or to the one playing), the rest resolve through
`MediaURLResolver` and fill the playlist. `PlayerWindowController` hands it its own `openStream`; a
network URL (Open URL…, a network Recent Media item) opens through `openStream` directly.

### Platform layer

Almost all of NitsCore uses frameworks that exist on every Apple platform (AVFoundation, CoreMedia,
VideoToolbox, Metal, QuartzCore). What doesn't sits in `Sources/NitsCore/Platform/`: an interface per
concern there, and each platform's implementation in `Platform/<os>/` (`macOS/` and `iOS/`), picked at compile time
through a `Platform…` typealias or type of the same name on every platform (a file name is unique in a target: the
iOS `PlatformScreen` is `PlatformScreen+iOS.swift`).

| Concern | Interface | macOS | iOS |
|---|---|---|---|
| The view showing the video: display link, screen, layout, visibility | `VideoHost` protocol | `NativeVideoHostView` (`NSView`) | `UIKitVideoHostView` (`UIView`; link from the window scene's screen, trait and mode changes) |
| The main screen, before a view is attached | `PlatformScreen` enum, repeated per platform | `NSScreen.main` | the first foreground-active `UIWindowScene`'s screen |
| Audio output: changes, latency, and (iOS) the session | `AudioOutputRoute` protocol | `CoreAudioOutputRoute` (CoreAudio HAL, renderer device UID) | `AudioSessionOutputRoute` (`AVAudioSession`: `.playback` / `.moviePlayback` / `.longFormVideo`; route changes, route loss, interruptions) |
| Keeping the display awake | `DisplaySleepAssertion` protocol | `IOKitDisplaySleepAssertion` (IOPM assertion) | `IdleTimerDisplaySleepAssertion` (`isIdleTimerDisabled` by a count) |

The engine holds a `VideoHost` as an existential (an embedding host may bring its own view). It reaches
`AudioOutputRoute` and `DisplaySleepAssertion` through their `Platform…` typealiases: those protocols are the contract a
port's type is checked against at compile time, not dispatch points. The one exception is the engine's
`audioOutputRoute` property, typed `any AudioOutputRoute` only so that a test can substitute a counting route; nothing
else picks a route at run time.

The layer tree and its layout (`VideoLayers`: clip layer, crop and zoom, PiP geometry, the Metal
drawable) are platform-neutral; a host view owns one and supplies its scale, its y-axis direction and
pixel alignment. Policy stays in the engine, so a port adds implementations, not engine changes:
`DisplaySleepManager` decides when to keep the display awake and the assertion only holds it; the host
reports its screen's EDR headroom and calls `videoHostScreenDidChange()`, and the engine decides
whether the screen is HDR (`minimumHDRDisplayHeadroom`) and the display-link rate, and replaces a link
made for another screen (`screenIdentity`): a view's link does not leave a screen that is unplugged.
`./scripts/format.sh lint` fails on AppKit / UIKit / IOKit / CoreAudio HAL code, and on the
one-platform members of shared frameworks NitsCore has used, outside `Platform/<os>/`;
`./scripts/format.sh typecheck-ios` builds NitsCore, NitsTouchKit and NitsTouchUI for the iOS Simulator (`check` runs it when `xcodebuild`
is there).

What an iOS build needs beyond the platform types: FFmpeg and dav1d as dynamic xcframeworks, one per library
(`build_dependencies.sh --platform=ios|ios-simulator`, `make_xcframeworks.sh --zip`, published by the "Build and Release
iOS Dependencies" workflow as the pre-release `deps-ios-v*`). `CFFmpeg` is a C shim module over what each platform has:
the system library on macOS (`CFFmpegSystem`: the bundled prefix or Homebrew), the xcframeworks on iOS
(`binaryTarget(url:checksum:)` in `Package.swift`; a local path would break package resolution on a checkout without the
frameworks, and a package dependency cannot be conditional by platform). libass is not built for iOS yet: NitsCore
depends on `CLibass` on macOS only and ASS tracks show their text cues there (`#if canImport(CLibass)`, until the
subtitles task). tvOS would also need display criteria for the TV's HDR mode and refresh rate.

#### iOS: what the platform changes in the engine

The engine's policy is the same; the platform brings events macOS doesn't, and limits.

- **Render mode.** `TouchPlayerSession` sets `PlayerConfiguration.defaultRenderMode = .system`: every picture goes through
  `AVSampleBufferDisplayLayer` (HDR and Dolby Vision on an OLED phone, the system's own tone mapping on others). Metal stays
  only in `MetalDeinterlacer`: no flipping between native and Metal as an iPhone's headroom follows its brightness, less
  GPU and battery.
- **The audio session** is taken when playback starts (`isPlaying` turns true) and given back by `stop()` and at the end
  of the media (`AudioOutputRoute.activate(_:)` / `deactivate()`), never at creation: an app that has loaded nothing must
  not silence anyone's music. `setActive` blocks while the system switches audio, so the iOS route changes the session on a
  serial queue of its own (the session's asynchronous calls exist only from iOS 27) and calls `activate`'s completion on
  the main actor once it is active, or could not be. The clock does not start before that (`isAudioOutputReady`, checked
  where a pending start is made and on the display-link tick; `AudioJoin` waits for it up to 2 s), and the completion
  starts only a clock held for the output alone (`isClockWaitingForOutput`). macOS's output is ready at once, so its clock
  starts where it always did. An interruption deactivates the session behind the app's back: the route forgets that it
  was active, so the play after it activates it again.
- **Interruptions and outputs.** Interruptions (a call, a timer) pause what was playing and the end resumes it only on
  `shouldResume` and if nothing else was decided meanwhile (`AudioInterruptionPolicy`; a second interruption inside the
  first keeps the wish to resume); Siri only ducks the sound, which the system does by itself. Losing the route (AirPods
  out) pauses and does not resume. A change of output (AirPods in, the speaker chosen in Control Center) flushes the
  renderer and the audio decoder under the running clock, as on macOS; there the device's report of its IO restarting
  re-anchors the clock right after (`AudioOutputInterruptionDetector`), and iOS has no such report
  (`AudioOutputRoute.reportsOutputRestarts`). Without it the engine re-anchors the clock itself
  `routeChangeSettleTime` (300 ms) after the change, once the new output's latency can be read (18 ms on an iPhone's
  speaker, 163 ms on AirPods), as a pause and play do; a pause, seek, buffering or load in between cancels it, and a
  change while paused flushes nothing. The sound comes back in 0.4–0.9 s. The system may also flush the
  audio renderer by itself (`AVSampleBufferAudioRendererWasFlushedAutomatically`, on both platforms): the audio the sink
  retained is enqueued again from the clock, the way a change of the audio delay does it, and the clock is not touched.
  That flush sometimes comes together with the device restarting its IO (`AudioOutputInterruptionDetector`): the two
  recoveries overlap harmlessly.
- **Background and back** (`hostDidEnterBackground()`, `hostWillEnterForeground()`; `TouchPlayerSession` maps the scene's
  phase, where `.inactive` changes nothing). Going back pauses, drops the display links and the VideoToolbox session
  (the system invalidates it, and a hardware decoder's failed session would leave the picture standing while the sound plays
  on); coming back makes the link again, drops the session again (the feeder keeps decoding after the pause and made a new
  one before the app was suspended) and seeks exactly to where the picture stood (a live stream at its edge: to the edge),
  which also reads the network again. It stays paused. Before that seek the display layer is checked: an app suspended
  for a while (20 s did it, 5 s did not) has its video decoder's resources taken, and the layer turns `.failed` (-11847
  "Operation Interrupted") with `requiresFlushToResumeDecoding`, dropping what is enqueued to it silently. Such a layer
  is flushed, keeping its image, through `displayLayerLock` and the cached selector (`recoverDisplayLayerOnReturn`). A
  layer that fails without a background is not caught (see `docs/OPEN_ISSUES.md`). A load under way or started in the background ends paused on its
  first frame (`isHostInBackground`).
- **Memory.** `PlayerConfiguration.frameQueueByteBudget` and `readAheadLimits`. The feeder's high water is
  `FrameQueueBudget.highWater`: the budget over the size of the frames being decoded (`FrameQueue.latestFrameBytes`, an
  IOSurface), at least half a second of frames but no more than twice the budget (at 60 or 120 fps the floor alone held
  930–1020 MB of 4K frames against 300 MB), at most 40; resume at 5/8 of it. Buffering's thresholds are shares of the
  same numbers (`BufferingPolicy.videoLowFrames` / `resumeFrames`), or a queue that cannot grow to 40 would never be
  ready; and while buffering holds the clock the feeder fills to its high water instead of waiting to drain to the resume
  point, which nothing would drain. Without a budget the counts are the old 40 / 25 and the thresholds 20 / 30.
- **No Picture in Picture or subtitles in v1** (Now Playing and the remote commands, AirPods included, work in the foreground and with the sound in the background: `TouchNowPlaying`; background audio is in "Background playback" below); the ProMotion rate policy is unchanged
  (`CADisableMinimumFrameDurationOnPhone` lets the engine run 24 fps at 120 Hz, which costs battery only; 25 fps, which
  120 Hz does not divide, runs there too, see `docs/OPEN_ISSUES.md`). The v1 limits were measured on an iPad mini 6
  (4 GB): 4K 10-bit over the LAN held 455 MB, 520 MB at most.

### Embedding (WKWebView / headless hosts)

The engine is designed to be embedded in hosts with web-driven UIs (e.g. an Emby client):

- `NativeVideoHostView` is a bare video canvas; a transparent `WKWebView` can sit on top.
- Commands in / events out go through `PlayerEngineProtocol`
  (`Sources/NitsCore/Protocols/PlayerEngineProtocol.swift`); the event callbacks
  (`onTimeUpdate`, `onPlaybackStateChanged`, `onTracksChanged`, `onBufferingChanged`, `onSeekingChanged`) are shaped for JSON
  bridging to `window.webkit.messageHandlers`. The bridge itself belongs to the host: its message schema is the
  web client's, not Nits'. Nits keeps the protocol complete enough that a bridge needs no engine internals.
- The engine has no notion of an OSD or a HUD: what is shown is the host's (`OSDManager.isEnabled`,
  `PlayerUIState.isDebugHUDVisible` in `NitsUI`). It only refreshes `currentMetrics` twice a second while asked
  (`isCollectingMetrics`, `PlayerMetricsCollecting`); no timer runs otherwise.
- `bufferedTime` is the furthest timestamp the demuxer has read (`MediaDemuxer.readAheadSeconds`, behind its own
  lock because the demuxer lock is held through blocking network reads): for a network source, up to the
  read-ahead limit (see "Network read-ahead"); for a local file, the few seconds the feeders asked for.
- The demuxer accepts HTTP/HTTPS/HLS URLs with custom headers (`X-Emby-Token`, `Authorization`,
  User-Agent, cookies) passed as FFmpeg `AVDictionary` options.
- A DASH manifest (`.mpd`) is resolved by the engine's own `DASHManifestResolver`, asked before the host's
  (`MediaResolverChain`; it ends in `.mpd`, a name like Unified Streaming's `/.mpd` too). It downloads the manifest
  with the request's headers to read what it offers to choose from (`DASHManifest`, on `XMLTree`) and hands back the
  manifest's own address, with the choice in its fragment (`DASHSelection`: `#nits-video=<id>`, or `#nits-audio=<id>`;
  a server never sees a fragment): the manifest is not written again, and the client downloads it once more as it
  plays. The demuxer opens an inline manifest (a site's), one at a `.mpd` address, or one
  at another network address whose first bytes are a manifest's root (`SniffedPlaylist`, asked after FFmpeg failed
  to open it, as for an HLS playlist under another name), with
  the client (`DASHPlaylists` into `StreamingInput`, see "A DASH client of our own" in `docs/HLS.md`); what the client
  refuses with a reason (`PlaylistSourceError.unsupported`: a live manifest of several periods whose reload tells
  no period to play, one file (`SegmentBase`) in a manifest of several, DRM, a manifest over 8 MB, …) is the opening's
  failure, the reason in its error: nothing falls back on FFmpeg, whose DASH demuxer is not built
  (`--disable-demuxer=dash`). The client plays what the choice names: the picture and the ladder of its codec and range
  (`DASHPlaylists.pictures(of:selection:)`: the pictures that switch with it, a bitrate told for each; one alone
  otherwise) with the best sound of each language, or one sound alone; with no choice, the manifest as it is. What the
  resolver keeps of the manifest is the menu: the pictures best first (`VideoCodecPreference` orders the codecs), the best
  picture of each other codec in `ResolvedMedia.videoFormats` (each its address with its own choice, which the format
  menu switches to as for a video site), pictures that are files the client reads no index of (one without an index range) played as
  files with their sounds added (`PlaybackInputs`; a sound of segments is the address with `#nits-audio`). A manifest it
  can't handle (live, several periods, unreadable) returns `nil`: the address is the client's as it is. The sound of a language is chosen by role, decodability, channels, then the user's order of audio codecs
  (`AudioCodecPreference`, told to the client in `#nits-acodecs` when it is not the default; Opus over AAC, so the bitrate of
  a VBR codec does not decide) and last the bitrate; a manifest the client opens itself (live, several periods) uses the
  default order. Codec families
  are read by `CodecFamily`, shared with HLS. The segments' requests carry the source's headers (the client's transport).
- A page that isn't a stream (a video site's) is resolved by the host's `MediaResolver` (`engine.mediaResolver`)
  into the streams that play it (`ResolvedMedia`: the picture's, its separate audio, their headers, the page's
  subtitle files, chapters and action buttons). A host can give subtitle files of its own with any request
  (`MediaLoadRequest.subtitleFiles`); a resolved page's come before them. As in mpv, it is asked before the URL
  opens only for the sites known to have pages
  (`MediaResolutionOrder.beforeOpening`), and for other URLs once they failed to open as media: a media server's
  or IPTV stream neither waits for it (seconds per load) nor fails on its errors.
  A URL it declines (`nil`) opens as it is. After a failed opening it isn't asked when
  the host couldn't be reached (it couldn't either, and would add its timeout), and an error of its that is only about
  reading the URL (`MediaResolutionError.isAboutPage` false: yt-dlp's generic extractor's HTTP errors, a timeout)
  leaves the demuxer's reason shown. Nits' own, `YTDLPResolver` (`NitsYTDLP`, which builds for iOS too), runs yt-dlp through a
  `YTDLPRunner`: the arguments of the command line in, its status, stdout (`--dump-single-json`'s JSON) and stderr (ending
  in the `ERROR:` line) out. The resolver makes the timeout (60 s: a race against the run, which it cancels; the caller's
  own cancellation is always a `CancellationError`, whatever the runner threw), so a runner is only asked to end when
  cancelled and to say whether it can run (`isAvailable`: synchronous and cheap, asked for every load). On macOS the
  runner (`ProcessYTDLPRunner`, `NitsKit`, as `Process` is macOS-only) runs the yt-dlp
  installed on the system rather than a bundled one, which would age with the sites: `YTDLPLocator` searches `PATH`
  and the package managers' directories an app opened from the Finder lacks, and runs it with them on its `PATH`
  (Deno, for YouTube). Its formats exclude DASH manifests; HLS opens from its multivariant playlist
  playlist (`manifest_url`), for its variants and adaptive bitrate. Segments of one URL (YouTube's recording of a live
  stream that just ended, `http_dash_segments`) are the last choice of the selector: `SegmentedDASHManifest` makes a
  manifest of them, given to the demuxer inline (`MediaURL.inlineDASHManifest`, a `data:` URL), which the DASH client
  plays: the picture and its audio are two lanes, seeks go by segment. The manifest is the resolver's own format
  (`package` access, not for hosts to open), so the thumbnails (`ThumbnailSource.openDASH`, the client as well), the
  history and the logs treat it apart (`MediaURL.loggable`). A YouTube video (not a live stream) plays from a manifest of
  all the files its page lists (`YouTubeFormatManifest`, inline likewise): the video-only and audio-only `https` formats
  without DRM, `-drc` copies, storyboards and the muxed 360p; the pictures of one codec, range (`dynamic_range`, read once
  by `YTDLPDynamicRange`: HDR10, HDR10+, HDR12 and DV are PQ, HLG its own, so HDR10 and HDR10+ of one codec and container
  are one set; a word it does not know is PQ and logged once per resolve) and container are one set, which the client
  plays as a ladder with adaptive bitrate; the
  sound of each language is a set of its own (the original `main`, yt-dlp's `language_preference` / "original" note, the
  dubs `dub`), so the original plays first and the others are audio tracks. yt-dlp gives neither `initRange` nor
  `indexRange`, so a `SegmentBase` without them is read from the file's start (`SingleFileLayout`: the walk of an MP4's
  boxes to the `sidx` after the `moov`, a WebM's `SeekHead` / `Cues` after `Tracks`; the first 1536 bytes, then what the
  walk or the index still needs, in one request, kept as the initialization). The manifest names the files by keys (the
  format ids; a dubbed sound's `251-3` is `251-de`, as the order of languages may change), never by their signed
  addresses, which expire in about six hours: a `MediaFileSource` (`YouTubeFormatSource`, `ResolvedMedia.files`, `package`)
  gives the real address at each request (`PlaylistSource.address(of:)`) and asks yt-dlp again when one is refused
  (`renewAddresses`). A fresh signature is refused (403) for its first seconds on YouTube's CDN (2 to over 3 s): a refusal
  while the addresses are younger than 5 s waits that out and asks the same ones again, as renewing would restart it;
  renewed addresses are waited for the same way before they are asked. A video that YouTube offers both as files and as an
  HLS playlist plays from either by `AppSettings.youTubeStreams` (`StreamProtocolPreference`, `--youtube-hls` / `--youtube-files`;
  default files): the playlist, which `yt-dlp` marks available at once where the files wait for an ad's pause (`available_at`:
  measured 5 to 6 s later than the playlist on two of three clips), has no manifest of files or `YouTubeFormatSource`. Its
  ladders, one for each codec and range the page lists (`HLSLadderMenu`: the best rung of each, `ResolvedMedia.videoFormats`
  of a video, not a live stream), are in the format menu, each the playlist's address with the choice in its fragment
  (`#nits-ladder=vp9&nits-range=hdr`, `HLSSelection`: the client cuts it off and plays the variants that have that codec and
  are HDR or not: YouTube's "HDR10" is `VIDEO-RANGE=HLG` in its playlist, so the choice is HDR or SDR, not which);
  `MediaResolverChain` puts the one `VideoCodecPreference` prefers first and plays it, by the rule the client chooses
  the best ladder of a bare `.m3u8` by (`LadderChoice`). A choice whose range the playlist tells otherwise plays the
  codec's ladder; one it no longer has (an old list) plays the best
  ladder, warned of in the log, and the menu may then mark another. The choice
  among the codecs is `MediaResolverChain.offeringChoices` (the rules of `DASHManifestResolver`, `VideoCodecPreference`:
  the preferred first, the others in the format menu), each the manifest's `data:` location with `#nits-video=<id>`
  (`DASHSelection`, read from an inline manifest's fragment as from a network address's). When the manifest cannot be built
  or the client refuses it, the files `-f` chose play as before (`ResolvedMedia.fallback`: one picture and one sound, no
  ladder; thumbnails are made of its picture file, and a refused manifest with a fallback is not first asked of yt-dlp again unless its addresses were refused as expired). A ladder keeps the 60 fps rungs and drops the 30 fps ones from 720p up, as YouTube's player does. Progressive files are read in HTTP requests of
  the size yt-dlp downloads them in (`http_chunk_size` → `httpRequestSize`, FFmpeg's `request_size`): YouTube throttles
  a request for the whole file to about twice its bitrate, which 2x playback outruns, and serves 10 MB ranges at the
  link's rate. The author's chapters stand in for a container without any. A YouTube video's SponsorBlock segments become skip
  buttons (`seeksToEnd`) and, when the author gave none, chapters: `SponsorBlockClient` asks the API itself by the id's
  hash prefix, while yt-dlp runs, and gives none when it fails (not yt-dlp's `--sponsorblock-mark`, which fails the
  whole page when the API can't be reached). The load
  keeps to the page: `currentPath`, the playlist and the title go by it, the history by the resolver's name for its
  media (`historyKey`: the history keys an HTTP URL without its query, where a `watch?v=` page names its video; none
  for yt-dlp's generic extractor, whose ids are a URL's last component). The streams expire, so every load resolves
  again; `currentSourcePath` is the stream opened, which what reads the media again (thumbnails, embedded subtitles)
  opens.

### Session and presentation (windowed and embedded hosts)

`PlayerSession` (NitsKit) is everything around the engine that does not depend on where the picture is shown: the
engine's callbacks, `PlayerUIState`, Now Playing, the Picture in Picture controller, recent media, opening media and
the `PlayerActions` that menus, keys and media keys call. `PlayerWindowController` is one presentation of it: it adds
the window, its title bar and toolbar and the fullscreen animation. `HostWindowPresentation` is another, for a window
the host already has: it does everything in the list below but showing the view and ending the session (the window's
fullscreen, keys, moving the window, bringing it forward, and, by default, a title bar that looks like the player
window's, the traffic lights fading with the controls), gives the window back on `detach()` and ends the session when
the window closes. The window helpers both share (`NSWindow.performTitleBarDoubleClickAction()`, the traffic lights,
the cursor) are in `NSWindow+Player.swift`. A host with a pane, or one that wants its own window handling, does without
either:

- shows `session.makeContentView()` (the picture with the control bar, OSD and panels, or `VideoSurfaceView` alone);
- sets `session.presentation` (`PlayerPresentation`): what its place can do. Fullscreen and `window` default to none.
  The window is the one the picture is in: HDR screenshots read it from the screen, and PiP
  (`PictureInPictureWindowCoordinator`, following the window's minimize, restore and occlusion itself) moves it aside
  and back as `AppSettings` asks, the player's window or a host's alike; without one PiP leaves every window alone.
  The embedded mode is otherwise deliberately not equal to the window: no custom fullscreen animation.
  `session.supportsFullscreen` tells;
- keeps a `PlayerKeyMonitor(actions: session, window:)` as long as the session is shown: the unmodified keys are
  `PlayerKeyRouter`'s (physical key codes, any layout, focus in a panel), the same code `PlayerWindow.sendEvent` runs.
  Without it the embedded player has no keyboard;
- calls `session.end()` when done: `onClose` (the saved progress), PiP, Now Playing, `engine.stop()`. For a window
  `windowWillClose` does it.

What does not depend on the platform either is `PlayerSessionCore` (NitsCore, `package`): the owner of the engine's
single callbacks, the host's callbacks made of them (`onTimeUpdate`, `onPlaybackStateChanged`, `onPlaybackEnded`,
`onClose`), `openStream` / `load(_:)` (the URL → path rule is `MediaLoadRequest.path(for:)`), `close()`, `end()` and
`saveProgress()`. `PlayerSession` and `TouchPlayerSession` (iOS) each hold one and repeat its API under the same names,
so a host's code reads the same on both. What a platform adds (Now Playing, recent media and the OSD's seek message on
macOS) is a `PlayerSessionSink` the session registers: the host's callback hears an event first, then the sinks.
`close()` differs from `end()`: it reports `onClose` only when something was opened since the last close (a flag of the
core, not the engine's state: a failed load leaves the engine neither loaded nor loading) and leaves the session usable,
which the iOS app's empty screen needs; `end()` is terminal on both. On iOS going to the background lets the engine
hear of it first (its `pause()` saves the position) and then writes the history: the app is suspended before the
history's own delayed write, and a position that never reached the disk is lost if the system ends the app.

The engine's callbacks (`onTimeUpdate`, `onPlaybackStateChanged`, `onTrackNavigationChanged`, …) are single closures
and belong to the session. A host subscribes through the session's own (`onTimeUpdate`, `onPlaybackStateChanged`,
`onPlaybackEnded`, `onClose`), never on `engine`: it would silently stop Now Playing and the saved progress. A host
that keeps progress of its own reads it from `engine.playbackProgress` (`PlaybackProgress`), which is what the history
saves (a live stream's history in the stream's own time, against the end of its window), rather than working it out
from `MediaInfo` and `engine.live`.
A host's buttons over the picture (a like, a close) are `PlayerOverlayButton`s it gives the session
(`setOverlayButtons(_:)`, pressed ones reported to `onOverlayButton`): data, not views, so they look like the player's
own and show in fullscreen too. Each goes in one of the two corners the player leaves free (top trailing, bottom
leading) and shows with the controls or always. They are not the media's, as action buttons are (a span of the
timeline, one at a time, auto-press): they stay through loads until the host replaces them.
What the window owns in `NitsUI` is switched by `PlayerUIState`, off until a window turns it on: `titleBarDoubleClicked`
(the window's meaning of a double click on the title strip; `nil` does nothing), `movesWindow` (a drag of the strip,
or of the picture unless it pans it, moves the window: the view does it with `WindowDragGesture`, not the window's
`isMovableByWindowBackground`, which a host's content around the player cuts into pieces; the picture's AppKit view
takes the click that activates the window, `NativeVideoHostView.acceptsActivatingClick`, so the drag also works while
another window is key) and `supportsFullscreen` (set from the presentation; off, the control bar's fullscreen item hides and a double click on the picture is the
host's). NitsUI never zooms or moves the key window itself.

A mini player (the player shrunk to a corner of the host's window while the host's page goes on under it) is the same
`makeContentView()` with `uiState.isCompact` on: no minimum size, no header strip, play / pause and a thin progress bar
(`CompactControlsOverlay`) instead of the control bar, the host's buttons and the action button closer to the edges. Side
panels and Jump to Time have no room there: turning it on closes them, and they don't open while it is on. The host keeps
the view in place in its hierarchy and changes only its frame, so the picture's `NativeVideoHostView` stays the same
(a new one would take the engine's layers over, which also works, but redraws). The window's part is the host's: a
presentation of its own for the mini player (the window for PiP, no fullscreen, no `movesWindow`, no
`PlayerKeyMonitor`, so the page keeps its keys) and `session.end()` when the window closes, which
`HostWindowPresentation` stops doing on `detach()`.

## Video pipeline

### Inputs

`MediaDemuxer` reads packets from a `DemuxerInput` (`Sources/NitsCore/Demuxing/Input/`). The demuxer keeps what is the
same whatever the media comes from: the packet queues and the read-ahead, the packet cache, track selection, the splice
of a variant switch, the subtitle trackers, the opening scan of the first pictures. The input knows its container and
its network: how to open, read (timestamps already on the zero-based timeline, `timelineOrigin`), seek (targets on the
timeline), read a stream or not (`setReading`), how its streams group into variants (`variantCandidates`, of which the
demuxer chooses), what its live playlist's window is, and what its reads cost on the network (`NetworkReadAccount`, for
adaptive bitrate). What the demuxer has to read around is told as traits (`DemuxerInputTraits`: an index, seeks that land
between keyframes), not by the format's name.

Streams are described as `AVStream`s, which every decoder is made from. `FFmpegInput` is FFmpeg's `avformat_open_input`
on a file or a network file, with the bytes it reads counted (`FFmpegIOByteCounter`). `StreamingInput` (the `NitsStreaming` target, made a `DemuxerInput` by `StreamingInput+DemuxerInput.swift`) is Nits' own HLS and DASH client (a manifest is told to it by a `PlaylistSource`, `DASHPlaylists` for an MPD): playlists, segments,
discontinuities, live windows and renditions are its; FFmpeg only demuxes each segment, and its own HLS demuxer is not
built (see `docs/HLS.md`). An input that demuxes by other means keeps its
streams in an `AVStreamTable`.

### Decode → queue → present

Packets from `MediaDemuxer` are decoded by a `VideoDecoderProtocol` implementation chosen by
`VideoDecoderFactory`: `VTVideoDecoder` (hardware; AV1/VP9 are probed first because virtualised
CI runners advertise VT support without the decoder block) or `FFmpegVideoDecoder` (software
fallback). Decoded `CVPixelBuffer`s land in `FrameQueue`, and a `CADisplayLink` tick picks the
frame matching `synchronizer.currentTime()` and presents it in one of two modes:

- **`.metalToneMap`** — `MetalVideoRenderer` draws into `CAMetalLayer` with the BT.2390 curve.
- **`.system`** — the buffer is wrapped in a `CMSampleBuffer` with
  `kCMSampleAttachmentKey_DisplayImmediately = true` and enqueued to `AVSampleBufferDisplayLayer`.

Default mode is `.auto`, re-evaluated on display changes via
`screen.maximumExtendedDynamicRangeColorComponentValue > 1.01`. On an SDR screen it takes Metal for HDR only (PQ,
HLG, Dolby Vision; `MediaDemuxer.isHDR`): wide-gamut SDR (BT.2020 with an SDR transfer) is shown by the system as it
is. Because frames are decoded continuously regardless of mode, switching modes only toggles `isMetalLayerVisible` and
flushes the display layer — no stall.

### Why the display layer is isolated from the synchronizer

On Apple Silicon, a fullscreen `AVSampleBufferDisplayLayer` on an XDR panel is promoted to IOMFB
Direct Scanout. Two things deadlock `WindowServer` on a hardware fence (`IOFenceTransaction`),
freezing input across all windows for up to ~30 s:

1. **Compressed passthrough** — enqueuing raw HEVC/H.264 NALUs with movie PTS, then seeking
   backwards, sends older PTS values that break the fence.
2. **Synchronizer attachment** — if the layer is attached to `AVSampleBufferRenderSynchronizer`,
   `setRate(0.0)` on pause blocks the fence until the rate goes back to 1.

Hence: only decoded buffers reach the layer; the layer's `controlTimebase` is an independent
host-clock timebase (`CMTimebaseCreateWithSourceClock(..., CMClockGetHostTimeClock(), ...)`, rate
1.0, never paused); pausing simply stops enqueuing; the synchronizer drives audio only.

Apple deprecated `enqueue(_:)` / `flush()` on the renderer in favour of
`synchronizer.sampleBufferReceiver`, which would require the attachment above. `PlayerEngine`
therefore calls `enqueueSampleBuffer:` / `flush` through cached selectors, with the
`enqueueSampleBuffer:` IMP resolved once at init for the display-link hot path. This is purely
to avoid the deprecation warning — the runtime behaviour is identical to `enqueue(_:)`.

### Seeking

Seeks run on the serial `seekQueue` and carry a generation token (`SeekGeneration`); stale seeks are
dropped, so rapid scrubbing never runs concurrent demuxer seeks. A seek clears `FrameQueue`,
flushes the decoder and the renderer, but keeps the `VTDecompressionSession` alive. Before any
session invalidate/reset, `VTVideoDecoder` waits for in-flight frames
(`VTDecompressionSessionWaitForAsynchronousFrames`) so output callbacks can't race the replacement.

A burst of seeks chases its latest target (`ChaseTarget`): seeks that come while one runs only move the target, and
the running one goes on to it when it finishes. A press (an arrow key's, a skip button's) asking for the very target the
running one has changes nothing, so repeats clamped to the same position (the end or the start, where an exact and a
keyframe seek land on the same frame) don't start its decoding over. Any other seek there supersedes it: a track or
variant switch re-reads from the target of the seek in flight, which has read the media as it was selected before. Seeking stays orchestrated on `PlayerEngine` (it stops the clock, the
feeders and the display link and restarts them), while the parts that need none of that are types of their own:
`SeekPreview` decodes the frame a seek lands on and picks it (`SeekPreview.FrameChoice`), `RelativeSeekBurst` follows a
held arrow key's run of seeks, and `FrameStepState` with `StepFrameCache` and `FrameStepPump` serve paused frame
steps without a keyframe re-seek. A forward step that seeks carries the frame it steps from (`minFramePTS`) so it lands
past it.

Past the last keyframe a forward keyframe seek has no keyframe to land on after its target. Rather than fall back to
the one before it, seconds back near the end, `MediaDemuxer.seek` goes to the target exactly from there and says so
(for MPEG-TS / MPEG-PS when the keyframe search finds none to the end); the engine decodes the preview as an exact
seek's (the packet cache does the same once its input is read to the true end). A target at or past the end lands on
the last frame: a held arrow key never goes back. Landing at the end ends
the media when playing (`handleEndOfMedia`, the same as playing on to it), once the resume debounce is over, so key
repeats still held land there rather than on the next item; paused, it stays on that frame.

On the demuxer side, an exact seek flags every sample before the target `DoNotDisplay` and keeps
doing so for a second past it: in decode order the first sample past the target is often a P-frame,
followed by B-frames that still precede it. The window is bounded so an MPEG-TS timestamp
discontinuity can't hide every following frame. Container quirks:

- **MPEG-TS / MPEG-PS** have no index, so `av_seek_frame` bisects on timestamps and lands mid-GOP.
  `syncToVideoKeyframe` skips ahead to the next video keyframe and, for exact seeks, backs off
  1, 2, 4… s until that keyframe precedes the target. Audio read on the way is queued, since the
  muxer may interleave it ahead of the video of the same time.
- **MPEG-TS / MPEG-PS** timestamps continue the source clock (a DVD starts near 0.5 s, a broadcast
  capture hours in). `FFmpegInput.timelineOrigin(of:)` makes the first one zero: every packet is
  read through `DemuxerInput.read` / `FFmpegInput.rebase`, and the input adds the offset back to seek targets.
  Thumbnails and embedded subtitle extraction apply the same origin.
  After probing parameter sets at open, these formats rewind to byte 0: a timestamp rewind can land past
  the first packet and lose the keyframe that starts the file.
- **HLS** needs no rebase: `StreamingInput`'s timeline is the playlist's, zero at the first segment listed when the playlist
  was first loaded (a live window opens at 0, and the segments listed before the one reading begins at are placed before
  the packets read), and a seek takes targets on it. `timelineOrigin(of:)` is for FFmpeg's own formats: only a positive
  start (MPEG-TS / MPEG-PS) is rebased.
- **AVI** stores decode order only, so I/P packets have no PTS. The sample's PTS falls back to its
  DTS (the engine needs one), but it carries `presentationTimeUnknownAttachmentKey`, and
  `FFmpegVideoDecoder` then leaves the packet PTS unset so FFmpeg reorders B-frames correctly.
  Packet metadata (duration, `DoNotDisplay`) reaches the frame through `AV_CODEC_FLAG_COPY_OPAQUE`
  rather than timestamp matching. Exact-seek preroll on such samples carries the target
  (`exactSeekTargetAttachmentKey`), and the decoder decides on the frame's real PTS.

### The master clock and resuming after a seek

A seek while playing pauses the clock, lands, and starts it again. Done naively that costs hundreds of milliseconds and
blocks the UI, and where the time goes is in the audio renderer, not in decoding. This section is what was measured
and the rules that came out of it. (Measured on a 4K HEVC / Dolby Vision MKV on a local disk, built-in speakers; the
measurement tests are in `SeekSpinnerTimelineTests` and run with `NITS_TIMELINE_MEDIA=<file>`.)

**`AVSampleBufferRenderSynchronizer.setRate` blocks.** It waits for the audio renderer's queue, which holds its lock
while it starts, stops or flushes. A pause that follows a start (a second press of an arrow key) blocked the caller for
up to 700 ms, and the caller was the main thread or the display link's. A stack sample showed the main thread inside
`FigAudioQueuePause`, waiting on a mutex, with a dozen audio-queue threads alive, which suggests that a flush recreates the renderer's queue (not
confirmed beyond the thread names).

**`PlaybackClock` owns the synchronizer and applies its rate changes on a queue of its own.** A change is recorded at
once and applied in order behind the caller's back, so `setRate` never blocks a caller. Nothing else calls
`synchronizer.setRate`. The clock the engine decides on is the one it asked for, not the one the synchronizer shows yet:

- A clock asked to hold reads as held at that position, applied or not.
- A clock asked to run reads as standing at its start until the change is applied *and* the synchronizer has come to
  it (`settlingTolerance`, with `settlingTimeout` as the way out). The synchronizer keeps showing the old position
  for a while after `setRate` returns (until the audio device runs, tens to hundreds of ms), and a reader that took
  that for the clock would drop every frame from the new position as late. It is not projected forward: the
  synchronizer holds the clock back while the device starts, and a clock that ran ahead of it would step back.
- A change of rate on a running clock (`keepsRunning`, said by the caller; deciding it from a reading would be a read
  of the synchronizer on the caller's thread) is read as it runs, without waiting for a start.
- The synchronizer is never read under the clock's lock, for the same reason `setRate` is queued.

The display link, the time observer and the engine all read `PlaybackClock.currentTime()`.

**Resuming after a seek: the picture first, the audio joins.** A resume used to wait for the audio: flush the
renderer, refill it to `audioAheadToStart`, start the clock one output latency ahead. On built-in speakers that is tens of
milliseconds. On AirPods every link is longer (a flush up to ~350 ms with the synchronizer running, output latency 171
ms), and the picture stood still for all of it; a series of seeks stacked the waits (a spinner that stayed up after the
frames were running again). The rules that replaced it:

- **The picture does not wait for the audio.** The seek that resumes starts the clock on host time alone
  (`PlaybackClock.startProvisional`): `currentTime()` reads `target + (host − start) · rate`, the synchronizer stays held at
  rate 0, and the display link picks frames from it as from any clock. The start still waits for the anchor frame (the
  video preroll), not for the audio. A series of seeks costs the picture and nothing else; no wait for repeats
  (`ChaseSettling`, `burstDebounce` and `endSeekBurst()` are gone).
- **A held key scrubs** (`beginScrubbing()` / `endScrubbing()`, from `PlayerWindow`). Resumed at once, the picture
  played a few frames between a held key's repeats (every ~75 ms) and the feeders and the audio join started and were
  cancelled for each. mpv shows only frames there because its restart waits for the audio and skips playback when the
  next seek is already queued (`handle_playback_restart`); here the restart no longer waits, so the window says what
  mpv infers: the press of ← / → begins scrubbing, its seeks (and its repeats') land and hold the clock at their frame,
  and the release of any key (fn turns the arrow's key-up into Home / End; another key stops its repeats) or the window
  losing focus resumes once from the last landing. Not a timer. A tap resumes as the finger lifts, or as its seek lands
  if that comes later. Begun at the press, not at the first repeat: the system waits ~225 ms to 1.8 s before repeating,
  and the burst (exact first press, keyframe repeats, the offset the OSD reports) must not end in that gap, so the burst
  timer does not run while scrubbing. A landing at the end held by scrubbing drops further presses forward, which would
  only decode the last GOP again.
- **`AudioJoin` brings the audio back behind it** (`AudioJoin.swift`; one per engine, cancelled by `cancelPreroll()`):
  1. It waits until the change to rate 0 is applied, then flushes the renderer, **only if what it holds reaches past
     where the new audio starts** (`AudioJoin.needsFlush`: the renderer's `bufferedEnd` against `clock + latency`, both on
     the clock's timeline; a seek on pause applies the same rule from where the picture landed). Audio that ends before the
     start is late once the clock gets there, and the synchronizer drops it without a sound; so a seek forward past what
     was fed, or a series of them, keeps the renderer, and a seek back or a short step forward within it flushes.
     The flush is what costs: with 5.1 to AirPods (the engine's renderer settings) it stops the output device's IO about
     100 ms later, and the device runs again ~0.5 s after that, so the sound came back up to a second after the last
     seek of a series. Holding the clock at rate 0 does not stop it (0.6 s held, IO running), nor does a flush of stereo
     with the renderer's default settings; forbidding spatialization in code (`allowedAudioSpatializationFormats = []`)
     did not avoid it either (probes of 2026-11-01; turning spatial audio off in Control Center did, not investigated).
     `flush(fromSourceTime:)` is no way around it for a seek back: it refused every time, even with the clock still at
     the old position, and the old audio played on. Flushing under a held synchronizer took 60–80 ms on AirPods,
     under a running one ~350 ms.
  2. It feeds audio from where the picture is *now*, not from the seek's target: buffers that end before
     `clock + latency` are dropped and the one that straddles it is shortened to the sample (`AudioSampleTrim`; an AAC
     packet is 21 ms, AC-3 32 ms, and whole-buffer cuts would put the audio off by that much from seek to seek).
  3. When the renderer holds `BufferingPolicy.audioAheadToStart` past the point it will start at (`clock + latency`), or is
     full (a held synchronizer takes only so much: an enqueue that waits on it `BufferTrackingAudioSink.fullAfter`,
     50 ms, `isRendererFull`; one with room returns at once), or the audio has ended, the synchronizer takes the clock
     over. A renderer kept (step 1) is usually full of
     the old audio, which it drops as late only once the clock runs: the new gets in after the hand-over, so the join
     stays on until it is `audioAheadToStart` ahead of the clock (`settleTimeout`, 1 s; not just the low watermark,
     which the clock moving on by the next check would put it under), and `checkForStarvation` leaves the audio out
     meanwhile (without a picture it would hold the clock on a renderer that, held, never makes room). The hand-over:
     `PlaybackClock.handOver(after:)` gives it `setRate(rate, time: T(H1), atHostTime: H1)` with `H1 = now + latency`,
     `T(H1)` the position the provisional clock holds then. From `H1` on `currentTime()` reads the synchronizer, once it
     reads where the provisional clock is (or `settlingTimeout` has passed); until then it keeps projecting, so the clock
     never steps back. A change of speed while provisional re-anchors the provisional clock (`changeProvisionalRate`);
     the join takes the rate at the handover.
  4. The wait is bounded (`AudioJoin.timeout`, from the moment the picture's clock starts): past it playback goes to
     buffering (`holdForBuffering`), the honest state of waiting for sound, not a clock started over an empty renderer.
  While joining, `checkForStarvation` judges by the picture only (`audioJoin.isActive`); the time observer does not fire
  while the synchronizer is held anyway.
- **`play()` after a seek that did not resume** (a seek on pause, or one the user paused during) is a join as well:
  `audioJoin.isRendererStale` is set by any seek and cleared by a join that ends. Without it the clock started on an empty
  renderer and buffered at once (12 of 12 runs on AirPods).
- **Without a picture** (audio-only media) there is no clock to run ahead: the clock is held and started, one latency
  ahead, when the audio is ready, and nothing is cut.
- **A seek waits for the video feeder of the run it supersedes to unwind** (`waitForUnwind(of:)`, on `seekQueue`, before
  the decoder is flushed and the demuxer moved), then clears the frame queue once more. The feeder is only cancelled, and
  one inside a decode of a packet from the old position delivers its frame after: `SeekPreview` takes the earliest frame
  the decoder emits for a keyframe seek, so that stale frame won over the landing's. The clock then started at the stale
  frame's time (1890.2 s for a seek to 1898.84 s) while the demuxer and the queue were at the landing (1900.4 s): the
  queue held frames 10 s ahead of the clock and `popFrame` held them until the clock got there, a frozen picture with no
  spinner (seen on a LAN MKV in about half of long forward series). With the old debounce no feeder ran when the next
  seek came; now one starts at each landing.
  The wait is `decoderStallTimeout` plus half a second, so it ends only when the feeder has left or the stall guard has
  given the decoder up and it is being replaced: a slow but live decoder is never left behind to emit its frame into the
  preview. (`StaleFrameSeekTests` holds a decode in flight and checks the landing.)
- **A seek that lands at the end** waits `endOfMediaWait` (300 ms) for more presses before the media ends; the repeats of a
  held key would otherwise land in the next item a completion loads.
- **Do not ask the HAL on the main actor** while the output device is stopping or starting (`currentOutputLatency()`): the
  query waited ~230 ms behind the device, which stalled the main thread in the middle of a series of seeks. `AudioJoin`
  asks it off the actor, after the clock is idle.

What it costs: the sound comes in after the picture, a hundred or so milliseconds later on speakers and a few hundred
on AirPods, in sync from the first sample it plays (the start of the sound is skipped, not shifted). While a key is held
there is no sound at all.

**What was measured** (4K HEVC / DV MKV on a local disk, `SeekSpinnerTimelineTests`; AirPods, output latency 171 ms):

| | Before (debounce + wait for audio) | Now |
|---|---|---|
| Held arrow key, system repeat rhythm | spinner from ~600 ms to 100 ms after the release | no spinner |
| 12 taps with a pause of 120 / 200 / 350 ms | spinner 1.0–1.6 s / 0.3–0.9 s | no spinner |
| `play()` after a seek made on pause, clock moving | 346–378 ms | 211–232 ms, no buffering |
| `play()` after a seek the user paused during | 346–369 ms | 259–298 ms, no buffering |

A probe of the take-over (`setRate(time:atHostTime:)` after a flush, margins of 0 to a latency and more, built-in speakers
and AirPods) showed the synchronizer reading the provisional clock's position from `H1` on at every margin, and the call
returning in 1 ms. That reading is the timebase, not the device: that the sound is in sync is judged by ear, on the
`flashClick` preset (a white frame and a click on every second; `flashClickAudio` is its sound alone, to add as a track).
`SyncPatternTests` checks on it what a test can see: that the white frame is picked when the clock is at its second
(within a frame: it is picked for the next vsync), after a load, keyframe seeks forward and back, an exact seek, an audio
delay and with an added file's audio; and that the audio handed to the renderer has each click at its own timestamp, to
a few samples. A 100 ms pick offset or a 1 ms audio timestamp offset fails it. The preset's FLAC comes in 100 ms packets:
Matroska keeps milliseconds, and 1024-sample packets put the audio after a seek ~0.35 ms off its timestamps.

**Why not "as in mpv / IINA"** (`.ref/mpv/audio/out`). mpv does not restart the audio device on a seek: `ao_coreaudio.c`
pulls audio from an AudioUnit and on a seek only calls `AudioUnitReset`, which empties its buffers and leaves the unit
running (it is stopped later, after an idle timeout; restarting it "takes a noticeable amount of time", with a wireless
device most of all). `AVSampleBufferAudioRenderer` has no such operation: the only way to empty it is `flush()`, which
restarts its audio queue and, on some routes (multichannel to AirPods), the output device's IO with it (see
`BufferTrackingAudioSink` and step 1 above). That is the cost of this stack, paid now only when the renderer holds audio
past the new start, and mpv's playloop, which restarts after a seek only when the first frame and the audio are ready, does not carry
over to it. So the audio is kept off the picture's path. (What is verified here is the `ao_coreaudio.c` code and our
measurements; how `ao_avfoundation` feels in IINA is not.)

**Changing the audio track** is an exact seek to the current frame (`rereadPosition`): only the selected streams are
read (`applyStreamSelection`), so the new track's packets around the position were dropped and the media is read
again from the keyframe before it. It used to stop the clock for 140–230 ms, which was the wait for the new track's
audio; since the picture no longer waits for it, the picture only stands while that seek lands (decoding from the
keyframe to the current frame, barely visible in the bundle), and the new track's sound joins behind it with a
flush (`expectFlush`: the old track's audio, in a format of its own maybe, is not left to play out as late).

### FrameQueue

A fixed-capacity, pre-allocated ring buffer of `DecodedFrame?`:

- Pop advances `head` in O(1) and immediately nils the vacated slot — each `CVPixelBuffer` pins an
  `IOSurface` from the decoder's pool, and holding it for a full rotation starves
  `VTDecompressionSession`.
- Frames with non-decreasing PTS append at `tail` in O(1); out-of-order B-frames are placed by
  binary search, shifting only the few affected slots.
- `lastRenderedBuffer` keeps the frame on screen so mode switches and scrubbing while paused can
  re-render it (`renderCurrentFrame()`).

### Network read-ahead

Read on demand, the demuxer reads only when a feeder asks, and the feeders stop asking about a second and a half
ahead (a full `FrameQueue`, the audio renderer's second). Over a network that is all the margin playback has, and
a demuxer that downloads segments inside its read can't be measured for throughput while
reads wait on the feeders. So a network source is read ahead, as mpv's demuxer cache does
(`MediaDemuxer+ReadAhead.swift`): a thread of its own reads packets into the demuxer's queues up to
`ReadAheadLimits` (30 s of media ahead of the packets taken, 192 MB) and waits there.

- **Locks.** The input (`AVFormatContext`) stays behind `lock`, held through blocking reads; the queues and what
  goes with them (`targetPts`, `targetAudioPts`, EOF), and the track selection, are behind `queueLock`, held
  briefly. Whatever holds `queueLock` releases it for a blocking FFmpeg call: the read-ahead thread for
  `av_read_frame`, a seek for its reads and `av_seek_frame` (the feeders are stopped then, and `lock` keeps the
  thread out). What a read does with a packet comes after the call returns, under `queueLock`. So consumers, which
  take packets under `queueLock` alone, and track selection on the main thread never wait for the network. The rest
  takes `lock` through `lockIO()`, and the thread steps aside between packets for it (the unfair lock would
  otherwise let it take the lock straight back and keep a seek waiting).
- **Consumers.** The feeders take what is queued and get nil at once when nothing is (`isVideoEOF` / `isAudioEOF`
  tell each stream's end, after the thread stopped at the end of the input, as reading on demand does; a stream
  ends when its own queue is empty, so the video decoder is drained while longer audio still plays, and an input
  with no audio track selected has ended its audio); the synchronous pumps on `seekQueue` (seek previews, frame steps)
  wait for the thread (`nextVideoSample(waitingForReadAhead:)`).
- **Seeks and packet cache.** Read-ahead packets are stored in `DemuxerPacketBuffer`. Consumed packets are
  retained as backward history (`backBytes`, up to 64 MB), pruned strictly by whole GOPs (so the buffer's head is
  always a keyframe) with a hard cap at 2× limit (falling back to linear pruning for streams without keyframes, like
  intra-refresh). Keyframes are indexed (binary searched) for video only. Audio history is pruned linearly with a 0.5 s
  margin before the earliest retained video keyframe (audio decoder priming); without video (an audio-only input, such
  as the external audio of another input's picture), by size alone, so it reaches as far back as that picture's
  history. History is off (`maxBackBytes = 0`) for live streams, whose cache is never used. A ladder keeps it like
  any input: each video packet carries the `variantGeneration` it was read in (`MediaDemuxer.variantGeneration`, bumped at a
  variant's splice), and a cached seek of a ladder is served only when the keyframe it lands on and the cursor's
  position have the same generation, with no splice between them (`keyframesShare`): the engine's variant label,
  `pendingVariantChanges` and the decoder's description stay right without a journal. After a variant chosen by hand
  the packets must also be of the variant read now (the engine seeks at once to show it), and nothing is served while
  it is asked for or being switched to (`variantSwitch`, read under `queueLock`, which every write holds). Audio: the
  variants switch only when their audio streams share a time base (`canSwitch`), as queued audio keeps none.
  Seeks landing within the buffered range (backward into history or forward into pre-read packets) are satisfied
  atomically under `queueLock` without network I/O (`seekWithinCache`, tried first by `MediaDemuxer.seek`;
  `seekReportingCache` also tells the engine whether it served the seek). A seek to the start finds a first picture
  presented up to 0.25 s after 0 (B-frames, edit lists). A keyframe (any packet, for audio) whose timestamp goes back
  starts a new timeline (`searchFloor`): older packets are not searched, stay queued to play if not yet taken, and are
  dropped once taken. Anything else is a slow seek (`performSlowSeek`), which clears
  the buffer and re-anchors the read-ahead thread at the target:
  - a cache miss, a live stream, a ladder's seek across a splice (variant and resolution desync);
  - an HLS subtitle rendition selected after the packets were read (`selectionOutdatesCache`: the rendition is a
    playlist read only while selected, so they lack it; the demuxer holds the flag until a slow seek, which the
    engine's re-read for the rendition is). An audio track needs no flag: its queue is emptied at selection, and a
    target the audio left does not cover misses;
  - a timeline break (above) the cursor has not passed (`isBeforeBreak`: the position is on the older timeline and a
    target found on the newer would land on other content), or one only the video or only the audio has met so far
    (`breakCount` differs: one stream is on a timeline the other has not reached). A slow seek clears both;
  - a selected bitmap (PGS / VobSub) or closed-caption subtitle track (their decoders keep state between packets);
  - a read-ahead that ended before the container's duration (a dropped connection can read as EOF, and playback would
    end where it dropped; a seek in a cache that reaches the duration keeps the end, which is the media's).
- **Limit.** The seconds ahead are counted from the video taken (the audio's, without video). A stream with nothing
  queued is read for up to the byte limit, as in mpv: video that ends (or starts) further than the limit from its
  audio would otherwise stop the thread for good, with no end of input.
- **Sources.** A URL, and a saved HLS manifest of network media (`MediaURL.isNetworkSource`). A saved manifest is read
  by `StreamingInput` as any playlist: its relative addresses are files, the absolute ones go over the network. Other
  sources are FFmpeg's, opened with the network options (`MediaURL.applySourceOptions`).
- **HLS.** `StreamingInput` opens a playlist (one request for each playlist, a probe of the top rung, the link's rate),
  reads its segments, renditions and live window, and splices a variant switch at the read position: see "The client"
  and "Variant switches" in `docs/HLS.md`.
- **DASH variants** are the client's, as HLS's: a manifest's ladder (the pictures of the best one's codec and range) is
  the demuxer's variants, its sounds the manifest's own, and a switch is the splice described in "Variant switches" in
  `docs/HLS.md` (the client reads the lanes by decode time, as for HLS). FFmpeg's DASH demuxer, which read the lanes by
  presentation time and needed the old variant's pictures held back for a splice, and the patches it needed, are gone.
- **Adaptive bitrate** (`AdaptiveBitrateLogic`, `MediaDemuxer+AdaptiveBitrate.swift`) chooses the variant while
  reading ahead, for HLS and DASH alike, until one is chosen by hand: the requests and their measure, the decisions,
  giving a download up, and what was measured are in "Adaptive bitrate" in `docs/HLS.md`. **Renditions** (`EXT-X-MEDIA`
  audio and subtitles) and their selection are in "The client" there.
- Tests play local files only: `NITS_READ_AHEAD_LOCAL=1` reads them ahead too, to run the suites that way.

### Discontinuities in HLS (`EXT-X-DISCONTINUITY`)

How the client puts every run of segments on the playlist's timeline (`TimestampAnchors`, a sequence's offset
shared by all lanes), places the segments from the media (`StreamingTimeline.measure`) and follows a change of the picture's
size at a break is in "Timeline and discontinuities" in `docs/HLS.md`. The demuxer sees one timeline; its packet
cache's `searchFloor` is a safety for what the client does not cover.

### Background playback

On iOS (`UIBackgroundModes = audio`, always on) media with sound keeps playing when the app leaves the screen, as audio
only; the picture comes back with the host. `PlayerEngine.hostDidEnterBackground()` does not pause what plays with sound:
`dropPictureForBackground()` cancels the video feeder, waits for the decode in flight (`waitForUnwind`, as a seek does),
empties `FrameQueue`, drops the decoder's session and tells the demuxer to drop video (`setPictureDropped(true)` →
`MediaDemuxer.setVideoDropped(true)`). From then on `PlayerEngine.hasPicture` (`media.hasVideo` and not dropped) is false,
and the paths that decide how to play, seek, join the audio, feed and buffer use it, so the media is played as the
audio-only media the engine already knows; `media.hasVideo` stays what the media is, for the UI.

Why the demuxer needs its own flag, not a deselected stream: the read-ahead measures its limit from the video's position
(`consumedSeconds`), so with the video feeder stopped it would freeze and the audio would run dry after the limit (30 s;
the on-demand path of a local file stops at the video queue's 180 packets, ~7.5 s). Dropped, video packets are read but
not queued, the audio drives `consumedSeconds` and the empty video queue no longer means "read on", the history limits
are 0, a seek goes by the audio alone (its time base, no keyframe search) and the packet cache refuses (the video has a
hole; only a slow seek, which reads the input again, clears it). A variant switch or a track change cannot clear the flag
(`configureVideoStream` sets `videoStreamIndex`, not it).

Any start while in the background is audio only: `play()` (Play from the lock screen, the end of an interruption,
repeat-one) drops the picture first, and does nothing for media without sound; a load that ends there (the host's queue,
the playlist's next item) drops it before the read-ahead starts when the media has sound, and ends paused on its first
frame when not. A seek in flight on the way out, or media without sound, still pauses. On return (`hostWillEnterForeground`)
the picture comes first: the flag is cleared (the demuxer queues video again, its cache outdated), the decoder session is
dropped, the display layer recovered, and an exact seek to the position that stands (the clock's when playing, `currentTime`
when the sound was moved, the snapshot when the picture was never dropped) brings the picture back. Stage 1 accepts the
click of that seek (the audio renderer is flushed, `AudioJoin.needsFlush`); a picture-only catch-up that keeps the clock
and the audio is the next step if the click is audible on a device. HLS segments carry video with the sound, so the
network is not saved in the background (a separate audio rendition would).

**Waiting for media keeps the app awake.** iOS suspends an app with background audio about 5 s after its sound stops
(audiomxd lets its assertion go, runningboardd suspends the task), and buffering stops the sound: the synchronizer is held
at rate 0. Suspended, the app can neither wait for the network nor read on once it is back, so every outage longer than
the read-ahead stopped playback until the user opened the app (seen 2026-11-25 on an iPhone: a request "of 48 s" was the
app asleep, and the read-ahead's error was logged on waking). While buffering holds the clock in the background
(`isBuffering && isHostInBackground`), `BackgroundOutputHold` has the route keep its output running
(`AudioOutputRoute.keepOutputRunning`), up to 5 minutes a wait, then lets it go. The iOS route plays silence on an
`AVAudioEngine` of its own (`SilentOutput`), in the session it has made active only (an engine started on an inactive
session would activate it behind the count of its holders): a deactivation or an interruption stops it, the next
activation starts it again while it is still asked for, and it starts again after a change of output stopped it
(`AVAudioEngineConfigurationChange`) or a start failed. The renderer, the clock and the synchronizer are not touched. This
is VLC's behaviour (its audio unit renders silence on an underrun and is stopped only on a pause, so iOS sees the
pause) and ExoPlayer's (its wake and Wi-Fi locks are held while buffering with the intent to play). Not covered: a seek in
the background, which also holds the clock while it reads the network.

### Live streams

An HLS playlist that slides (no `ENDLIST`, not `EVENT`: a YouTube live stream's DVR window of about 15 minutes) is a
live stream. It has no duration (`MediaInfo.duration` is 0, so everything keyed to a duration stays off: the end of
media, history, resume, thumbnails); what is played is a **window**, `LiveWindow`, from the first segment its playlist
lists to the end of the last. Both ends move with real time.

- **The window comes from the input.** `StreamingInput` tells it after each `read` (`liveWindow`; see "Live playlists" in
  `docs/HLS.md`), `MediaDemuxer.publishLiveWindow` reads it on the reading thread into `liveWindowState`, a lock of its
  own like `readAheadState`, with the time it first saw the window (`LiveReport.loadedAt`: the load's, which the
  engine, reading it much later after a pause, moves the window on from). Only the variant playing's playlist sets it.
- **A stream that ended** (`LiveStream.isEnded`) is a recording: the last window stands, seeks stay in all of it, there
  is no edge (no badge, no "go live"), the timeline shows time into the window and its length, and playback ends where
  the window does (`isAtEndOfMedia`).
- **`LiveStream`** (`engine.live`) owns what the engine makes of it: the window as last told and **extrapolated** (a
  demuxer that has read 30 s ahead loads the playlist no more until playback catches up), how far behind the edge the
  picture is, and where "go live" lands. The edge is the clock plus the greatest `end - clock` the loads of the last minute told, not the
  last load's end plus the time since: a playlist grows in steps of a segment (5 s at YouTube), loaded whenever the
  demuxer reads, and the last load's edge made the distance behind it, constant while playing, jump by a segment. The
  start stays while the playlist grows from the stream's beginning (YouTube lists all of it up to an hour, `34:05` of
  a stream 34 minutes old), and moves with the clock once it slides. A minute of samples, so that a stall of the source
  does not leave the edge ahead of the real one for good (the badge grey). During a stall the distance behind the edge
  grows with the clock, on purpose: a source that stopped looks like a paused picture near the edge whose read-ahead is
  full (both read nothing more, the playlist loads unchanged), and a distance that stood would be wrong for the latter.
  `PlayerEngine` feeds it at every tick (`trackLiveWindow`) and
  resets it with the media. The timeline stays in the stream's own timestamps (an hour into a broadcast, not zero): the
  UI maps them onto the window.
- **Start and seeks.** A live stream starts behind the edge by the window's `holdBack`, whatever the requested or saved
  start: the source's (`suggestedPresentationDelay`), else three target durations, and for a history of numbered
  segments a segment and two polls of the head (`DASHHistory.holdBack`: the listed edge stands still between them, and
  YouTube's 5 s segments played 6 s behind it stood buffering at the end of each). `edgeMargin` (6 s) is only for a
  window that tells none. Seeks go through `clampedSeekTarget` into the window: `startMargin` (10 s) after its start, as
  the oldest segments expire from the server while they are fetched, and the hold-back before its end. A keyframe seek
  within a segment of where "go live" lands lands on the keyframe before its target, not the next one: that one is up
  to a segment on, into the margin (`allowsLandingAfter`; the window tells its target duration as `segmentDuration`). A
  step forward that would land so behind the picture or on it again (from within a segment of its target) is not made
  (`holdsStepForward`). The margin is the greatest hold-back told, so that a variant of longer segments does not move the
  edge and the badge back and forth. The badge counts as at the edge up to the hold-back, 4 s more, and the window's
  `edgeLag` more, 10 s at least (`isAtEdge`): the edge reckoned is the freshest listing's of the last minute, which may
  come to lead the one the start was measured from by as much as a listing trails what is published (a reload, a
  target duration; a live history's poll of its head and a segment, `DASHHistory.listingLag`: started 15 s behind, it
  was seen 23 s behind, playing all the while). A picture whose place has expired
  from the playlist (a long pause) is brought back into the window by the tick. The repeats of a key held at an end are
  one seek, though the end moves with the clock while it goes: a `ChaseTarget` remembers the end its target was cut to
  (`bound`), and a press cut to the same end does not start the seek over; a skip that stops short of the edge is not
  one to the edge, however near. (The seek lands where the edge was when it began, up to as far behind as it took.)
- **The read at the edge waits** inside `read`, holding `lock` (see "Live playlists" in `docs/HLS.md`), so `seek` of a
  live stream takes the lock as `lockIO(yielding: true)`: the interrupt context answers `AVERROR_EXIT`, which the
  read-ahead thread does not take for an end of the input (it steps aside), and the seek repositions what it left.
- **Reading that stops.** The read-ahead ends on an error or an end of input, as for any source, and only a seek starts
  it again. A live stream has no end it can hold for (a playlist that fails to load for good, a server error, spends
  the lane's three reloads in a row), so `trackLiveWindow` seeks to the picture's place to read again when the demuxer has stopped
  and what it read is played (`LiveStream.shouldRecoverReading`: ever less often, 5 s to 30 s, for as long as it lasts). A picture
  whose place expired from the window is brought back the same way, at most every 15 s (a window of a few segments
  moves past every seek's landing before it prerolls).
- **UI.** The timeline spans the window; the time at its left is the distance behind the edge; `LiveBadge` beside it is
  red at the edge and grey behind it, where a click seeks to the edge (`seekToLiveEdge()`). No thumbnails.

**A live stream's history as segments** (`ResolvedMedia.liveHistory`; the app's setting `AppSettings.liveHistory`, on, `--no-live-history` turns it off). YouTube's
HLS playlist holds an hour at most (30 s where the broadcaster has no DVR), but the adaptive formats of a live stream are
numbered segments of one URL (`…&sq=N`) the server keeps for days; so are those of a premiere on the air (`source=yt_premiere_broadcast`, which the server numbers and times the same way). The resolver builds a manifest of them
(`SegmentedDASHManifest`, `YouTubeLiveHistory`) and tells the demuxer, with `LiveHistory`, where the stream's time stands.

- **The window is the playlist's, as for any live stream.** The history is the DASH client's alone (`StreamingInput` told the
  manifest as playlists, `DASHHistory` in `DASHPlaylists`): the static manifest the resolver made goes a day past the head,
  and what is listed is the segments up to the one before the head the source tells (below), from where the window has
  slid to (the segments whose time has passed since the first load count as expired, as the engine slides its window), so
  the window is read off the input like HLS's and the media plays as live (`isLive`, no duration). FFmpeg's DASH demuxer
  (gone since) did not do: it did not seek a `dynamic` MPD, starts it a minute before its end and reloads it from its address. A history
  with no source (a manifest that ends at the head) is a finished playlist the demuxer tells as live, its window the resolver's.
- **The timeline is rebased to zero** (`timelineOrigin` = the first segment's start, as for MPEG-TS and HLS), and
  `MediaInfo.timelineOrigin` keeps the stream's time at that zero. A position is saved in the stream's time (time plus
  origin): the window's start moves between runs, the stream's time does not.
- **Times of segments are read from the segments** (`FragmentStartTime`, the `tfdt` in the first 2 KB of a ranged
  request): their lengths are not one (mostly 5 s, runs of 4.933 s, the odd 1.667 s). The manifest has the length that
  fits two segments whose times were read, an hour apart (`SegmentedDASHManifest.window(through:…)`), so a seek lands
  within seconds of its target, on the segment's keyframe. Every run says where it starts (`t=`), from the exact lengths:
  the demuxer adds up lengths in whole milliseconds, up to half of one off in each segment, which is a third of a second
  over a run of an hour and would pile up over a day of runs. `SegmentTimeSearch.oldestAvailable` finds the first segment the server still has.
- **The manifest has every incomplete format the page lists, grouped as an ordinary video's.** Pictures by codec family, dynamic range
  and container (the 60 fps rule at 720p and up), the sound of each language a set of its own: one rule for both
  (`YouTubeFormatGrouping`, NitsKit), told to `SegmentedDASHManifest` as a `group` of each stream, which makes one
  `AdaptationSet` of each. So the history has a ladder with adaptive bitrate (the client reads the rungs of a codec as
  variants, as for any `.mpd`), and the codec is chosen as for one: `MediaResolverChain.offeringChoices` offers the codecs by
  `VideoCodecPreference`, each choice the manifest's own location with the picture in its fragment (`DASHSelection`), the
  history (`liveHistory`) kept. `-f`'s two formats (`YTDLPResolver.liveHistorySelector`, H.264 MP4 and AAC) only say that the
  page has a history. The segments of one number start at the same time in every format and container, so the times are read
  from one MP4 stream (`YouTubeLiveHistory.reference(of:)`: a WebM's clusters have no `moof`) and serve them all. VP9 in WebM
  plays: each segment is a WebM of its own (YouTube's live muxer writes the Segment with no length), and FFmpeg's Matroska
  demuxer reads the segments as one stream (real segments of Sky News, four in a row: all 600 pictures; a muxer that writes the
  lengths gives 2 of 4, and is not what YouTube sends). 2160p and HDR (VP9 HDR10, AV1 HDR10 in MP4) come in as the page lists them.
  The sound is AAC (itag 139, 140) by its address.
- **A hand switch of the picture** (codec or rung: `selectVideoFormat`) loads the history again with the choice, and
  `MediaLoadRequest.livePosition` makes it start where the picture was (the request carries the stream's time, so a load that resolves again, with another `origin`, lands in the same place), at the
  edge when it was there (`LiveStream.keptTarget`, `isAtEdge`); a live stream's start is otherwise always the edge, or where it
  was left.
- **A renewal takes what the page still lists** (`YTDLPResolver.liveSegmentURLs`): with a ladder of a dozen streams one fewer in yt-dlp's
  answer is no reason to fail the rest, only none of them is; a stream not renewed keeps its old address, and once it expires the
  lane skips its segments as holes after a 403 and a renewal each (it does not drop the rung).
- **Depth is a day** (`YouTubeLiveHistory.maxHistory`) on purpose: the server's edge answers 404, 500 and 503 for seconds
  per request, finding it cost 41 s of start on NASA's stream, and a day is as deep as the web player's DVR.
- **The head is followed by the playlist's reloads** (`DASHHistory`). The manifest, static, goes on a day past the head
  (`YouTubeLiveHistory.futureSegments`), and names a stream by a key, never by its signed address
  (`https://live.nits.invalid/<format id>?sq=N`, `LiveHistory.streamAddress`): the loader asks the source
  (`LiveSegmentSource`, YouTube's is `YouTubeLiveSource`) for the real address of each segment at its request
  (`PlaylistSource.address(of:)`), so the signature, which expires in about six hours, is renewed in one place: ahead
  of its `expire` by a margin (yt-dlp is asked for the page again), and at once when a segment is refused (403, once:
  `renewAddresses`). What a playlist lists of the day is the segments up to **the one before the head** (the newest the
  server reports, less one), so a segment the CDN reports and does not serve yet is never listed, and the lane's rule for
  a segment that fails (it is skipped at once, a hole in the time of that stream, the other going on, so picture and sound stay
  together; `skipsASegmentThatFails`; a failure of the network is asked again instead, see "The client" in `docs/HLS.md`)
  is one for all the client's sources. The cost is a segment of delay at the edge. Its
  rules:
  - the head is asked for by a reload (the lane reloads every target duration), no more often than `headPollInterval`, by
    the first lane that finds it due (a request without `sq`, whose answers all carry `X-Head-Seqnum` and
    `X-Head-Time-Millis`); the opening's own asks list what the resolver knew, so the playlists of a picture and its sound
    start alike;
  - when the head stood still for `segmentWaitLimit` (a minute), **the source decides whether the stream is over**
    (`LiveSegmentSource.hasEnded`; YouTube's asks yt-dlp for the page, `is_live`, as the player knows it): over, the
    playlist ends after the head's segment (`hasEnded`, which the window carries to `LiveStream` as a recording); still
    on the air (an encoder restarting, a source gone silent), the wait goes on with no limit, asked again after another
    limit (`updatePeriod` of a day keeps the lane from calling the playlist stuck); no answer: with the server answering
    (any answer, a refusal without a head too: it is there) and its head standing, a few asks more and it is the end
    (yt-dlp fails on a page whose stream is gone, "recording is not available"); with the server not answering either,
    it is the network, and the wait goes on with no limit.
  A segment the CDN **redirects** is followed (`HTTPSessionTransport.open(followsRedirects:)`, which the client's loader
  always asks for): YouTube's 4K tier (itag 401, AV1) is on another server, and a CDN may do it to any segment. A refusal
  from where a redirect led (403) renews the signature as any other. A seek is served by the lane as for any playlist, and
  gives way to a wait for the next reload at once (`shouldAbort`). Measured on a real stream before the move (Sky News,
  1080p60, through the gate): four minutes through the edge in real time, the longest gap 5.1 s (a segment's length), two
  renewals of the signature meanwhile with nothing noticed.
- **The last frame or two of a stream that ended are lost.** The end is a segment that fails to open, found by the stream
  the DASH demuxer reads first (the one whose time is behind, mostly the sound): its failed reopen ends everything, and
  what the other holds of its last segment, a frame in decode order, is not read. A clean end by the timeline does not
  do it. Of no consequence for a recording after the end of a broadcast.
- **The position is kept in the stream's time** (`MediaInfo.timelineOrigin` plus the engine's), not the window's, whose
  start moves between runs, and shared with the recording that follows the stream (the same history key, `youtube:<id>`).
  `saveCurrentPlaybackProgress` saves it for a live history, which has no duration (`PlaybackRecord.duration` is how long
  the stream was then: the window's end in the stream's time, a lower bound), and with it the speed and the other
  preferences. On the air it is not "watched to the end": `PlaybackRecord.wasAtLiveEdge` says whether it was left within
  `LiveStream.edgeTolerance` of the edge. A load starts a live history where it was left (`LiveStream.resumeTarget`) if it
  was not at the edge and the window still holds it (a margin after its start, before the edge), else at the edge as
  every live stream does. Once the stream ended it is judged as any recording: a position at its end starts over.
  Not verified on a real stream: that the recording YouTube makes of a broadcast counts its time from the stream's
  start, as the segments do (a position saved on the air would then resume at the same moment of the recording).

### Backpressure

- **Video** — the feeding task stops decoding once `FrameQueue` holds 40 frames and resumes below
  25, polling with `Task.sleep` (no thread blocking).
- **Audio** — buffers go through `AudioRendererSink.enqueue`, which suspends under renderer
  backpressure: on macOS 27+ via `AVSampleBufferAudioRenderer.Receiver.enqueue`, on macOS 15–26 by
  waiting on `isReadyForMoreMediaData` with `Task.sleep` before a direct `enqueue(_:)`. Both throw
  `CancellationError` if cancelled before the buffer is accepted, so pause keeps it pending.

### Stalls and buffering

**Stalled decoders.** A hardware decoder runs in `VTDecoderXPCService`, and `VTDecompressionSessionDecodeFrame`
waits for it synchronously; when the service stops answering, the call never returns, and nothing can unblock
it: flushing or invalidating the session starts by waiting for the same service. So the engine never calls a
decoder where a stall would hang it. The video feeder and the work on the serial `seekQueue` (seek previews,
frame-step pumps, the flush after a load) go through `StallGuardedVideoDecoder`, which runs each blocking call on
its own queue and waits at most `decoderStallTimeout` (3 s; calls normally return in milliseconds). On an overrun
the decoder is silenced and later calls return at once, so the caller finishes without it (a seek lands without a
preview frame) and `recoverFromStalledDecoder` installs a replacement, a new session first and software
decoding after a second stall, then seeks to the target of a seek in flight, else to the last presented frame.
The stalled call keeps its GCD thread for good; the feeder awaits its calls, so no cooperative-pool thread is
lost. Without the guard on `seekQueue`, one stalled seek would hold every later seek, step and load behind it.

**Buffering.** The synchronizer starts with `delaysRateChangeUntilHasSufficientMediaData = false` and, once
running, never waits for data. When media runs out mid-playback (a slow network or disk; a video decoder too slow
for realtime, which also starves audio because the demuxer reads no audio past a full video packet queue), the
clock would run on through silence, and everything arriving later would be late. `PlayerEngine+Buffering` stops
the clock instead, sets `isBuffering` (`isPlaying` stays set) and restarts it where it stopped, like mpv's cache
pause:
- **Units.** Audio in seconds of playback (media seconds ÷ rate): the renderer queues about a second of playback
  at any rate (0.9–1.4 s of media at 1x, 2.8–3.9 s at 4x). Video in frames: while frames arrive the feeder keeps
  25–40 queued whatever the frame rate, which at 60 or 120 fps is well under half a second, so a threshold in
  seconds would read a full queue as running low.
- **Trigger** (checked by the 20 Hz periodic time observer): under 0.15 s of audio queued in the renderer
  (`BufferTrackingAudioSink` tracks the end of the latest enqueued buffer) *and* under 20 frames queued. Audio
  alone is not a shortage: a track ending before the video must not stop playback, and then the frame queue stays
  in its range. A low frame queue alone isn't either (a decoder briefly behind), and waiting for an empty one would
  let the clock run into silence for however much more video than audio was queued. Without audio: frame queue
  empty with the clock two frames past the last frame.
- **Resume**: 30 frames *and* 0.5 s of audio queued, or demuxer EOF, starting the clock as a resume from pause
  does. Both are above the trigger, so a resume does not run straight back into a hold. Audio that has not changed
  for 0.5 s counts as all there is (the held renderer is full, or the demuxer reads no audio past a full video
  packet queue): playback then resumes with it if it is above the trigger or video is ready, and stays held if
  neither, as nothing is arriving.
- **A full renderer is never a shortage**, whatever is ahead. Full: one buffer has waited on it
  `BufferTrackingAudioSink.fullAfter`, 50 ms (`isRendererFull`, which `AudioJoin` uses too; a buffer pending for an
  instant is no sign of it). It may be full of the old position's audio, kept across a seek forward (see "The master
  clock and resuming after a seek"), which it drops as late only while the clock runs. The audio then does not trigger
  buffering. With one demuxer and the audio under the watermark, the picture decides, as with audio of its own: few
  frames and its input run dry (`isVideoReadAheadDry`); not the frame queue alone, which with audio ahead is a decoder
  behind, and the renderer is full through most of playback. A hold resumes once the audio has settled (and the
  picture is ready); without a picture nothing else would end it. A resume with the renderer full and under the
  watermark ahead leaves it marked stale (`BufferingPolicy.holdsAudioForPosition`, `isRendererStale`), until the
  running clock has `audioAheadToStart` of new audio ahead (`clearStaleRendererOnceAudioIsAhead`, also after a join
  that timed out): left stale, every pause and play would go through a join and its flush. Before, a hold at 1.7x
  right after such a seek never ended: 0.254 s of new audio against a watermark of 0.255 s, and the held clock kept
  the old audio in for good. A hold that lasts logs its levels after 3 s, then at doubling intervals up to a minute.
- Every path that stops or re-anchors the clock goes through `cancelPreroll()`, which also ends buffering;
  buffering never starts while seeking, prerolling or after demuxer EOF.

**Audio renderer behind the clock.** Starting playback on a Bluetooth route, the device can stop its IO for most
of a second while the audio queue starts (seen with spatial audio being switched on). The renderer then anchors
its timebase back in time: the clock leaps ahead (a burst of dropped frames), and the audio queue stays that far
(~0.6 s) behind it for the rest of playback. The renderer's backpressure releases audio at the queue's pace, so
every buffer arrives late and is discarded, and the queue resyncs several times a second: choppy audio that never
recovers by itself. A pause and resume fixes it, and `PlayerEngine+AudioLag` does the same on its own: when the
feeder has waited for 0.5 s for the renderer to take audio that is due (`BufferTrackingAudioSink.pendingStart`
under 0.15 s of playback ahead of the clock), it re-anchors the clock, at most once every 5 s. A healthy renderer
takes audio about a second ahead, and a real shortage leaves the feeder waiting on the demuxer, not the renderer.

The common case doesn't trip that check. When the Mac doesn't own the AirPods at the start (automatic switching;
they last played for an iPhone), the device first runs its IO on a placeholder: the audio queue starts in ~0.1 s
instead of ~0.3–0.7 s, and the clock goes. About 0.1 s later the device switches to its real A2DP stream, stopping
its IO for ~0.6 s. The queue stays behind by 0.3–0.6 s (the amount varies per start) while the clock doesn't leap
and the feeder still waits about a second ahead, so neither dropped frames nor `pendingStart` show it. The device's
own state does: `AudioOutputRoute` reports `kAudioDevicePropertyDeviceIsRunning`, and
`AudioOutputInterruptionDetector` counts an IO stop under the started clock of a run that began after the clock
started and lasted 50 ms or more. Whether the clock is moving yet tells nothing (the synchronizer can hold it after
the queue started); healthy starts that restart the IO stop it within ~10 ms, while the queue start still waits,
and the placeholder switch comes 100–300 ms in. The engine's own stops (pause, seek, track switch, buffering) stop
the clock first; a renderer flush under the running clock (an audio delay change, a new output device) restarts the
queue and the device's IO with it, so `BufferTrackingAudioSink` reports every flush and the current run no longer
counts. The device is shared, so a run that began before the clock started (the previous media's queue, another
player's) doesn't count either; a device already running for another client and restarted by it is left to the
check above, and so is a new output device's run under way when it is switched to; the route drops a previous
device's events still queued after the switch. Once the device runs again,
the main actor re-anchors the clock the same way, at most once every 5 s, and only if the clock hasn't been stopped
or re-anchored since (a clock generation the detector bumps). The notifications arrive on a queue of the route's
own, never the main one: `setRate` on the main thread can wait for the queue to start, and the start for the HAL to
deliver them, which deadlocked for 15 s with a main-queue listener.

### Display pacing

`CADisplayLink` from `view.displayLink(target:selector:)` / `screen.displayLink(...)`. Unlike
`CVDisplayLink`, it follows the window across screens, tracks ProMotion/VRR, and needs no
`Unmanaged` C callbacks. Lifecycle: `isPaused` / `invalidate()`.

A view's link stops while its window cannot be seen (⌘H, minimized, another Space, wholly covered). Nothing then takes
frames off the queue: the feeder waits at its high water, the demuxer stops at a full video packet queue, and the sound
ran dry within seconds. So the host view reports its occlusion (`videoHostVisibilityDidChange()`), and while it cannot be
seen the engine runs the screen's link, as it does for PiP: frames are still picked by the clock, but not presented
(`isPresentationSuspended`, unless PiP mirrors the layer). This is mpv's behaviour (it skips rendering an occluded window,
its frames go on by the clock) and KSPlayer's (a `CVDisplayLink`, which is the display's, not the window's); the picture
is decoded on, which the iOS background (`hostDidEnterBackground`) instead drops.

The links are created and configured on the main thread but fire on the run loop of a dedicated thread
(`DisplayLinkThread`). On the main run loop every UI stall became a skipped tick and a dropped frame:
SwiftUI redrawing the window waits synchronously for WindowServer (a repeating symbol animation alone
did that every frame), and resizes, panels and sheets all run there. The tick touches only lock-guarded
engine state, the Metal renderer (own lock) and the display layer, whose enqueues and flushes share
`displayLayerLock` with the main-thread previews, seeks and loads; UI state goes to the main actor.

Every tick presents a frame (`DisplayImmediately` / Metal draw), so the tick rate is the presentation
cadence. The link only delivers rates that divide the screen's maximum refresh (120 Hz ProMotion:
120/60/40/30/24), so `preferredDisplayLinkRate` picks the lowest such rate ≥ 48 Hz that is a whole multiple
of the content fps (29.97 → 60, 24 on 144 Hz → 48) and otherwise the screen maximum, whose finer ticks keep
the unavoidable cadence error smallest (25 / 50 fps on 120 Hz; 23.976 counts as 24 within a 1% tolerance).
A fixed 60 Hz request would give 24p film 3:2 pulldown judder; a fixed 120 Hz one wastes ProMotion power on 30/60 fps content.

Frames are chosen for the clock at the vsync they will appear on — `synchronizer.currentTime()` projected to
`link.targetTimestamp` — because callback latency jitters by milliseconds; sampling the clock at callback
time skips frames whenever content fps is close to the link rate.

When no rate is a whole multiple of the content (25p on a 60 Hz-only external monitor: 2.4 ticks per frame),
frames are held 2 and 3 ticks in a fixed pattern; that judder is inherent to the screen. Their boundaries fall
on a lattice of phases against vsync (tick / 5 apart for 2.4), and as the audio clock drifts against the display a
lattice point passes over a vsync every few tens of seconds. The projected clock still wobbles by about a
millisecond from tick to tick, so the frame at that point used to flip between two vsyncs for seconds at a time
(shown a tick late, the next one held a single tick). `DisplayClockSmoother` stands between the projection and
`FrameQueue.popFrame`:
- **Smoothing.** `content time − host time × rate` is low-pass filtered (time constant 0.5 s). A step beyond 8 ms
  (seek, clock restart, rate change, a gap in ticks) restarts the filter from the raw value and is logged. A clock
  that has not moved since the previous tick — paused, or the synchronizer waiting for audio after a start while
  its rate is already 1 — is treated as stopped: returned raw, never projected or smoothed into motion.
- **Phase lock.** A bias of at most half a lattice step keeps the lattice centred between vsyncs. Each pick
  (slack past its threshold, modulo the step) nudges it towards the centre, so it follows the drift; past half a
  step it moves by a whole step, shifting one frame boundary across a vsync once. The bias is the only A/V offset
  added: ±1.7 ms for 25p on 60 Hz, ±8.3 ms at most. Rates without a lattice of ≤ 12 points are not locked.

On an LG UltraFine at 60 Hz with 25p this took the frames sitting on a vsync from about one in five to none: with
audio on the MacBook speakers, 90 s without a single one and without a clock step. With **Bluetooth audio**
(AirPods) the synchronizer follows the headphones' clock, which steps by ±10–13 ms, usually in pairs, in the first
tens of seconds while the link settles; each step makes the lock re-centre, and frames on a vsync flip between ticks
for a few seconds. The cadence diagnostics that measure all this are described in `docs/LOGGING.md`.

The built-in ProMotion panel does not keep an even vsync grid while playing: successive link targets sit 6.25, 8.33
or 10.42 ms apart (steps of 1/480 s), averaging ~118.5 Hz instead of 120, and 15–25 of every 600 ticks are skipped.
That irregularity, not clock jitter, decides where frame boundaries land there, so the phase lock neither helps nor
hurts (measured with and without it); at an 8.3 ms tick the resulting one-tick errors are hard to see.

### Picture in Picture

`NitsKit/PictureInPictureController` drives the public `AVPictureInPictureController` with a
`ContentSource(sampleBufferDisplayLayer:)` over `engine.displayLayer`; the engine only exposes
`isPictureInPictureActive` and `pictureInPictureLayerGeometry`, so embedding hosts can bring their
own PiP. The controller is public for hosts with their own window: it follows the engine through
observation (the engine's callbacks have one slot each, which the host uses), so a host only
toggles it and moves its window aside and back (`onActiveChanged`, `onRestoreUserInterface`). The
player window's behaviour around PiP (the settings in `AppSettings`: hiding the window, pausing,
entering PiP on minimize, and the workarounds for restoring from the Dock) is
`PictureInPictureWindowCoordinator`'s, which owns the controller and follows the events of the presentation's window
(`PlayerPresentation.window`) itself. The private `PIP.framework` (IINA, VLC) was rejected: it would show any view (Metal
included), but a broken private API means no PiP at all, while AVKit's bugs below are cosmetic.

- **Render mode and pacing.** PiP only sees the display layer, so `.metalToneMap` falls back to
  `.system` while it is active. The window is usually ordered out, and a view-based
  `CADisplayLink` stops with it, so the link follows the screen until PiP ends.
- **Clock.** The layer's timebase is the host clock at rate 1.0 and is never paused, and PiP reads
  the position from it. `PictureInPicturePlaybackSnapshot` maps playback onto it: the time range
  starts at `hostNow - position` and, at other rates, is divided by the rate (wall-clock seconds,
  so progress and remaining time stay right; elapsed labels show wall-clock time). PiP is told to
  re-read its state on pause/resume, rate or duration changes and position jumps.
- **AVKit layout bugs (macOS only; developer forums thread 821582).** PiP shows the display layer
  1:1 inside an in-process panel and never scales it; its own view keeps the panel's start size,
  and an opaque, empty `…CALayerHostView` covers the video once the panel grows past a fixed
  offset. The display layer therefore takes the panel's content size
  (`.pipWindow(size)`), and the AVKit pieces are repaired only when found broken, so a fixed AVKit
  makes this a no-op. AVKit's "playing in picture in picture" indicator is a sublayer of the
  display layer, sized to it; `NativeVideoHostView` stretches it over the whole view.
- **Hand-back.** AVKit animates the panel onto the display layer's frame, at the video's aspect
  ratio. Right before that the layer takes the video's aspect-fit rect (`.videoRect`), so the
  panel lands on the picture without a band (a full-view layer on a 16:10 fullscreen screen left
  one); a minimized window is first restored from the Dock. The layer fills the view again once
  PiP stops; the picture does not move.
- **Known limitation.** On the first PiP after launch AVKit creates the panel late and animates it
  by transform, so the first frames of that animation show the layer unscaled. Finding the panel
  earlier (polling the window list) was worse: resizing the layer mid-transform shows a double
  image.
- **Not supported on macOS:** `canStartPictureInPictureAutomaticallyFromInline` and the video-call
  controller. Automatic PiP is limited to an opt-in "enter PiP when minimizing"; switching apps
  never triggers it, since macOS windows stay visible.

### Video geometry (aspect ratio, crop, zoom)

`PlayerEngine.videoGeometry` (`VideoGeometrySettings`) holds the aspect override, crop, scaling mode,
zoom and pan. It is presentation only: nothing in decoding, `FrameQueue`, pacing or the clock reads
it. `VideoGeometry.layout` is the single place that turns it, the view size, the coded size and the
SAR into rects (`VideoLayout`): the whole frame's rect, the cropped picture's rect, its visible part
clipped to the view, and the normalized part of the frame shown there. The host view, the subtitle
overlay, the timeline preview and PiP's hand-back rect all take their geometry from it, so they
can't drift apart.

- **Display layer.** It sits in a clip layer (`VideoLayers`, inside `NativeVideoHostView`). With the default
  settings the layer covers the view with `.resizeAspect` and nothing clips, the layout before
  geometry existed. Otherwise the clip layer takes the visible rect with `masksToBounds` and the
  display layer the whole frame's rect with `.resize`. Crop, stretch and zoom are layer geometry,
  so the buffers and the selector-based enqueue path stay as they are.
- **Metal.** The drawable covers only the visible rect, so a zoomed picture never costs more than
  the view, and the vertex shader maps texture coordinates through `MetalVideoRenderer.sourceRect`
  (vertex buffer 0). The fragment shader and `ToneMapUniforms` don't change; CAS samples
  neighbouring texels as before.
- **PiP** mirrors the display layer itself, not its clipped superlayer, so while it is active the
  host view lays the layer out with the default settings and gives the window's geometry back when
  it ends.
- **Pan** is stored per axis in `-1...1` of how far the picture overhangs the view, not in points,
  so it can't move the picture off the view and survives a resize. While the picture overhangs, a
  drag pans instead of moving the window: `ContentView` turns its `WindowDragGesture` off, and
  `NativeVideoHostView.mouseDownCanMoveWindow` is `false` for a host that moves its window by the
  background around the bare view.
- **Persistence.** Aspect override and crop describe the file and go to `PlaybackHistoryStore`
  (`PlaybackPreferences.noGeometryOverride` records "none", since `nil` keeps the saved value);
  scaling is a session choice with a default in Settings; zoom and pan reset on load.

### Subtitles

Subtitles never touch the video pipeline: they are drawn by `SubtitleOverlayView` above the video, and a host that
draws its own gets the same data from `onCuesChanged`. `SubtitleController` (`engine.subtitles`) owns all of it: the
tracks and selection, the delay, the style, every read and the libass renderer. The engine calls it on load
(`mediaDidLoad`), as time moves (`timeDidChange`: the time tick, a seek's preview and landing, a frame step) and when
media goes (`reset`, from `resetMediaState`); the controller reads the engine through `SubtitleHost`. For ASS, each cue's `rawPayload` is a `Dialogue:` line
in one field order (`AssScript.eventFormat`) whether the track is a stream or a file, and `assHeader` (the
script without its events, ending in that `Format:`) plus those lines make a script libass in the host draws as the
player does; `assFonts` are the media's attached fonts.

- **Three kinds of track** (`SubtitleTrack.format`), all held in a `SubtitleDocument` that
  `updateShown(at:)` looks up each time tick (20 Hz) with the track's own subtitle delay applied:
  - `.text` (SRT, WebVTT, mov_text, plain text; MicroDVD, SubViewer and SAMI files through FFmpeg's decoders,
    `FFmpegTextSubtitles`): `SubtitleCue`s, drawn by SwiftUI in the user's subtitle style.
  - `.bitmap` (PGS, VobSub, DVB): `BitmapSubtitleDecoder` (`avcodec_decode_subtitle2`) makes `SubtitleImageCue`s that
    keep palette indices, not pixels; a set ends at its duration, or, as PGS gives none, at the set that clears or replaces it, however late (5 s for the last).
    The overlay fits the cue's canvas over the whole decoded frame (`imageFrames`), whole and with equal scale on both
    axes when its proportions differ from the frame's (a 16:9 PGS on a rip with the bars cut off). A crop or zoom in
    the player scales the regions with the picture; those left off the visible part are moved inside it, each half
    of the frame as a block so lines keep their spacing. libass frames (`placement == .visiblePicture`) cover the
    visible picture instead, as they are drawn for it.
  - `.ass`: the plain-text `cues` (hosts, VoiceOver, the "plain text" setting) plus an `AssScript` (stream header,
    events, attached fonts, or the whole file) for libass.
- **libass** (`AssSubtitleRenderer`, ISC) draws at the pixel size of the visible picture, which the view reports as
  `renderSize`; the controller renders off the main thread, one render at a time, the latest requested time
  last. Every libass call of every renderer runs on one serial queue (`AssSubtitleRenderer.queue`), and only there
  (`dispatchPrecondition`): callers await it through `perform`, never holding a thread of Swift's pool. Core Text asks
  `fontd` for fonts with a synchronous XPC call that has no timeout. While the controller's calls are under way
  (`libassCallsInFlight`), one running past `libassStallTimeout` (5 s) counts as stuck (`watchLibass`; another's long
  call, with none of the controller's waiting, is not its business): the media's ASS tracks show their text cues from
  then on, as anything later put on the queue would wait behind it; the next media tries libass again. Fonts are set
  once per renderer: `ass_set_fonts` drops every font found so far, and libass takes fonts added later at the next
  render. A renderer is released on the queue asynchronously, so the main thread never waits for
  it. Tests reach libass through `LibassRenderer`, which gives up after 20 s with an issue. The result is a
  premultiplied BGRA picture per group of images near each other (a sign at the top and the
  dialogue at the bottom are two, not one the size of the frame), shown through the same image path as bitmap cues,
  without the fade the text gets. The
  controller keeps `isDrawingAuthored` so the overlay doesn't draw the text cues again. Fonts come from Core
  Text (no Fontconfig), plus the attachments of the container. The pixel aspect passed is the one the video is shown
  with (its SAR, or what a forced aspect ratio makes of it; not a crop): script coordinates are in the video's own
  pixels, the frame in square ones. Renders follow the 20 Hz time tick, and while one changes the picture (an
  animation) the next comes a video frame later, from the synchronizer clock. `assStyleOverride` lays the user's
  subtitle style over dialogue through libass' selective override (lines without positioning; signs keep theirs). Core
  Text doesn't list the system font's rounded, serif and monospaced designs, so their files are added to libass
  (`StyleOverride.libassFont`, from the one list of designs `SubtitleSystemFont`; SF Pro itself is found as
  "System Font"). `scale` and `position` reach libass as its
  font scale (dialogue only, `ASS_OVERRIDE_BIT_SELECTIVE_FONT_SCALE`) and line position; the overlay applies them to
  text (position) and picture subtitles (both) itself. The frame is the visible part of the picture
  (after crop and zoom), so a script's whole play resolution is stretched over what is visible: dialogue stays on
  screen, but typeset signs no longer line up with the picture once it is zoomed or cropped. That is deliberate, the
  same rule as for text (subtitles stay inside the visible picture); drawing on the whole picture and clipping, as mpv
  does, would need a frame as large as the zoomed picture.
- **Embedded tracks** come from the packets playback reads, for every source, as in mpv and VLC
  (`LiveSubtitleTracker.processPacket`, `liveSubtitleVersion`): never from a read of the whole file, which for Matroska
  means every byte of it (matroskadec ignores `AVDISCARD_ALL` and reads every block), minutes on a network volume. That
  misses what lies before where playback reads from: the cue on screen when a track is chosen or a seek lands, and,
  for a track chosen mid-play, everything playback read ahead before. A second demuxer reads that window
  (`MediaDemuxer.subtitleWindow`: from 10 s before the time up to where playback reads from, to the end if it read
  there already; `EmbeddedSubtitleReader.readSubtitles`), as mpv's refresh seek and Matroska subtitle preroll do,
  and the result joins the lists (`mergeLiveSubtitles`) unless they cover it already (spans read since the track was
  chosen, restarted at each seek and raised to where it landed, and windows merged). It is read when a track is
  chosen, a load with a start time or a seek has landed (once, not per scrub step), and the track's subtitle delay changes.
  A negative delay can show the track ahead of everything playback has read: the time tick then reads ahead, up to
  10 s past the track's time, again once half of that is used (`windowLookahead`); a failed read isn't retried per
  tick.
  PGS sets carry the stretch of reading they came from (`readSpan`, a new one per seek): a set only ends a set of the
  same stretch, as a seek may have skipped the packet that really ended it. A window joins the stretch being read;
  its sets merge before the ends playback read in it are applied again (`merge(window:span:replaying:)`), so a clear
  read by playback before the window arrived still ends its set. A picture stream that isn't cover art (or else
  sound) tells how far the read has come, by decode time, 0.5 s past the window's end. Window reads run at
  `.utility`, below playback's own reads of the same file, and a failed one is logged. A network source gets a window
  read only where the file's index lists the track's packets, up to `networkWindowByteLimit` from the first: a whole
  window reads every stream for seconds, against playback refilling after a seek. A read past the limit gives nothing,
  and the window stays unread.
  The packets of every subtitle stream are kept as playback reads them (`SubtitlePacketStash`, by stretch of reading;
  picture streams share 64 MB): a track chosen later decodes them in the background first (`mergeStashed`), network
  sources included, and the window is what they leave out (`subtitleWindow` starts past what is covered, and ends
  before what is covered up to its end). The file's own index (Matroska Cues, an MP4 sample table) tells where a
  track's packets are: read once per media by a demuxer that discards every stream (`EmbeddedSubtitleReader.readIndex`),
  as FFmpeg adds the blocks it reads, its probing's too, to the playback demuxer's. A window it lists none in is merged
  empty, unread, and a read starts at the first it lists. MPEG-TS and the generic seek index what their seeks read, so
  only Matroska and MP4 count. The merge of the stash is a task of its own, never cancelled, that window reads wait for.
- **Closed captions** (CEA-608): ATSC `cc_data` in H.264 / HEVC prefix SEI or MPEG-2 picture user data
  (`ClosedCaptions`) is no stream of the container, and as VideoToolbox decodes the pictures FFmpeg's decoder never
  sees it: the bytes are read from the video packets, up to the first slice (unit lengths from `avcC` / `hvcC`). The
  first pictures read while opening tell which fields carry captions; each becomes a `.text` track of the video stream
  (CC1, CC3 for field 2 with more than null padding; `closedCaptionField`, `captionsInVideo`: a stream number never
  selects them, and the video's packets don't go to the subtitle path). An MP4 `c608` track is a subtitle stream
  FFmpeg lists, decoded the same way. FFmpeg's `cc_dec` decodes them in its real-time mode, as mpv does
  (`ClosedCaptionDecoder`): every change of the screen is a snapshot shown until the next, timed by its picture's PTS,
  its text drawn in the user's style, at the top when every row is in the upper half. Roll-up and paint-on change the
  screen with every two characters; `cc_dec`'s throttle for them counts from the decoder's start, so it is off and
  only the last change in each 200 ms step of the timeline is kept, the same for every decoder of the stream. An MP4
  caption track has packets only where it has pairs, so a step's screen comes out once the packet's duration passes
  the step, not with the next packet. Pictures come in decode order, so their captions wait until no picture decoded
  later can be shown before them (a PTS below the next packet's DTS, or more pictures behind than the stream reorders;
  Matroska has no DTS). Playback hands the decoder only the pictures it decodes (`processVideoPacket`): the screens
  build on each other. A decoder (`cc_dec` starts in roll-up) shows nothing until a command sets the mode (resume
  caption loading, roll-up, resume direct captioning, carriage return) and starts over then: one started while a
  pop-on caption loads would write it onto the screen. A screen ends the cue before it. A step listed already keeps a
  screen read through it over a provisional one (read up to a seek or a window's end, `isProvisional`), else the
  fuller one (rows, then characters), as a decoder started after a seek or for a window read lacks the rows rolled up
  before. Window reads read the video stream itself for them. CEA-708 has no FFmpeg decoder; its services are left out
  (the 608 bytes broadcasters send beside them are read).
- **External files**: `.srt` / `.vtt` / `.ass` / `.ssa` are parsed whole; `.sup` / `.idx` are read whole when the track
  is selected (`extractEmbeddedSubtitles`). Background reads (`loads`, `windowRead`) are cancelled through
  their `FFmpegInterrupt`, blocking I/O included, once their track is no longer selected or the media stops. `stop()`
  and every load reset the subtitle state (`SubtitleController.reset`), so hosts get `[]`.
- **Network files** (`MediaLoadRequest.SubtitleFile`: a host's, a resolved page's such as yt-dlp's, or a URL added
  with `addExternal`) are listed on load with the title, language and flags they come with, and downloaded only when
  their track is selected (`RemoteSubtitle`, off the main actor): with their own headers, else the request's; one added
  by hand gets none, as it may be on another host. A download is tried again once only for a network error or a 5xx,
  stops past 20 MB, and a body with no cue (an error page answered with 200) is no document. SRT, WebVTT and ASS are
  parsed here, MicroDVD, SubViewer and SAMI by FFmpeg (`FFmpegTextSubtitles.read(data:of:)`), also for a URL whose
  extension doesn't tell, when the text isn't SRT; bitmap files over the network aren't listed. The documents
  downloaded are kept by URL past the load's reset (`remoteDocumentCache`), so switching a page's video format shows
  the track again without a download; `stop()` drops them.
- **Second track** (`SecondarySubtitles`, held by `SubtitleController`): a track shown at the top as plain text with
  the selected one at the bottom (`textCues` normalizes the selected cues' alignment while it is on, and libass is off
  for an ASS main track, which places its dialogue itself). Unlike the selected track it is read whole in the
  background when chosen (`documentReader(for:)`; an embedded one over the network is refused, as it means every
  byte of the media), and given up if the read fails. Text only, never pictures or closed captions. Its cue ids are
  negated so the overlay tells the two tracks' cues apart; `onCuesChanged` still reports the selected track only.
- **Per-track state**: the delay, the text encoding and the second track are saved for the file by
  `SubtitleTrack.persistenceKey` (the stream, the file's path and stream, or a network file's language, title and kind;
  `SubtitleController.key(of:)` tells identical ones apart by order), as ids don't hold between loads. An encoding is
  the file's own choice (`setEncoding(_:ofTrack:)`), over the default of Settings (`setDefaultEncoding`); files read
  before the load is applied get it through `MediaSubtitleFiles.Lookup.fileEncodings`. Reads in an encoding since
  replaced are dropped (`readGenerations`).
- **Track flags**: forced and SDH come from the stream's disposition, or from its title; an external file's from its
  name, or what its request says. Auto-generated captions (`isAutoGenerated`: yt-dlp's `automatic_captions`, without
  machine translations) rank after written tracks of the same language, and only their WebVTT has its roll-up
  collapsed (`parseWebVTT(collapsingRollUp:)`: YouTube's speech recognition repeats the previous cue's last line at
  the top of the next, through 10 ms cues that hold it alone). `TrackAutoSelection` picks a local file as a file put
  there to be shown (`isSidecar`), a network one as one of the media's streams. History saves a local file by path and
  stream, which tells apart the languages of a VobSub index, and a network one by language, title and kind
  (`ListedSubtitle`), as its URL may expire (a signed one) and its track id follows the page's order: the track of the
  same title, else the first of the language and kind; one with no language only by its title.
- **Dependencies**: libass, FreeType, HarfBuzz, FriBidi and libunibreak are built by `scripts/build_dependencies.sh`
  with FFmpeg and ship as dylibs; `CLibass` is the system library target.

## Metal tone-mapper (`HDRToneMapping.metal`)

- **Input** — biplanar YCbCr: `r16Unorm` luma + `rg16Unorm` chroma for 10-bit (VideoToolbox
  MSB-aligns P010, so range limits are expressed on the 16-bit scale, e.g. `4096/65535`,
  `56064/65535`), and an 8-bit path. Full/video range comes from the format description.
- **Colour** — Y'CbCr is decoded by the stream's matrix and its linear RGB converted by its primaries, both as uniforms
  `ShaderColorimetry` computes on the CPU (`yCbCrToRGB` from Kr / Kb; `sourceToBT2020`, `sourceToDisplayP3` from the
  primaries' chromaticities at D65). The transfer alone decides HDR or SDR: PQ and HLG go through the curve, anything
  else is drawn as SDR without it. SDR's primaries inside P3 (BT.709, BT.601, P3) convert by one matrix; BT.2020 SDR
  goes through the same gamut fit as HDR. Dolby Vision Profile 5 decodes by the RPU (IPT → LMS → BT.2020) instead.
- **Pipeline** — PQ (ST 2084) inverse EOTF → linear nits → BT.2020 (`sourceToBT2020`; HLG converts before its OOTF,
  whose luminance takes BT.2020's coefficients) → BT.2390 black level lift
  (`liftBlackLevel`) → BT.2390 EETF compressed to `targetNits` → BT.2020 → Display P3 (D65), fit at constant Oklab
  lightness and hue (`fitToDisplayP3`, `DisplayGamutFit.metal`, ToneLab's `oklab_gamut_fit`: clipping each channel
  turned a sunset's orange outside P3 towards yellow, up to ~17° with mpv's curve) → sRGB encoding, the layer's
  transfer: macOS decodes it and maps it to the display, so the
  luminance the curve gives is the one shown. (A pure gamma 2.2 encoding read as sRGB lifted the shadows
  by up to 8× at 0.02 % of white, which hid a white and a black level that were both off.)
- **Tone curve** (`mpvBT2390`, `BT2390ToneMapping.metal`, LGPL) — mpv's BT.2390 EETF on max(RGB), with its
  desaturation of bright colours: a saturated colour keeps its saturation and is darkened for it. A curve on luminance
  (a blend of Y and a smooth max(RGB), with its own gamut compression) and libplacebo's on cone LMS were tried against
  the XDR stills and dropped. Both matched mpv's below the knee; in highlights the luminance curve let saturated colours
  keep their brightness and wash out towards white (a sun's glow, 0.67–0.78 of XDR's Oklab C/L on sunsets against mpv's
  ~0.88, mean ΔE 7.59 against 7.50), and libplacebo's left bright areas darker than XDR (0.77 of its luminance just under
  SDR white, against ~0.81). The hue shift that once argued against mpv's curve on sunsets came from clipping each
  channel to P3, which the Oklab fit after it replaced.
- **Reference white** (`targetNits`, `ToneMapController`) — set by the title's static peak and the frame's average
  brightness (`measuredTargetNits`): max(100 + 17 ln(peak / 451), 80 + 65 (1 − e^(−avg / 12))), ~100 to ~150 nits. The
  average is measured on the frame itself (`FrameLuminanceMeter`: the PQ mean of max(RGB), as Dolby Vision's L1
  average, on a 64×36 grid on the CPU, so the frame drawn gets its own white with no GPU readback delay), smoothed
  between frames but for scene refreshes and cuts (a jump of more than 3 % PQ). Fitted for the least ΔE_ITP against
  the XDR presentation of 45 scenes of four titles (stills of the screen, ⌘S under `.system`, both relative to SDR
  white): the presentation sets a title's white by its MaxCLL (a dark scene's ~100 nits at MaxCLL 451, ~115 at ~1000,
  ~150 at 8154) and raises it for bright scenes; the scene's peak doesn't predict it (L1 max said 300 nits for a scene
  whose frame peaked at 123 and wanted ~110), and L1's own average is static in some Dolby Vision 8.1 encodes, so the
  frame is measured for every HDR source. Mean ΔE 9.6, against 9.3 for each scene's best white. Never below 100 nits,
  the user's scale (`targetNitsScale`) included. Before a frame is measured, and for SDR, the static white (`referenceWhiteNits`,
  `adaptiveTargetNits`) and the scene's peak set it. Known limit: the average takes the whole frame, letterbox bars
  included, so a letterboxed film gets a lower white (a brighter picture) than the same film without bars. The fit can't
  settle it: its one letterboxed title (2.39:1 in 16:9) has a static L1, and XDR keeps its white at ~100 nits in every
  scene. With its bars counted, the average's term stays under its title's (100) and the rule gives that 100 by
  accident; leaving black out (libplacebo's `black_cutoff`, or only the bars) lifts the average term over it, the white
  to 110–137 and its mean ΔE from 3.9 to 7.9. Checked out of sample on a second letterboxed title (23 XDR stills, also
  a static L1 avg): bars left out, mean ΔE 8.7 → 12.3. So the whole frame stays, but both titles have a static L1
  average, where XDR keeps the white near the title's; letterboxed titles with a dynamic L1, and HDR10 ones, are
  untested.
- **Local contrast** (`ContrastRecovery`, `applyContrastRecovery`) — BT.2390's shoulder ends with slope 0, so the
  brightest part of a frame (a hazy sky, a lit shirt) loses its texture: the far ridges of a desert at 250–340 nits
  landed within a few percent of white. The curve maps a low-pass of the PQ intensity, and half of the detail above
  it is added back unmapped (base / detail decomposition, as libplacebo's `contrast_recovery`). The low-pass is a
  guided filter of the intensity by itself, which keeps edges: a Gaussian left bright halos around mountains against
  the sky. Its coefficients are computed on the GPU at a quarter of the frame's size before the frame is drawn
  (statistics, MPS box filters, radius 1/60 of the width) and applied per pixel at full resolution. The low-pass is
  mapped in the pixel's own colour, not as a grey: the curve, on max(RGB), compresses a saturated colour more than a
  grey of its luminance, so a grey base came out brighter than the pixel and lifted whole hazy areas (the far ridges
  washed out) instead of adding their detail. Brightening stops where the brightest channel reaches white, so the colour keeps its hue and
  saturation: clipped per channel, a sun's red stopped while green and blue rose, and it went yellow-white. Changing the
  curve's shape instead (a lower knee, a slope at the peak, headroom above it) only moved the contrast from one part
  of the highlights to another and moved the picture away from XDR. Against the XDR stills: mean ΔE_ITP 7.73 → 7.50,
  fine detail in highlights 65 % → 73 % of the XDR picture's. Stills (⌘S) compute it for their own frame. The
  strength is the user's (`ToneMapController.localContrast`, Settings / Quick Settings / `--local-contrast`, default
  the fitted 0.5); 0 skips the GPU passes.
- **Scene luminance** — the demuxer reads each HEVC and AV1 packet's dynamic metadata into `FrameHDRMetadata`, which
  rides the sample buffer (`FrameHDRMetadataBox`) through the decoders and `FrameQueue` to
  `ToneMapController.applyFrame`: the Dolby Vision RPU (NAL unit 62) and HDR10+ (SMPTE ST 2094-40: a T.35 message, in
  an HEVC prefix SEI or an AV1 metadata OBU, decoded by FFmpeg's `av_dynamic_hdr_plus_from_t35`, `HDR10PlusParser`). Both give the scene's peak, which the curve maps from instead
  of the whole title's MaxCLL, so a scene's highlights aren't compressed for a peak it doesn't have. L1 is smoothed
  between frames but for a scene refresh; HDR10+ holds per scene and changes at cuts, so it is taken as is. The curve's
  peak is never below the frame's own, as `FrameLuminanceMeter` measures it with the average (its brightest sample,
  smoothed with the average): L1 max is under-reported in some Dolby Vision encodes (Apple's Profile 5 demo changes it
  every six frames inside a shot, 316 nits for a frame whose sky reaches 630), and everything above the curve's peak
  is white. libplacebo does the same (`scene_max` raises `input_max`). Neutral against the XDR stills (mean ΔE 7.50
  either way): where L1 is honest the grid's brightest sample rarely exceeds it.
- **Thumbnails** (`ThumbnailToneMapper`) are tone-mapped on the CPU the same way: each keyframe's packet metadata
  (`FrameHDRMetadata`) gives the scene's peak and white (`ToneMapController.sceneTargetNits`), the BT.2390 black lift
  and sRGB encoding follow, a Profile 5 frame is composed with its RPU's curves and matrices
  (`DolbyVisionPixelReshaping`, the shader's formulas), and a shoulder of their own brings the scene's peak to white
  in place of BT.2390's knee.
- **Black level** — the BT.2390 lift towards a display black of 0.06 % of white (`displayBlackToWhite`): a dark
  scene's shadows sit above it as on XDR, which a pure power curve crushes. mpv does the same with
  `--target-contrast` (1000:1 for SDR by default). The lift goes on each channel, which takes chroma from dark colours
  as the XDR presentation does; a lift on luminance that kept the chromaticity left the shadows 1.2 to 1.7× more
  saturated than XDR stills of the same frames. Thumbnails lift the same way.
- **Sharpening** — AMD FidelityFX CAS: `peak = -1 / mix(8, 5, strength); weight = amplitude * peak`,
  which stays finite at `strength = 1`.
- **Output** — `.bgr10a2Unorm` in Display P3; 8-bit output bands visibly in skies and shadows.
- Source peak (MaxCLL / mastering luminance from side data or SEI) feeds
  `uniforms.sourcePeakNits`. MaxCLL wins in whichever order the two come; the mastering display only fills in a peak
  the stream has not given (`hasStaticPeak`). SEI messages are read from the NAL unit's RBSP: H.265 counts their size
  without emulation prevention bytes, which a mastering display's minimum luminance (00 00 00 xx) needs.

## Audio

A single `AVSampleBufferRenderSynchronizer` is the master clock; `AVSampleBufferAudioRenderer` is
attached to it. `FFAudioDecoder` resamples via `swr_convert` using `extended_data` (`data` only has
8 plane pointers) and re-creates its `SwrContext` whenever sample format, rate or channel layout
changes mid-stream (e.g. 5.1 → stereo after a track switch).

### Video formats of a page

A resolved page (yt-dlp) may offer its pictures as files of their own (`ResolvedMedia.videoFormats`, the progressive
HTTP(S) formats of the kind `-f` chose, the best bitrate per size, frame rate and codec). Unlike an HLS variant, a
format is another input, not other streams of the one open, so switching (`PlayerEngine.selectVideoFormat`) loads the
media again: `resolvedSource` keeps the page as resolved and the request that asked, and the load reruns from them
(`loadAsyncKeepingHostState(preResolved:)`, the resolver not asked again: its answer is slow, the URLs live hours),
at `rereadPosition`, paused if it was, with the audio and subtitle tracks the viewer chose (the subtitles' documents
downloaded already are reused, `remoteDocumentCache`). The audio files open again with it,
so playback stops for the time they and the picture take to open. There is no automatic choice: the network is not
the bottleneck of progressive files read in chunks, and "default" is what yt-dlp chose.

### Audio from another input

An audio track can come from a file of its own (a dub next to the video; a host's or a resolved page's separate audio,
`MediaLoadRequest.audioFiles`, opened with the media, read with its own headers or else the request's, and listed with
the title and language the request gives). A network one that doesn't open is tried twice more; one that still
doesn't is left out, unless it is the media's own sound (`isRequired`, a page's audio apart from a picture without
any), which fails the load rather than play it silent. `PlaybackInputs` holds the media's demuxer (`main`: picture,
subtitles, variants) and a demuxer per added file, opened `audioOnly`, and lists the tracks of all of them (a file's
from `firstExternalTrackId` on). The selected track's demuxer is the `audioSource` audio feeding reads; while a file's
plays, the media's demuxer has none selected (`selectAudioTrack(trackId: nil)`) and drops its own audio as it reads. Each demuxer keeps its own locks and
read-ahead thread and none is taken while another's is held, so a second input adds no lock order; a file starts
reading ahead on its first selection and reads nothing while none of its tracks is selected.

- **Declared files**: a file that holds one stream the host knows (`AudioFile.declaredStream`, which yt-dlp's
  formats give for each language of a dubbed video) isn't opened with the media: `declareExternalAudio` lists its track
  from the declaration and the demuxer is `nil` until the track is selected. The engine opens it then
  (`PlaybackInputs.openExternalAudio`, with the headers and request size declared) and switches when it is open,
  meanwhile the track playing stays heard (`awaitedAudioTrackId` drops the switch if another track is chosen). The track
  to start with is decided before the media is applied (`unopenedFileToStartWith`, the same choice as
  `selectAudioTrackOnLoad`), and its file opened first. A file that is `isRequired` is opened with the media regardless.
- **Seeks** position the file's input on `seekQueue` after the seek preview: where the picture landed (a keyframe seek
  lands seconds off the target), minus the audio delay. Interleaved in one file, audio is read from the keyframe on and
  trimmed (`setTargetAudioPts`); a separate input would have skipped what lies before the target.
- **Ends** are each stream's own (`isVideoEOF`, `isAudioEOF`): a file shorter than the picture ends while it plays on.
- **Buffering** triggers on either input running out (see "Stalls and buffering"), since one running dry no longer
  drains the other.
- **Files** come next to the media, named as it (`SidecarAudio`, the matching subtitle files use, `SidecarFiles`:
  `Movie.uk.mka` next to `Movie.mkv`; audio extensions only, as a picture container named as the media is another
  cut of it; only for media with a picture: next to `song.flac`, `song.mp3` is another copy), or by hand
  (`loadExternalAudio`). Those next to it and the one the history saved are opened with the media, side by side and
  off the main actor for a background load, before its tracks are chosen, so a request, the history and
  `TrackAutoSelection` choose among all of them (on a tie the media's own wins: it comes first, and a file's default
  flag is dropped). A file that can't be opened leaves the media playing without it. A track is named after its
  stream's title or else its file ("Movie.uk (External)") and takes the language its name tags when the stream has
  none. The history saves a local file's track by path and stream (`PlaybackRecord.externalAudio`); a URL (a host's,
  maybe signed) is never saved. A file opened while playing has an interrupt of its own that `cancel()` aborts.
