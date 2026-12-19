# Changelog

## 0.26.0 — 2026-08-26

### Changed
- App renamed from GAIT to MOMENTUM; it installs as a new app and does not replace an existing GAIT install.
- New install starts with no history; export data from the old app before uninstalling it.

## 0.25.2 — 2026-08-24

### Removed
- Option in Settings to swap the opponent of an existing enrolment; a second enrolment with the other opponent runs side by side.

## 0.25.1 — 2026-08-24

### Changed
- About page names the developer.

### Removed
- Compass reading.

## 0.25.0 — 2026-08-24

### Added
- Race bar under the gap: forecast distance covered, model position on the same scale, and distance remaining.
- Horde display with range rings and a dot that closes in and pulses faster as it nears.
- Split bars comparing each user kilometre with the model's, longest bar for the slowest.
- Climb from the barometer, resolving a single flight of stairs.
- Cadence in steps per minute from the phone's step counter, also on a treadmill.
- Effort as a five-segment bar scaled to the heart-rate range of recent sessions, without age formulas or personal data.
- Screen stays awake during a session.
- About page in Settings with description, developer, licence, version, and links to source and support.

### Changed
- Gap figure animates to its new value and fades between colours instead of jumping.

### Fixed
- Bad GPS fixes no longer add distance; steps implying a speed no tracked activity reaches are discarded.
- Heart rate now appears for all activities, not only hiking and cycling.

## 0.24.0 — 2026-08-24

### Added
- Wear OS app showing gap, distance, pace and heart rate during a session, and rank and ledger between sessions.
- Watch app displays phone data only, computes nothing, and shows when the phone is out of reach.

### Changed
- Spoken readout, session sound and vibration feedback have separate switches.

## 0.23.0 — 2026-08-24

### Added
- Heart rate from any Bluetooth monitor using the standard Heart Rate Service, without vendor app or account.
- Heart rate shown live on the track screen and lock-screen card, with average and peak in the debrief; read during sessions only and never sent.

## 0.22.0 — 2026-08-24

### Added
- First-launch notice on purpose, limits and safety; declining closes the app, and the notice stays available under Briefing.
- Vibration feedback: tick per kilometre, double knock on lead change, and horde pulse tightening from 400 m to almost continuous.
- Spatial horde growl in headphones, louder and more frequent as distance shrinks, generated at runtime.
- Home-screen widget with rank, standing against the opponent and days to the next cull.
- Quick-settings tile that opens the session screen.
- Optional write-back of sessions to Health Connect, off by default; sessions imported from Health Connect are never written back.

## 0.21.1 — 2026-08-24

### Added
- Tiles with truncated captions open the full explanation on tap.

## 0.21.0 — 2026-08-24

### Added
- 18 working-time patterns for simulated assets, including office, shift, part-time, on-call, seasonal and non-employed schedules.
- Work pattern determines each asset's training days and times; rotating crews train early afternoon during night-shift fortnights.
- Opponent session card in the notification shade with distance, pace and finish countdown, on its own silent channel.

### Changed
- Division table scrolls from first to last place in its own frame, rendering only visible rows.
- Division table marks the cull zone in red, the podium in light and the cut line.
- Asset file shows long-run level, steadiness, grit, weekly pattern, next session time and sessions per week.

## 0.20.0 — 2026-08-24

### Changed
- New assets enter provisional below the floor and climb toward their real level over their first weeks, like the user.
- Missed training days from the second day on cost index and transfer it to the model, capped per absence.
- Forecasts project every past session onto the forecast distance with an endurance power law before use.
- Containment record keeps only the most recent releases.

## 0.19.7 — 2026-08-24

### Removed
- Collapse control on the board; all 15 places always show.

## 0.19.6 — 2026-08-24

### Changed
- Division table opens the standing page with all 15 places, followed by GO and the user's figures.

## 0.19.5 — 2026-08-24

### Changed
- Session modes renamed to "Outdoor · GPS" and "Indoor · timed".
- Machine name appears in the distance prompt at session end.

## 0.19.4 — 2026-08-24

### Fixed
- Settings figures update immediately after loading or removing demo data.

## 0.19.3 — 2026-08-23

### Added
- Leaving a half-filled enrolment or manual session form asks to keep editing or discard.

### Changed
- Leave-app prompt uses the console dialog; no stock system dialogs remain.

## 0.19.2 — 2026-08-23

### Added
- "Remove demo data" deletes sample sessions and restores overwritten values, leaving user-recorded data untouched.

## 0.19.1 — 2026-08-23

### Changed
- Settings open from the header on every enrolment page, replacing three separate entry points.
- Enrolment list offers only open, add and remove.
- "Rest days" renamed to "Availability" throughout.

## 0.19.0 — 2026-08-23

### Added
- Model completes its own session at the predicted pace on skipped regular training days, reported on the standing page.
- Daily notification with ranks, places between, movement, score and near cull deadline, replacing the previous day's report.

### Changed
- Lock-screen card shows time, distance, pace against the model, gap or horde separation, required pace and projected finish.
- Spoken readout runs in the session service and continues with screen off and app closed.
- Spoken readout covers stakes, pace to hold, each kilometre, lead changes, horde inside 50 m and a closing summary.
- Activities in the enrolment form are grouped (foot, wheels, water, snow, machines), one group open at a time.
- Tapping an enrolment card opens it; settings and delete are one level deeper.
- START begins the session directly, followed by a waiting state while acquiring position.
- App icon is fully monochrome.

### Fixed
- Wheeled activities no longer show min/km in pre-session tiles, duel target or live divergence line.

## 0.18.0 — 2026-08-23

### Added
- Model calibration bar on the forecast page showing sessions until first estimate, scored rounds and full strength.
- 16 new activities across foot, wheels, water, snow and indoor machines, with adaptive activities grouped by movement type.
- Sport-specific units: 500 m split for rowing, 100 m pace for swimming, km/h for wheels, min/km otherwise.

### Changed
- Session ends with the distance ahead of or behind the forecast.
- Gym machines offer only the timed mode.
- Live feed and spoken readout report gap, mark and direction.

### Removed
- All scripted lines: personas, taunts, memos, commendations, asset file, horde sounds, stake announcements, idle pings and closing lines.

## 0.17.1 — 2026-08-23

### Added
- Pulsing markers on the live track, beating faster as the opponent closes.

### Changed
- Back navigates from an enrolment to the list; only the list asks before leaving the app.
- Horde voice is deep and slow instead of the division's synthetic voice.

## 0.17.0 — 2026-08-23

### Added
- Enrolments: each combines activity, opponent, standing, history, settings and messages; existing data is migrated.
- Analysis page with prioritised instructions, targets and supporting evidence.
- Horde front page with containment display, separation in metres and signal log.
- Closing line after each session, scaled to the margin against the forecast.
- Briefing page collecting all explanations.
- Live screen shows the pace required to win the round.

### Changed
- App opens on the enrolment list.
- Single enrolment form replaces the four-step wizard.
- GO sits at the top of the first page.
- Monochrome theme with three signal colours: user, danger, confirmed win.
- New flat monochrome app icon with one accent.
- Settings belong to their enrolment.

### Fixed
- Indoor sessions no longer start on mode selection; START starts them.

## 0.16.1 — 2026-08-22

### Added
- One-tap demo data with six weeks of history, messages and profile; erase removes it.

## 0.16.0 — 2026-08-22

### Added
- Seven-day substitution review with visible countdown; on lapse the model advances a generation, a duel win or drift out of range closes it.
- Import of the last 30 days of exercise from Health Connect, read-only, duplicate-safe and not scored as rounds.

### Changed
- Spoken lines use a synthetic voice timbre, falling back to the plain voice on failure.

## 0.15.1 — 2026-08-22

### Changed
- Settings grouped into collapsible sections, with personas as a list with sample lines.
- Live screen drops a confusing figure and uses shorter labels.
- Swipe pages indicate the next swipe direction.
- Standing board fits one screen; containment map takes less space.
- First debrief explains next steps.

### Fixed
- Message cards no longer break long sender names.
- Long opponent names no longer break the score strip.

## 0.15.0 — 2026-08-22

### Added
- Live lock-screen card with time, distance, pace against opponent, lead and stake.

### Changed
- Buttons have fixed heights without wrapping, tiles in a row match, and all tappable elements give touch feedback.
- Selections animate, yes/no settings are switches, and a console dialog replaces stock system dialogs.
- Notifications split into opponent, division and tracking channels, grouped, labelled, and silenced by one mute.
- Clearer labels on committing buttons.

## 0.14.0 — 2026-08-21

### Added
- Outdoor sessions store track, climb and per-kilometre splits.
- New routes and steadier kilometres count toward winning a round.
- Motor-assisted activities are judged on new routes or steadiness, not speed.
- Climb for hiking and cycling in forecast, live screen and debrief.
- Indoor countdown to the opponent's finish.

### Changed
- Wheeled activities show km/h everywhere; indoor prompt asks for the machine's displayed value.

## 0.13.0 — 2026-08-21

### Changed
- Board fits one screen, with identical rows for user and opponent.
- Every activity uses its own units on all screens and in opponent lines.
- Pre-session screen shows the opponent's target and starts the session on tap.
- Standing and score strip appear right after setup; notification prompt appears on the first screen.

## 0.12.2 — 2026-08-21

### Changed
- Ticker scrolls at constant speed without pauses or jumps and always shows movers, cut, reviews, hires, decommissions or stakes.
- More spacing between the fixed top bars.

## 0.12.1 — 2026-08-21

### Changed
- Header reduced to three rows.
- Board shows top five and expands to 15 on tap.
- Forecast memo and panels fold.

### Removed
- Buttons for pages reachable by swipe.

## 0.12.0 — 2026-08-21

### Added
- Spoken commentary during a session: stakes, per-kilometre standing, lead changes and horde distance.
- Commentary ducks music, has a cooldown and can be disabled in Settings.

## 0.11.0 — 2026-08-21

### Added
- Live gap clock in seconds, projected finish against the opponent, current round owner and projected board position.
- Kilometre splits on the live screen; in horde mode, separation in metres and closing rate.

## 0.10.0 — 2026-08-21

### Added
- Asset export as a text block that other MOMENTUM users can import as a ranked asset in their division.
- Imported assets are listed and removable.

## 0.9.0 — 2026-08-21

### Added
- Count of protected days before the quarterly cut for new enrolments.

### Changed
- New enrolments start below the floor, with large gains early and slower gains at the top.
- Board is prepared in the background at start.

### Fixed
- Selected activity is remembered between launches.

## 0.8.2 — 2026-08-21

### Changed
- Live pace uses a recent window instead of the whole session; the debrief still uses the whole session.
- Forecast panels fold by default.

### Fixed
- Switching activity no longer resets time in the company.

## 0.8.1 — 2026-08-21

### Added
- Swipe pager for standing, forecast, messages and statistics, with a labelled indicator.

## 0.8.0 — 2026-08-21

### Added
- Quarterly cull: daily hires, and the bottom of the division is decommissioned every 90 days.
- Board shows the cut line; an enrolment below it ends with a termination notice, and new arrivals get 60 protected days.
- 17 opponent personas with their own voices, including a clone persona.
- Opponent row on the board.
- Live board updating at each asset's training time.
- Dossier on tapping a board row.
- Rest and vacation calendar; marked days count as unjudged rest.
- Activity picker with eight activities, each with its own opponent, standing and history.
- Commendations from the division based on performance.
- Leave confirmation with option to mute notifications.

### Changed
- Stakes scale with the user's lead.

## 0.7.0 — 2026-08-21

### Added
- Simulated roster of about 1000 assets with temperament, schedule, rest, leave, injuries and careers.
- Fortnightly review that decommissions and replaces assets below the floor.
- Decommissioned assets form the horde.
- Asset board as first screen with own row, top 15, movers, recent decommissions and review countdown.
- Containment map for horde enrolments showing decommissioned assets by distance.
- Ticker of daily movers under the header.
- Simulated division history of more than one year before enrolment.

## 0.6.0 — 2026-08-21

### Added
- Ledger: each forecast session is a round, won by beating the prediction; score, form and standing shown under the header.
- Opponent stakes points on its prediction; a counter doubles the round's value.
- Mid-session opponent lines at kilometre marks and lead changes, with cooldown and per-session cap.
- Division memos on standing.
- Asset file with one data-based observation per forecast.
- Direct channel archiving all opponent messages, tagged by trigger.

## 0.5.0 — 2026-08-21

### Added
- Live divergence: opponent pace and position on the track screen with deviation from the prediction.
- Debrief comparing forecast and actual pace, distance and finish, with effect on model accuracy.
- Decommission trial: a single duel against the model's strongest session, with minimum distance.
- Handoff: a duel win resets the model to a new generation.
- Direct channel showing all opponent messages.

### Changed
- Console design on all screens: stat tiles, forecast grids, trend lines, meters, tinted message cards and phase track.
- Setup uses selection cards and persona previews.

## 0.4.0 — 2026-08-20

### Added
- Inactivity notice when absence far exceeds the usual rhythm.
- Message explaining why a short session was not saved.
- Continuous session saving with recovery after a crash.
- Settings to rename the opponent, change voice or horde intensity, switch opponent type and erase all data.
- Deletion of single sessions.
- Launcher icons for app and preview build.

### Changed
- Rest days and vacation freeze standing, keep the opponent neutral and hold its notifications; sessions still count.
- Notifications open the app on tap.

### Fixed
- Crash in indoor mode on fresh install; indoor no longer uses location.
- GPS wait time and auto-pause no longer inflate pace, and clock changes no longer corrupt it.

## 0.3.0 — 2026-08-20

### Added
- Zombie horde as alternative opponent with three tiers and non-verbal captions.

### Changed
- Preview moved into a standalone build without database or permissions.

### Fixed
- Reduced-motion settings no longer break the preview, without overriding the setting elsewhere.

## 0.2.0 — 2026-08-20

### Added
- First Android build with setup, forecast, tracking and debrief running end to end.
- App named MOMENTUM, with a rival model as core mechanic.
- Six-phase loop: setup, forecast, live divergence, debrief, decommission trial, generational handoff.
- Custom opponent name and 17 personas with their own voices.
- GPS tracking in a foreground service with accuracy filtering and no background location.
- Indoor tracking without location, using the machine's displayed values.
- Sessions tagged as verified or self-reported.
- Rest days and vacation bank with a warning on excessive use.
- Statistics over 7 days, 30 days or all time, with session history.
- Notifications including same-day reactions and sparse random pings.
- Cyberpunk-corporate design with condensed display font, monospace readouts, grid-and-scanline background and status bar.
- Interactive HTML mockup and design documents.

### Fixed
- GPS jitter while standing still no longer produces invalid pace or saves invalid sessions.

## 0.1.0 — 2026-08-20

### Added
- Project start: a movement app without generic missions, achievements or leaderboards.
