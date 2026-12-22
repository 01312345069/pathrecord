# Changelog

## v3.7.2
- Waypoint alerts are now set for each waypoint: "Alert when near" with its own distance (25, 50, 100 or 200 m) when you save or edit it. It is off for all waypoints until you turn it on, also for those you already have.
- Fix: starting a recording no longer sounds an alert for every waypoint you are already near. An alert sounds only when you come near from farther away, and again after you have gone 23 m past its distance.
- Waypoints reached together give one alert. Alerts turned on during a recording work at once.
- Track page: the MOB mark or Go To target always shows with its name, with an arrow at the edge when it is off the page. The large red MOB panel is now on the Track and Satellites pages too.
- Track page: names of waypoints close together are no longer left out; a thin line joins the name to its mark. The route you follow has its own colour under the recorded track.
- New: Settings → History → Delete all history. Deletes all trips after two confirmations; waypoints, routes and settings stay. Not possible while recording.
- With "7-segment (LCD) digits" off, the new themes use the Barlow number font.

## v3.7.1
- The four themes of v3.7 are redesigned and there are two more. All six have one big main number, a scale with your average and maximum speed, and less menu on the riding screen: Retro LCD Pro, Speed Gauge, Sunlight, Color Bands (was Color Tiles), Color List (was Color Digits) and Paper (was Black & White).
- New thick LCD digits in the new themes. With "7-segment (LCD) digits" off they use a plain bold font.
- Max speed is now on the Cycle dashboard. Fields you chose yourself stay as they are.
- New choice of 5 fields: one big number and four large ones.
- Settings is folded: tap a heading to open or close it. What you typed is saved when you close a section.
- Auto, Day, Night and Retro LCD keep their look.

## v3.7
- Four new bike-computer style themes in Settings → Appearance: Black & White, Color Tiles, Color Digits and Sunlight.
- Color Tiles and Color Digits give each kind of data its own colour: speed blue, distance yellow, time green, altitude and climb orange, pace purple, calories red, laps pink.
- Bigger, bolder dashboard digits in the new themes. Drawn with colours and fonts only, no images.
- Auto, Day, Night and Retro LCD are unchanged.

## v3.6
- Alerts now say why they sounded: a large banner on screen (for example "Near WP 4, 45 m" or "Turn right ahead, 40 m"), a notification with the reason and time, and a "Last alert" line on Record.
- Different sound and vibration for waypoint, turn, speed, goal and MOB alerts. Settings → Features → "Try the alert sounds" plays each one.
- Turn cues and arrival now also have a sound and vibration, not only voice.
- New Boat activity: speed in knots, distance in nautical miles, course over ground (COG), position in degrees and minutes. Boat trips are kept out of walk/run/cycle goals, totals and the odometer. Speed alerts do not apply to Boat.
- New Man Overboard (MOB) button in Boat mode: hold 1 second to save the position and see distance and direction back to it. It is only an aid and does not replace a life jacket, a radio or a lookout.
- Fix: waypoint names no longer overlap on the Track page (names that do not fit appear when you zoom in).
- Fix: Track and Satellites pages show their own title instead of "Compass".
- New switches in Settings → Features: Boat mode, MOB button, alert reason, different alert sounds.

## v3.5.1
- App logo (launcher icon).
- New Satellites page on Navigate: satellites used/seen, signal bars, 2D/3D fix.
- Waypoint proximity alarm while recording (sound, vibration, voice); distance 25–200 m in Settings → Features.
- ETA now also shows arrival time and uses your average speed while recording.
- New switches in Settings → Features: Satellites page, Proximity alarm.

## v3.5
- New Track page on Navigate (no map): your track, route, waypoints with names, heading triangle, north mark, scale bar, pinch zoom and +/−, North-up/Track-up.
- Altitude now shown above sea level (EGM96 geoid correction) on phones without built-in sea-level altitude. If you calibrated GPS altitude before, calibrate it again.
- Fix: walk max speed spikes from a single bad GPS fix.
- New switches in Settings → Features: Track page, Sea-level altitude.

## v3.4.1
- GPS watchdog: restarts GPS if no fix for 30 s (switch in Settings → Features).
- GPS check now shows longest silence and GPS restarts; moved under the map.
- Live "Fixes · last Xs ago" line on Record while recording.
- Build can sign with a fixed key from GitHub Secrets (stable updates once set up).

## v3.4
- GPS updates run on their own background thread, for better screen-off recording.
- Samsung tip: remove PathRecord from Sleeping / Deep sleeping apps.
- GPS check line always shown on the trip page.
- Fix: avg speed higher than max speed; avg hidden when moving time < 30 s.
- Phone Back button goes to the previous screen; press twice on Record to leave (recording continues). "← Back" at top of trip page.
- Fixed old texts in Settings; About shows the real version.
- New Settings section "Features" for on/off switches.

## v3.3
- Max speed from GPS Doppler speed; ignore standing-still jitter.
- "Allow all the time" location option, so tracking continues with the screen off.
- Per-trip GPS diagnostics.

## v3.2
- Fix: moving time/avg speed wrong after GPS gaps with screen off; battery-optimization prompt.

## v3.1
- New neutral Night theme; accent color works in Day and Night
- Clearer 7-segment digits for the Retro LCD theme
- Cleaner buttons

## v3.0
- Customizable cycle-computer dashboard (2–8 fields per activity)
- Themes: Auto, Day, Night, Retro LCD; accent colors
- New compass with degree marks and smooth needle
- Ascent, descent, grade, auto-lap, odometer, trip meter, speed alerts

## v2.0
- TracBack, Go To, GPX route import and follow
- Waypoints: mark, averaging, projection; compass; altitude calibration
- Metric/imperial units; GPX with elevation

## v1.x
- GPS recording for walk, run and cycle; summaries; goals; voice; backup
