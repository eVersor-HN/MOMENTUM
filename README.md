# MOMENTUM

Movement tracker for Android and Wear OS. Daily forecast from a model of the own history, live gap tracking, spoken callouts. Offline, no account, no telemetry. MIT.

Version 0.26.0 · Android, Wear OS · MIT · active

## Download

https://github.com/eVersor-HN/MOMENTUM/releases/download/v0.26.0/MOMENTUM-0.26.0.apk

Watch app (optional, install on the watch): https://github.com/eVersor-HN/MOMENTUM/releases/download/v0.26.0/MOMENTUM-0.26.0-wear.apk

1. Download the APK.
2. Verify the hash (see Verify).
3. Allow installation from the browser or file manager if Android asks.
4. Open the app, enrol, choose activity and opponent.

0.26.0 installs as a new app (renamed from GAIT). It does not replace an existing GAIT install and starts without history.

## Verify

```
MOMENTUM-0.26.0.apk
9df4a3d2806cf07f816a338398ce3d51c0b2dc79416bf3767c8c6f5a9ef36d4f

MOMENTUM-0.26.0-wear.apk
d5b81166da1322715d702d3b55388b2281293fbc1b960db7ed34ae446e05b59c
```

```
Windows: Get-FileHash .\MOMENTUM-0.26.0.apk -Algorithm SHA256
Linux:   sha256sum MOMENTUM-0.26.0.apk
macOS:   shasum -a 256 MOMENTUM-0.26.0.apk
```

The hash must match. Reference: release notes and SHA256SUMS.txt.

## Features

### Opponent
- A model of the user, built from the own session history, forecasts each session and stakes points on the forecast.
- Two opponents: a rival model, or a horde that closes in from behind.
- The rival trains on skipped days and shares those sessions live.
- Doubling the stake of a round is possible.
- The opponent communicates only through forecast, score and distance; no scripted messages.
- Intensity adjustable, including off. At the highest level the tone is openly demeaning.

### Division
- About 1000 simulated assets with own working patterns (day, night, rotating shifts, part-time, studies, retirement), ranked daily.
- Every quarter the bottom of the division is cut; a cut ends the enrolment.
- Several enrolments side by side, each with own activity, opponent, standing and settings.

### Sessions
- 25 activities on foot, on wheels, on water, on snow and on gym machines, adaptive ones included.
- Outdoor sessions verified by GPS; indoor sessions timed with self-reported distance and marked as such.
- Before: forecast for today. During: gap, race bar, pace needed to win. After: forecast against result.
- Spoken readout at kilometre marks and lead changes.
- Vibration: tick per kilometre, knock at lead change, pulse as the horde closes.
- Sound, speech and vibration are separate switches.
- Analysis page with the next target.

### Sensors
- Heart rate from any standard Bluetooth heart-rate monitor.
- Climb from the barometer, resolving a single flight of stairs.
- Cadence from the step counter, also on a treadmill.
- Effort scaled to the heart-rate range of recent sessions.

### Integration
- Lock-screen card with gap, pace needed and projected finish.
- Home-screen widget with rank, standing and days to the next cut.
- Quick-settings tile to start a session.
- Watch app: gap, distance, pace and heart rate during a session; rank between sessions.
- Health Connect: import of recent exercise history; optional write-back of sessions.

## Requirements

- Android 8.0 (API 26) or newer.
- GPS for outdoor sessions.
- About 50 MB storage, growing with session history.
- Optional: text-to-speech engine, Health Connect, Bluetooth heart-rate monitor, barometer and step counter, Wear OS 3 or newer.

## Privacy

- Network: none. The app has no internet permission.
- Permissions:
  - Location (fine, coarse) — outdoor sessions, foreground only. Background location is not requested. Indoor sessions need no location.
  - Foreground service (location, health) — recording while the screen is off.
  - Bluetooth — find and read a heart-rate monitor, only while pairing or recording.
  - High sampling rate sensors — barometer and step counter.
  - Notifications — optional; session card and messages.
  - Vibration — pocket feedback.
  - Quick-settings tile — start a session.
  - Health Connect (read and write exercise and distance) — optional; only for the trained activity types.
- Storage: sessions, routes and standings in a local database, protected by device encryption only.
- Erase all data in Settings deletes everything; uninstalling removes it with the app.
- No account, no telemetry, no analytics, no crash reporting.

## Limitations

- Not a medical device. Targets are arithmetic on own past sessions. Distance, pace, elevation and heart rate are approximate.
- The division and its roster are simulated; there are no other players.
- Anyone with access to the unlocked phone can reach app data.
- 0.26.0 cannot take over data from a GAIT install.

## Build

Requirements: JDK 17, Android SDK platform 35.

```
./gradlew :app:assembleDebug        # debug build, installs alongside release
./gradlew :app:testDebugUnitTest    # unit tests
./gradlew :app:assembleRelease      # release build (shrunk)
./gradlew :wear:assembleRelease     # watch app
./gradlew :simdemo:assembleRelease  # standalone preview without data or permissions
```

Output: `app/build/outputs/apk/`. Release signing reads an untracked `keystore.properties` (format in `keystore.properties.example`); without it the release build is unsigned.

## Architecture

- `app/` — phone app, package `dev.eversorhn.momentum`:
  - `tracking/`, `sensors/` — session recording, GPS, barometer, step counter, heart rate
  - `domain/` — forecast, opponent, division simulation
  - `data/` — Room database
  - `health/` — Health Connect import and write-back
  - `audio/`, `notification/`, `widget/`, `wear/`, `work/` — callouts, notifications, widget, watch link, background jobs
  - `ui/` — Jetpack Compose
- `wear/` — watch app; displays data sent by the phone, computes nothing.
- `simdemo/` — standalone preview app.
- `docs/` — concept, forecasting, voice, notifications, privacy policy.

## License

MIT. See LICENSE. Third-party components: THIRD_PARTY_NOTICES.md.

Support: Ko-fi ko-fi.com/eversorhn · PayPal paypal.me/FAMarco · Bitcoin bc1qv92c3eyeqvhgfnez7spfd7v2aytkhpshsl65yv
