# Changelog

All notable changes to this project will be documented in this file.

The format is based on [Keep a Changelog](https://keepachangelog.com/en/1.0.0/),
and this project adheres to [Semantic Versioning](https://semver.org/spec/v2.0.0.html).

## [1.2.0] - 2026-12-22

### Changed
- Update TPStreams Android Player from 1.2.22 to **1.3.1**:
  - Support playback, offline downloads, and download resume for Manifest Shield–protected DASH streams, with automatic fallback when Manifest Shield is not enabled.
  - Restore normal playback pause and resume when switching apps after a failed fullscreen transition.
  - Keep Media3 exception names readable in error reports from minified apps.
  - Fix entering fullscreen when rotating to landscape using Android's rotation button while auto-rotate is off.
  - Restore the download quality picker when no resolution is specified.

## [1.1.32] - 2026-11-23

### Changed
- Update TPStreams Android Player from 1.2.21 to **1.2.22**:
  - Surface Widevine CDM initialization failures in the player error overlay.
  - Resume DRM playback after the host app refreshes an expired access token.
  
## [1.1.31] - 2026-11-13

### Changed
- Update TPStreams iOS Player SDK from 1.2.43 to **1.2.48**:
  - Fix offline playback becoming stuck in an endless buffering state after an expired license is renewed while the video is open.
  - Fix fullscreen landscape orientation when host app restricts orientation to portrait (e.g., Flutter or portrait-only apps) by presenting a dedicated `TPStreamFullScreenViewController` (#185).
- Update TPStreams Android Player from 1.2.20 to **1.2.21**:
  - Improve offline playback reliability by renewing DRM licenses when they are close to expiry or renewal fails.
  - Respect the configured rental duration for offline DRM downloads and license renewals.

## [1.1.30] - 2026-11-03

### Changed
- Update TPStreams Android Player from 1.2.17 to **1.2.20**:
  - Add TPStreams playback analytics for native Android players, including visitor and session identity, playback duration tracking, heartbeat updates, and lifecycle-triggered reporting.
  - Add pinch-to-zoom (up to 8x) and panning gestures to `TPStreamsPlayerView` with double-tap zoom toggle and synchronized subtitle positioning.
  - Add double-tap seeking (forward and rewind) to `TPStreamsPlayerView` with animated seek indicators, cumulative tap seeking, and customizable seek intervals via `isDoubleTapToSeekEnabled` and `doubleTapSeekIncrementMs`.
  - Prevent player release timeout errors (`ERROR_CODE_TIMEOUT`) and resource stalls during player teardown.

## [1.1.29] - 2026-10-13

### Changed
- Update TPStreams Android Player from 1.2.16 to **1.2.17**:
  - Prevent `ForegroundServiceDidNotStartInTimeException` crashes during video downloads by ensuring the download controller is initialized prior to dispatching foreground service requests.

## [1.1.28] - 2026-10-08

### Changed
- Update TPStreams Android Player from 1.2.15 to **1.2.16**:
  - Fix fullscreen transition and orientation handling issues.
  - Support multiple listeners on `TPStreamsPlayer`.

## [1.1.27] - 2026-09-15

### Changed
- Update TPStreams Android Player from 1.2.14 to **1.2.15**:
  - Prevent default captions from overriding user-selected caption tracks: apply default captions only once at startup and preserve the user's selection (including Off) when caption tracks update (#142).

## [1.1.26] - 2026-09-15

### Added

- `onSubtitleStateChanged` prop — callback invoked when subtitle state changes (subtitles toggled ON/OFF or active subtitle language changed), returning `(enabled: boolean, language?: string)`.

### Changed
- Update TPStreams iOS Player SDK from 1.2.40 to **1.2.43**.
- Update TPStreams Android Player from 1.2.12 to **1.2.14**.

## [1.1.25] - 2026-09-08

### Changed
- Update TPStreams Android Player from 1.2.8 to **1.2.12**:
  - Fix offline DRM license restoration by preventing Widevine L3 fallback on downloaded assets.

## [1.1.24] - 2026-08-20

### Added
- `userId` prop — enables per-user resume playback. Pass a unique user
  identifier to resume where each user left off.
- `watermarks` prop — render text overlays on the player. Supports position,
  color, size, opacity, and `pingPong` animation.
- Export `WatermarkConfig` type for TypeScript users.
- `TPStreams.initialize()` now accepts an optional config object with
  `allowFallbackToL3` (Android only) for Widevine L1→L3 fallback.

### Changed
- Update iOS SDK from 1.2.36 to **1.2.40** (resume playback, watermarks).
- Update Android SDK from 1.2.6 to **1.2.8** (resume playback, watermarks).

## [1.1.23] - 2026-08-11

### Fixed
- Show the captions menu on iOS by default so captions can be toggled on and off
  consistently with Android; `showDefaultCaptions` now only auto-selects the
  first subtitle track on load.

## [1.1.21] - 2026-08-05

### Added
- Add optional `offlineLicenseExpireTime` to the `startDownload` API, wired through iOS and Android native download modules (#54)

### Changed
- Update TPStreams iOS Player SDK from 1.2.35 to **1.2.36**, which includes:
  - Use a per-player `AVContentKeySession` for offline DRM, ensuring expired licenses are validated on every playback instead of being bypassed by cached content keys from a shared session (#153)
  - Migrate RealmSwift from 10.54.2 to 20.0.4 (#154)
  - Make offline asset deletion thread-safe by carrying only plain asset and content ids across threads, and running encryption-key cleanup on the content key delegate queue (#155)
- Update TPStreamsSDK Android Player from 1.2.4 to **1.2.6**, which includes:
  - Expose `offlineLicenseExpireTime` on `DownloadClient.startDownload` (via **1.2.5**) (#54)
  - Upgrade `androidx.media3` from 1.7.1 to 1.8.1, the last release line that supports minSdk 21 (1.9+ raises the minimum to 23) (#117)
  - Playback fixes: VP9 Widevine playback on some devices, an extended detached-surface workaround for Lenovo/Motorola/realme devices, Bluetooth A/V sync after pause-resume, and several DASH/HLS fixes
  - Adapt download preparation to the updated `DownloadHelper.Callback.onPrepared` callback signature in 1.8.0 (#117)

## [1.1.20] - 2026-07-27

### Changed
- Update TPStreams iOS Player SDK from 1.2.33 to **1.2.35**, which includes:
  - Offline license duration API.
  - Live stream playback fix for Testpress.
  - CocoaPods flags fix.
  - Corrected `setupCompletion` callback timing.
  - Invalid URL error reporting.
- Update TPStreamsSDK Android Player from 1.1.20 to **1.2.4**, which includes:
  - Fix secure decoder crash on MediaTek devices during fullscreen transitions.

### Fixed
- Correct Xcode version in CI workflow.

## [1.1.18] - 2026-06-25

### Changed
- Update TPStreams iOS Player SDK from 1.2.30 to 1.2.33, which includes caption support.
- Update TPStreamsSDK Android Player to **1.2.4**, which includes:
  - Fix secure decoder crash on MediaTek devices during fullscreen transitions.

## [1.1.17] - 2026-06-12

### Changed

* Updated TPStreamsSDK Android Player to **1.1.18**.
  * Graceful handling of live stream pauses by suppressing `PlaylistStuckException`.
  * Configurable seek forward and backward increments.
  * Public API to control auto-fullscreen behavior on device rotation.


## [1.1.16] - 2026-05-14

### Changed
- Update TPStreamsSDK iOS dependency to **1.2.30** for Sentry compatibility improvements.

## [1.1.15] - 2026-05-05
### Changed
- Update TPStreams Android Player to **1.1.16** for improved fullscreen playback stability.

### Fixed
- Prevent fullscreen transition crashes caused by `Detaching surface timed out`.
- Prevent fullscreen reattachment from showing the loading spinner when playback is already ready.

## [1.1.14] - 2026-04-24
### Added
- Add clock drift diagnostics to error reports in SDK (via TPStreams Android Player **1.1.13-beta.2**)

## [1.1.13] - 2026-03-10
### Fixed
- Replace `currentActivity` usage to ensure compatibility with React Native (#52)

## [1.1.12] - 2026-03-10
### Changed
- Update TPStreams Android Player to **1.1.10** to include audio recording protection for DRM-protected videos (#85)

## [1.1.11] - 2026-03-05
### Changed
- Internal release for dependency synchronization

## [1.1.10] - 2026-03-09
### Added
- Expose granular download lifecycle events (via TPStreams Android SDK **1.1.9**) (#51)
- Expose public `startDownload` API in `DownloadClient` (via TPStreams Android SDK **1.1.9**) (#50, #82)
- Add support for event-driven download notifications (#83)

## [1.1.9] - 2026-01-31
### Fixed
- Add consumer ProGuard rules to fix release build crash (#49)

## [1.1.8] - 2026-01-27
### Changed
- Update TPStreams Android Player to **1.1.7** to include automatic retry mechanism for network failures (#79)

## [1.1.7] - 2026-01-13
### Fixed
- Prevent ExoPlayer surface timeout during view lifecycle changes (#48)
- Fix bottom sheet scrolling to prevent content cut-off (via TPStreams Android SDK **1.1.6**) (#78)
### Changed
- Update TPStreams Android Player to **1.1.6** to include modernized bottom sheet styling (#75)

## [1.1.6] - 2026-01-08
### Changed
- Update TPStreams Android Player to **1.1.5** to include:
  - Playlist navigation fixes (#74)
  - Loading UI improvements (#73)

## [1.1.5] - 2025-12-31
### Fixed
- Fix initial video stretching by forcing measurement updates (#47)

## [1.1.4] - 2025-12-16
### Added
- Add support for launching player in fullscreen mode (via TPStreams Android SDK **1.1.4**) (#46, #72)
- Implement live chat component (#45)
- Support for live stream playback (via TPStreams Android SDK **1.1.2**) (#71)
### Changed
- Update TPStreams Android Player to **1.1.3** for live stream UI fixes

## [1.1.3] - 2025-12-05
### Changed
- Update iOSPlayerSDK version to 1.2.15

## [1.1.2] - 2025-12-04
### Fixed
- Add license acquisition status mappings for download in iOS
### Changed
- Update TPStreams Android Player to **1.1.1** to fix external listener preservation for token refresh

## [1.1.1] - 2025-12-01
### Fixed
- Add native loading indicator to player view (iOS)
- Refactor download module initialization from the `playerView` manager

## [1.1.0] - 2025-11-19
### Fixed
- Implement `onError` handler for TPStreams Android SDK error reporting (via SDK **1.1.0**)
- Ensure proper `onAccessTokenExpiry` event emission (#43)
- Sanitize offline license duration with upper bound validation (#44)

## [1.0.8] - 2025-10-31
### Fixed
- Fix iOS build workflow by updating CocoaPods dependencies
- Remove initial playback speed emission in TPStreams Android Player (#42)

## [1.0.7] - 2025-10-07
### Added
- Add support for offline DRM license expiry and renewal (iOS) (#41)

## [1.0.6] - 2025-09-25
### Changed
- Update README (#40)
### Added
- Add support for player event listeners in native (iOS) (#39)

## [1.0.5] - 2025-09-23
### Changed
- Update iOSPlayerSDK to version 1.2.10

## [1.0.4] - 2025-09-22
### Fixed
- Allow flexible metadata types to support complex data structures (#38)
- Trigger download state event when starting progress listener (iOS)

[1.1.32]: https://github.com/testpress/react-native-tpstreams/compare/v1.1.31...v1.1.32
[1.1.31]: https://github.com/testpress/react-native-tpstreams/compare/v1.1.30...v1.1.31
[1.1.30]: https://github.com/testpress/react-native-tpstreams/compare/v1.1.29...v1.1.30
[1.1.29]: https://github.com/testpress/react-native-tpstreams/compare/v1.1.28...v1.1.29
[1.1.28]: https://github.com/testpress/react-native-tpstreams/compare/v1.1.27...v1.1.28
[1.1.27]: https://github.com/testpress/react-native-tpstreams/compare/v1.1.26...v1.1.27
[1.1.26]: https://github.com/testpress/react-native-tpstreams/compare/v1.1.25...v1.1.26
[1.1.25]: https://github.com/testpress/react-native-tpstreams/compare/v1.1.24...v1.1.25
[1.1.24]: https://github.com/testpress/react-native-tpstreams/compare/v1.1.23...v1.1.24
[1.1.23]: https://github.com/testpress/react-native-tpstreams/compare/v1.1.21...v1.1.23
[1.1.21]: https://github.com/testpress/react-native-tpstreams/compare/v1.1.20...v1.1.21
[1.1.20]: https://github.com/testpress/react-native-tpstreams/compare/v1.1.18...v1.1.20
[1.1.18]: https://github.com/testpress/react-native-tpstreams/compare/v1.1.17...v1.1.18
[1.1.17]: https://github.com/testpress/react-native-tpstreams/compare/v1.1.16...v1.1.17
[1.1.16]: https://github.com/testpress/react-native-tpstreams/compare/v1.1.15...v1.1.16
[1.1.15]: https://github.com/testpress/react-native-tpstreams/compare/v1.1.14...v1.1.15
[1.1.14]: https://github.com/testpress/react-native-tpstreams/compare/v1.1.13...v1.1.14
[1.1.13]: https://github.com/testpress/react-native-tpstreams/compare/v1.1.12...v1.1.13
[1.1.12]: https://github.com/testpress/react-native-tpstreams/compare/v1.1.11...v1.1.12
[1.1.11]: https://github.com/testpress/react-native-tpstreams/compare/v1.1.10...v1.1.11
[1.1.10]: https://github.com/testpress/react-native-tpstreams/compare/v1.1.9...v1.1.10
[1.1.9]: https://github.com/testpress/react-native-tpstreams/compare/v1.1.8...v1.1.9
[1.1.8]: https://github.com/testpress/react-native-tpstreams/compare/v1.1.7...v1.1.8
[1.1.7]: https://github.com/testpress/react-native-tpstreams/compare/v1.1.6...v1.1.7
[1.1.6]: https://github.com/testpress/react-native-tpstreams/compare/v1.1.5...v1.1.6
[1.1.5]: https://github.com/testpress/react-native-tpstreams/compare/v1.1.4...v1.1.5
[1.1.4]: https://github.com/testpress/react-native-tpstreams/compare/v1.1.3...v1.1.4
[1.1.3]: https://github.com/testpress/react-native-tpstreams/compare/v1.1.2...v1.1.3
[1.1.2]: https://github.com/testpress/react-native-tpstreams/compare/v1.1.1...v1.1.2
[1.1.1]: https://github.com/testpress/react-native-tpstreams/compare/v1.1.0...v1.1.1
[1.1.0]: https://github.com/testpress/react-native-tpstreams/compare/v1.0.8...v1.1.0
[1.0.8]: https://github.com/testpress/react-native-tpstreams/compare/v1.0.7...v1.0.8
[1.0.7]: https://github.com/testpress/react-native-tpstreams/compare/v1.0.6...v1.0.7
[1.0.6]: https://github.com/testpress/react-native-tpstreams/compare/v1.0.5...v1.0.6
[1.0.5]: https://github.com/testpress/react-native-tpstreams/compare/v1.0.4...v1.0.5
[1.0.4]: https://github.com/testpress/react-native-tpstreams/compare/v1.0.3...v1.0.4
