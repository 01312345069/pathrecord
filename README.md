# PathRecord — Free Offline GPS Tracker, Bike Computer & Navigator for Android

**PathRecord** is a free GPS tracker, cycle computer and GPS navigator for Android. Record walks, runs and bike rides, see live speed, distance and altitude on a large dashboard, mark waypoints, follow GPX routes and find your way back with TracBack. It works without internet: no ads, no account. Your data stays on your phone.

It is made for people who need a simple handheld-GPS-style tool on an ordinary phone: walkers, cyclists, hikers, and people on rivers and at sea, such as fishermen in Bangladesh who cannot afford a dedicated GPS device.

[⬇ Download the latest APK](../../releases/latest) · [Website](https://01312345069.github.io/pathrecord/) · [Changelog](CHANGELOG.md)

Requires Android 10 or newer. Current version: **v3.29**.

## Screenshots
Real screens from a bike ride with v3.5.1 (Classic LCD theme). Coordinates and dates are removed for privacy.

<table>
<tr>
<td align="center"><img src="docs/screenshots/record.png" width="240" alt="PathRecord Record screen: speed, distance, moving time and average speed in Classic LCD theme"><br>Record</td>
<td align="center"><img src="docs/screenshots/track.png" width="240" alt="PathRecord Track page in Track-up mode with track line and waypoints"><br>Track (Track-up)</td>
<td align="center"><img src="docs/screenshots/track-north-up.png" width="240" alt="PathRecord Track page in North-up mode with scale bar"><br>Track (North-up)</td>
</tr>
<tr>
<td align="center"><img src="docs/screenshots/compass.png" width="240" alt="PathRecord Compass with heading, speed and altitude"><br>Compass</td>
<td align="center"><img src="docs/screenshots/satellites.png" width="240" alt="PathRecord Satellites page: 22 of 28 satellites used, 3D fix, signal bars"><br>Satellites</td>
<td align="center"><img src="docs/screenshots/history.png" width="240" alt="PathRecord History list of walks and rides"><br>History</td>
</tr>
</table>

## Features

### GPS tracking
- Record walking, running and cycling, also with the screen off (background location, GPS watchdog that restarts GPS if it goes silent)
- Goes on by itself after the phone closes the app, restarts or updates it; warns when the battery is low or the phone storage is full
- A phone that lies still adds no false distance when GPS is weak, for example indoors
- Auto-pause, moving time and total time, calorie estimate
- GPS check per trip: fix count, longest gap and GPS restarts, so you can see if recording was reliable
- Export tracks as GPX with time and elevation (opens in Google Earth and other GPX apps)

### Cycle computer dashboard
- Customizable dashboard with 2 to 8 fields per activity
- Speed, average and max speed (Doppler speed, filtered against GPS spikes), distance, moving time, pace, altitude, grade, ascent and descent
- Odometer, trip meter, auto-lap and lap button, speed alerts
- Laps saved with the trip; a lap counts by itself when you come back to the start
- Interval timer: hard and easy by turns, with sound and voice
- Themes: Auto, Day, Night, Classic LCD with 7-segment digits, and six bike-computer styles with one big number: Classic LCD Plus, Speedometer, Sunlight, Color Boxes, Neon and Paper; accent colours for Day and Night
- **SportLover theme** for cycling: your track and route, the next turn with its distance and large plain numbers on the riding screen
- **Gangchil theme** for fishermen, in Boat mode: Bangla or English pages with a dial that shows the harbour, fishing spots and the sea boundary around the boat, one big arrow home, and a loud call to go home before dark. An aid only, not yet tested at sea
- Text size Normal, Large or Extra large

### Navigation without a map
- **Track page**: your track, route and named waypoints, heading triangle, north mark, scale bar, pinch zoom, North-up or Track-up; move it with a finger, "Full track" shows all of it
- **Satellites page**: satellites used and seen, signal bars, 2D/3D fix
- Retrace (TracBack) to your start point, Go To any waypoint, follow imported GPX routes
- **Route guidance**, also with the screen off while recording: next turn, off-route alert and arrival, with sound, vibration and voice
- Distance, bearing and ETA with arrival time
- **Waypoint alert**: switch on "Alert when near" for the waypoints you choose, each with its own distance (25–200 m; sound, vibration, voice)
- **Alerts that say why**: banner and notification with the reason, and a different sound for waypoint, turn, speed and goal
- **Boat mode**: knots, nautical miles, course over ground (COG), position in degrees and minutes
- **Man Overboard (MOB) button** in Boat mode: hold 1 second to save the position and see the way back (works once GPS has found your position)
- **Anchor alarm** in Boat mode: sounds, vibrates and blinks the flash light when the boat leaves its place, also with the screen off. It is only an aid and does not replace a lookout
- **Sea boundary alarm** in Boat mode: warns you before you cross the sea boundary of Bangladesh with Myanmar or India, without internet. It is only an aid: PathRecord has worked out the line in the Naf River and south of St Martin's itself, the Coast Guard and the Navy have not checked it, and the rivers of the Sundarbans are not covered
- The sea boundary watch can start by itself (you turn it on once), speaks Bangla and fills the screen; "Check before leaving" shows whether the phone is ready, and Practice lets you try it on land
- **Back before sunset**: the time back to your harbour in a straight line, the time left to sunset, and a warning when it is time to go
- Fishing spot and Harbour buttons, touch lock for rain and wet hands
- **Send my position** by SMS, WhatsApp or another app; you choose the person and press send
- Compass with degree marks and smooth needle
- Altitude above sea level (EGM96 geoid correction), with manual calibration
- English voice hints for distance, laps and goals

### Waypoints
- Mark waypoints, average several GPS readings for better accuracy, project a point by distance and bearing
- Import and export GPX waypoints and routes

### Stats and goals
- Home page with today's distance, your daily goal and the last 7 days
- Saved trips: map you can move and zoom, speed and elevation graphs by distance or time, and the time for each kilometer
- Name and note for each trip
- Share a picture of a trip; the way near its start and end is hidden
- Daily, weekly, monthly and yearly summaries
- Best times: your fastest 1, 5, 10 and 40 km
- Graph of the last 12 months, calendar of your trips, search in History
- Daily distance goals, 30-day history and streaks; weekly and monthly goals
- Sunrise, sunset, moonrise and moonset, worked out offline
- Tyre pressure advice for your bike
- Metric or imperial units

### You stay in control
- Settings with search: the ones used most are on the first page, themes are chosen from pictures
- Extra features can be switched on or off in Settings
- Backup and restore to one file you keep
- Phone Back button goes to the previous screen; recording keeps running

## Privacy
- No ads, no analytics, no account
- Recording and navigation work offline with GPS only; your trips stay on your phone. Only you can send a position, a picture of a trip or a problem report, with the app you choose
- Android does not copy your trips to Google Drive, so save a backup file yourself before you change phones
- The internet is used only to look for a new version of the app on GitHub, at most once a day, and to download it when you tap Update. Nothing about you or your trips is sent. Switch it off in Settings → All other settings → Updates.

## Install
1. Open [Releases](../../releases/latest) and download the APK.
2. Allow "Install unknown apps" for your browser or file manager.
3. For reliable screen-off recording: allow location "All the time", set battery to "No restrictions", and on Samsung remove PathRecord from Sleeping / Deep sleeping apps (on Xiaomi/Redmi, enable Autostart).

From v3.4.1 updates install over the old version, no uninstall needed. From v3.9.3 the app tells you once when a new version is out (an urgent safety fix once a week until it is installed); tap Update, or do it later in Settings.

## FAQ
**Does PathRecord work without internet?** Yes. Recording and navigation use only GPS. The internet is needed only to find and download updates.

**Can I use it like a handheld GPS?** Yes for the basics: waypoints, Go To, TracBack, GPX routes, a track page and a satellite page. It does not show maps yet.

**Can I use it on a boat?** Yes, choose Boat as the activity for knots, nautical miles and the MOB button. GPS, waypoints, Go To and TracBack work on water too. A phone is not a certified marine safety device; carry proper safety equipment.

**Why is altitude different from a map?** GPS altitude can be off by tens of metres. Use "Calibrate altitude" at a place with known height.

## Planned
Bangla interface and offline maps. These are plans, not yet in the app.

## About this page
This repository holds the app downloads, the changelog and the website. The source code is not public.

## Author
Created by **MD NAYMUL ISLAM (realNaymul)**. Feedback and issues are welcome.

## License
Copyright (c) 2026 MD NAYMUL ISLAM. All rights reserved.

- Versions after v3.7.2: free to install, use and share as the original, unchanged APK. Selling or changing the app, or copying its source code, needs written permission. See [LICENSE](LICENSE).
- v3.7.2 and earlier: released under the MIT License and stay under it. See [MIT License](licenses/MIT-v3.7.2-and-earlier.txt).
- Number font: cut out of Barlow, [SIL Open Font License 1.1](licenses/Barlow-font-OFL.txt).

<!-- Keywords: free GPS tracker Android, offline GPS app, bike computer app, cycle computer, GPX recorder, GPS navigator without internet, TracBack, waypoint app, handheld GPS alternative, GPS for fishermen, Bangladesh -->
