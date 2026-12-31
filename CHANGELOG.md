# Changelog

## v3.41
Small faults are corrected here, and the Practice on land got a longer way. The corrected sea boundary watch of v3.40 is in it.
- When the phone stops the app during a recording, the recording came back but Retrace, a route or Go To did not. Now they come back with it, as far along as you were.
- Walk, run and cycle: without GPS the speed shows -- and no longer 0.0, which looked like standing still. Boat did so already.
- Max speed and the speed graph of a trip agree now: jumps of GPS no longer make peaks in the graph that stand above Max speed.
- Old trips with very slow parts: History, Calendar, Summary and the weekly time goal show the same moving time as the page of the trip, marked "about" in the lists. The saved trips themselves are not changed.
- One more step before START, only when it is needed: the phone's switch "Pause app activity if unused" takes the permissions away when the app was not opened for some months. The step shows where to turn it off. You can leave it out, then START does not ask again.
- Practice on land: a pretend line 5 or 8 km away, for a car or a bicycle. It tests the watch that switches GPS off while the boat lies still, which was not possible away from the sea.
- The sea boundary alarm is only an aid. It can fail, so keep a lookout yourself.

## v3.40
One fault is corrected here, nothing new is added.
- The sea boundary watch that starts by itself switched GPS off for up to half an hour, sometimes longer, when the boat had lain still for 30 minutes. If the phone did not notice that the boat had started again, the warning could come too late or not at all. Now GPS is never off longer than a boat of 25 knots needs to the warning distance, and near the line it is not switched off at all.
- The planned looks come on time, and end after a few seconds when the boat still lies there. The phone can show its small alarm-clock sign meanwhile.
- When GPS is lost under way, the watch goes on searching for 20 minutes. Before, it could rest.
- It needs more battery for a boat that lies near the line, for example at the Naf: put the phone on the charger at night. A recording and the anchor alarm watched all the time already and are as before.
- This is only an aid. It can fail, so keep a lookout yourself.

## v3.39
The phone's permissions are asked one step at a time, so that nobody has to look for them in the settings.
- New users see the steps after choosing an activity: location, location all the time, battery and notifications. Xiaomi, Redmi, Vivo, OnePlus, Realme and some other phones have a switch of their own, which gets a step too.
- START looks every time whether all of them are still given, and shows only what is missing. When nothing is missing, nothing is shown. In Boat mode the steps also come when Boat is chosen.
- When a step can't be done on a phone, "Start anyway" starts all the same. Only location is always needed.
- MOB, the anchor alarm, the sea boundary watch and a recording that goes on after a stop are never held up by it.
- Switch: Settings, Recording, START checks the permissions. All steps at any time: Settings, GPS and battery, Check the permissions.
- Conning: the START REC button is smaller.

## v3.38
One fault is corrected here, nothing new is added.
- Average speed was far too high when you moved very slowly, for example 33.7 km/h while a broken bicycle was pushed: the way was counted, but its time was not. Now both count. Standing still is left out as before. The average of a ride with very slow parts can become a little lower, and that is the right one.
- Trips saved with this fault: moving time, average and pace are worked out from the saved track and marked "about". The saved trips themselves are not changed.

## v3.37
Pages change softly, and History opens faster.
- From the menu the new page fades in, and the line under the menu slides along. A trip, or a page inside Settings, comes in from the side and goes back the same way.
- It never holds you up: START, STOP and MOB are there at once, and nothing moves while an alarm, a man overboard or the touch lock is on. The pages of Gangchil and Conning change as before.
- It is off when animations are off in the phone's settings. Switch: Settings → Text and units → Soft page change.
- History with many trips opens faster: the first ones come at once, the others right after.

## v3.36
Walk, run and cycle: GPS is found before the recording starts, so the first part of the way is not lost.
- The first page looks for GPS while it is open and says "GPS ready" above START, with one sound. GPS goes off when you leave the app.
- START before GPS is ready asks: Wait, or Start now. With Wait the recording starts by itself when GPS is found, with a sound, also with the screen off.
- After 2 minutes without GPS it tells you to go under the open sky. After 30 minutes it stops waiting and says so.
- Boat is as before: START never waits.
- Switches: Settings → Recording → GPS on the first page, and START waits for GPS.

## v3.35
Boat mode tells sooner and more clearly when GPS is lost.
- On a recorded Boat trip: near the sea boundary the app tells after about half a minute without GPS, before it was two minutes. Elsewhere it tells after one minute. It tells again after 3 minutes, then every 10 minutes, until you tap the message or GPS is back. Switch: Settings → Boat and MOB → Tell when GPS is lost.
- When GPS does not come at all after START, the app tells it after 3 minutes. Before, the sea boundary alarm stayed silent then.
- When Location is switched off on the phone, it says so after about 10 seconds.
- Without GPS the speed shows -- and no longer 0.0, which looked like lying still.
- An old position says how old it is: on "Read this out on the phone", on My position and on the map of the sea boundary, where the boat turns grey.
- Conning and the anchor alarm tell a lost GPS as before. This is only an aid, not a ship's GPS.

## v3.34
Only faults are corrected here, nothing new is added.
- Distance: on a very smooth ride, or on a calm boat, with weak GPS the app took the phone for lying still and counted nothing. Now it sees after about two minutes, on a boat three, that the way goes steadily on, and counts what was held back.
- Speed: on phones that always claim a large error for their speed, or give none, it fell to 0.0 when GPS was weaker than 12 metres. Now it stays as long as the places show the ride.
- Start: a phone can hand out an old position first. It no longer becomes the start of the trip, where it added a false distance.
- Conning: the wide arrival circle counts only in Boat mode. "I need help" is in the menu. A phone that gives no speed shows --- and no longer 0.0 while nothing is recorded.
- When the phone stops the app during a recording, the reason is written into the GPS check of the trip, as far as it can be known. It stays on the phone.

## v3.33
Only two small faults are corrected here, nothing new is added.
- Grade: while you stand or pause it shows 0.0 and no longer the last figure. After a stop of more than 10 seconds it is measured anew with GPS heights, so it comes back after about 30 metres.
- Max speed on the Record page: the speed of now no longer stands above it.

## v3.32
Settings in a new order, so that things are easier to find. Nothing you have set is changed.
- All pages stand on the first page, in groups: You, Screen, While you are out, Your trips, App. "All other settings" is gone.
- Profile is at the top. Under each name you see what is chosen now, for example "65 kg · 170 cm".
- Bicycle tyres have a page of their own. The switches for History, the page of a trip and Summary are together under "Trips and summary".
- Text size and units are under "Text and units", Voice under "Alerts and sounds", Keep screen on under "Recording", Backup under "Backup and history".
- The search also finds pages by Bangla words, for example ওজন or থিম.

## v3.31
- Welcome page: who opens the app for the first time chooses walk, run, cycle or boat on a landscape that changes with the choice. It comes only once. Who already uses the app does not see it; it can be opened in Settings → Home page → Welcome page.
- On a new phone the question about notifications comes after this page, no longer before it.

## v3.30
Tyre pressure in Settings → Profile, for bicycles.
- Front and rear tyres of two sizes: turn on "Front and rear tyres are different" and choose both. Each tyre gets the pressure for its own size. The switch is off at first.
- Tyre sizes are now chosen by the wheel and shown in both ways, as in shops and as on the tyre, for example "26 × 2.10 (54-559)". A picture shows where to look. New in the list: 26 × 1 1/2, 2.30, 2.40, 2.50, 2.60 and more.
- Limits written on the tyre: write its lowest and highest pressure (MIN and MAX, psi) and the advice never goes outside them.
- A size chosen before stays and gives the same pressure. Choose it once more to see its full name.

## v3.29
Only faults are corrected here, nothing new is added.
- Speed: on some phones the speed stayed at 0.0 during the whole ride and Max speed only showed the average. The speed alerts and the speed in Boat mode were wrong too. This began with v3.12. Distance, time and average were right.
- Trips saved with this fault: Max speed is worked out from the saved track and marked "about". The saved trips themselves are not changed.
- Ascent on the Record page and "Up" on the page of the trip are now counted in the same way and show the same number.
- Map while riding: "more, zoom in" is no longer written over place names or the scale.
- GPS check in History also shows the speed that the phone gives and how far off the phone says it can be. This helps to find such faults.

## v3.28
New theme Conning, for marine officers. The other themes stay as they are. Choose it in Settings → Theme; it is for Boat mode.
- Pages as in ship software: NAV (course, speed, position, plot with range rings, vector, track and the way to the waypoint), CONN (compass rose, cross-track scale, speed of the last 30 minutes), WPT, ANCH and LOG. MOB is on every page.
- Cross-track distance with a warning, time to go, arrival time and an arrival circle that you can set.
- One list of alerts: alarm, warning and caution, ACK, cause and action, and a history of 24 hours.
- GPS lost: the figures become ---, the old position is shown in red, and an alarm sounds.
- Anchor watch: any radius from 20 to 2000 m, the largest distance so far, and the anchor can be moved to where it lies by bearing and distance.
- Voyage log: position, course and speed every hour, your own events, distance and time since noon, sunrise, sunset and twilight. It can be sent as text.
- Waypoints by latitude and longitude. UTC beside local time. Colors for day, dusk and night, by the sun or by hand.
- With the dusk and night colors the boxes that open over a page are dark too.
- It is an aid only, not an ECDIS, and has no chart. Tested on a computer, not yet on a ship.

## v3.27
Help for a boat that is broken and drifts. Everything works without internet and can be turned off in Settings → Boat.
- Last place with a mobile network: when you ask for help and there is no network, an arrow, the distance and the direction show where the phone last had one. The app remembers it only while it gets positions, for example while recording, and keeps it on this phone only. A network of the country next door is not counted.
- Drift: the help page shows which way and how fast the boat is carried away, after about three minutes of measuring. The help message (SMS) says it too.
- The phone rings when the mobile network is back, now also without a recording and with the screen off. If the network is lost again, it waits and rings once more. A notification shows that it waits, and "Stop" ends it. A second SIM card counts too.
- It is an aid only and was tested on a computer, not yet at sea. The arrow points straight, also over land and shallow water.

## v3.26
- New app icon: a white record button on blue, with a river that spreads into a delta, like the rivers of Bangladesh. The islands are drawn like alpana drops. Nothing else in the app is changed.
- Phones with Android 13 or later can show the new icon in the colours of the phone (themed icons).

## v3.25
Only faults are corrected here, nothing new is added. Your saved trips are not changed.
- Weak GPS, for example indoors with the phone in the hand: far less false distance is counted. A little can still be counted when GPS is very weak.
- After an update from inside the app, the downloaded file is deleted when the new version is opened, also without internet. This frees the space on the phone.
- When the app is updated during a recording, the recording goes on by itself and tells how long was missed.
- Tyre pressure: a load on the carrier now counts for the rear wheel only. The advice for the front no longer rises with it, and the rear gets more air than before.
- Speed graph: the numbers at the side are no longer cut off, for example "1.5" shown as ".5".
- Changing a number in Settings: the field shows the exact saved value, so Save no longer rounds it.
- Gangchil: on small phones no button text is cut off. Every distance has its unit. Fishing spots no longer lie on top of each other; spots very close together become one mark with a number, and a tap shows the list. A near spot stands near the boat and not at the rim. N and the speed are not hidden, also not by the lock message.
- Gangchil: the questions, warnings and notifications at sea that were still in English are in Bangla.

## v3.24
Found in a long test with a phone lying still.
- GPS stays on while the phone lies still. When a phone lies still with the screen off for about an hour, Android puts it to sleep and switches GPS off for all apps, an hour or longer at a time. The app now prevents that while recording, while the anchor alarm is on and while the sea watch looks for the line. The phone shows a small alarm-clock sign meanwhile, but nothing rings. It needs "Not optimized" for the battery and Location "Allow all the time". It can be turned off in Settings → Recording.
- When the phone restarts during a recording, the recording goes on by itself and tells how long was missed. With a PIN or pattern this is only possible after you unlock the phone; a notification asks for it. After more than 30 minutes switched off, the app asks you instead. It can be turned off in Settings → Recording.
- "Stop and save" always saves the trip, also when no way was recorded.
- GPS is restarted less often while it is searching, because every restart begins the search again.
- The first good position after a weak one is no longer counted as a way while the phone lies still.
- The GPS check of a trip tells why GPS was silent: asleep, battery saver, Location off or searching.
- The text under the speed graph no longer names a wrong, very long time.

## v3.23
- New theme "Gangchil", made for fishermen. Settings → Change theme → Gangchil. It is for Boat mode only and changes nothing in the other themes.
- Its pages are in Bangla; English can be chosen in the Gangchil settings. The rest of the app stays in English.
- At sea: a round dial with your boat in the middle, and the harbour, your fishing spots and a near sea boundary where they really are. Below it four big buttons and MOB. Tap a fish to go there.
- Home: one big arrow, the distance, and two bars that show whether you are home before sunset.
- Strong call to go home: loud, over the whole page, and again every 10 minutes, or every 5 when it gets too late, until the boat is on its way. It needs a running recording and the harbour saved. It ends at sunset.
- Boat broken: what to do first, your position to read out, the Coast Guard, and your place by SMS. While recording, the phone rings when the mobile network is back.
- Lock shows only the arrow. After sunset the pages are dark and the screen is dim.
- For testing, off at first: a warning when the phone lies askew.
- The arrow is right only when the top of the phone points to the front of the boat. All this is an aid. It does not replace a life jacket, a radio or a lookout. It was tested on a computer, not yet at sea.

## v3.22
Four small faults seen on phone screenshots are fixed. Recording, MOB and the distances of the sea boundary alarm are not changed.
- Track page: when you choose a place to go to, the map shows it and you together by itself, also after you had zoomed far out before. Your own zoom stays until you choose the next place. A route is never shown smaller than needed to see all of it.
- Practice of the sea boundary alarm: the warnings, the notification and the banner are in Bangla too. If you walk off before the watch has started by itself, the page says so and no longer tells you to wait.
- Boat mode, first page: the graph of the last 7 days is no longer cut off by the buttons on small phones. Where there is no room at all for the bars, the total is shown.
- Track page zoomed far out: names no longer lie on top of each other. Many places on one spot are shown as a number, for example "16 places". Zoom in for the names.

## v3.21
- A new, clearer app icon: a place on land and sea. It can be told apart at a small size too. Nothing else is changed.

## v3.20
Recording, GPS, MOB, the alarms and your saved trips are not changed. All of it works without internet, and each can be turned off in Settings.
- Best times: a wrong time, for example from a ride on a van, can be taken out with ✕. The next best one takes its place. The trip and all totals stay. Open the trip to count it again.
- New: strong or weak tides by the moon. In Boat mode on the first page, and for the next seven days behind a tap on the moon. It does not tell the time of high water and knows nothing of wind or storm.
- Search in History by distance, from and to, for example 20 – 30 km. "20-30 km" can also be written in the search field, also in Bangla.
- New goals: distance in a year, and moving time, days with a trip and number of trips in a week.
- Tyre pressure advice for a broken or a wet road, with a little less air.
- New: save all trips as GPX files, together in one ZIP file, for other apps. In Settings → Backup and history.

## v3.19
Only faults are fixed in this version, found in a check of the whole app.
- Backup and Restore: they no longer need more memory than a small phone gives, so many long trips can be saved too. The screen no longer freezes meanwhile, and a wrong or half file is refused with a clear message, with nothing changed.
- Recording: when the phone's clock is set back during a trip, the points stay in their order, saving "by time" goes on and the GPS watchdog keeps working. A recording cut off by the phone goes on then too.
- Location refused twice: the phone does not ask again and nothing seemed to happen. The app now says so and opens the right settings page.
- A tap on the notification opens the screen that is there, instead of a second one on top of it.
- Import GPX: files with an invisible mark at the beginning are read, and a route that does not fit in the phone storage is no longer counted as imported.
- Weight, speed limits and other numbers can be typed with a comma, 65,5 as well as 65.5.
- No crash on a phone without a Files app, or on a tablet without GPS.

## v3.18
- New: weekly and monthly goals, for walking, running and cycling together. Set them in Settings → Goals. Home shows how far you are, the Summary page also shows the weeks and months before. You choose the day the week begins on. There is no sound for them.
- New: a calendar, from a button on the History page. Each day shows its distance. Tap a day to see its trips.
- New: moonrise and moonset below the sunrise on the first page. Tap them for the phase, the next new and full moon, and the next seven days. Worked out on the phone, without internet.
- Back from a trip returns to the page you came from, at the same place in the list.
- New: tyre pressure advice in Settings → Profile, from your weight, your luggage and the size of your tyres.
- Each of the four can be turned off in Settings. Recording, alarms and your saved trips are not changed.

## v3.17
- New: best times. The Summary page shows your fastest 1, 5, 10 and 40 km for walking, running and cycling, taken from anywhere inside your trips, old trips too. Tap one to open its trip. Each trip in History shows its own fastest part and where it began. As in a race, the clock goes on when you stop. The first time it looks through all your trips, which can take a moment.
- New: a graph of the last 12 months on the Summary page, for all activities together or for one. Tap a month to see its distance, time and number of trips.
- New: search in History, by name, note, activity or date, for example "Dec", "Friday" or "24/12", also in Bangla. It also adds up the distance of what it found.
- Each of the three can be turned off in Settings → Map and routes. All of it works without internet. Recording, alarms and your saved trips are not changed.

## v3.16
Only faults are fixed in this version.
- Urgent safety fix
- Sea boundary alarm: the pop-up notification no longer covers the words of the full-screen alarm while the phone is in use.
- Man overboard: the Track map now shows you and the MOB position close up by itself, whatever scale was used before. Your own zoom still works, and the old scale comes back after End MOB.
- Man overboard: Retrace, Go To and Follow ask first before they end the way back. The way back is still there when the phone has stopped the app. The sea boundary alarm sounds there too, but no longer hides the way back.
- SportLover: on short screens the last row of numbers in Boat mode is no longer cut off.
- Fish spot: pressing twice at the same place saves it once. Two spots in the same minute get different names.
- Practice: a step that was not tried, for example turning back before the line, is no longer shown as a failure. The result also says when you had set off before the watch was there. The watch no longer starts from an old position.
- Anchor alarm: it comes back after the phone was restarted or the app was updated. After a longer time a notification says that it is off. The app is not updated while the anchor alarm is on.
- "Mark here" no longer saves an old position, and says so when the phone storage is full.
- The direction arrow no longer depends on the clock of the phone.
- Recording: "Pause" on an old notification no longer spoils the totals after the phone has stopped the app. The way covered while paused no longer appears in the times per kilometer and in the speed graph. After midnight the daily goal counts the new day only.
- The alarm volume goes back to your own setting when the phone stopped the app during an alarm.
- A broken GPX file can no longer make the app hang.

## v3.15
- New: laps are saved with the trip. History shows the time, distance and speed of each lap, and which one was the fastest. Trips from before this version have no saved laps. Can be turned off in Settings → Map and routes.
- New: a lap counts by itself when you come back to the place where you started, with a sound, so you need not touch the phone. If you go to the field first, press Lap once there: from then on that place counts. Works for walking, running and cycling, for rounds of more than about 100 m. Can be turned off in Settings → Recording. With a length set for "Auto-lap", that length is used instead.
- New: a word from the developer, in Bangla, with advice before you set off: 8 short pages to turn. It opens from the picture at the bottom of Settings. Can be turned off in Settings → Updates.
- Your trips stay on your phone: Android no longer copies them to your Google Drive by itself. To move them to a new phone, or before you delete the app, use Backup now in Settings and keep the file.
- New: "Report a problem", at the bottom of Settings. It opens WhatsApp with a text to fill in, which also names the app version, the phone model and the Android version. PathRecord sends nothing by itself: you see the text and press send. Can be turned off in Settings → Updates.
- "Check before leaving" now also shows when the phone is set to total silence (Do not disturb), because the alarm could not be heard then.

## v3.14
- New for the sea boundary alarm: the watch starts by itself. Turn it on once in Settings → Boat and MOB. After that nobody has to open the app or start a trip: it looks from time to time where the phone is, and near the sea boundary it watches all the time, also with the screen off and after the phone was switched off and on. It is off until you turn it on.
- New: the sea boundary alarm speaks Bangla after the sharp sound, and fills the whole screen with yellow or red, a big arrow to the safe side and one button, also over the lock screen. Each can be turned off in Settings → Boat and MOB. The voice is an AI voice made with ElevenLabs (elevenlabs.io).
- The first warning comes again every 3 minutes until you stop it, or until the boat goes away from the line. It stays quiet while the boat lies still.
- New: "Check before leaving", in Bangla: one page shows whether everything is ready for the watch, and one button puts it right.
- New: Practice, in Settings → Boat and MOB → Check before leaving. A pretend line 200, 300 or 500 m around you lets you walk through the whole alarm on land. It says "this is a test", has a blue frame, ends by itself, always gives way to the real alarm, and shows at the end what worked.
- "Check before leaving" also shows when the watch was last there, so that you can see in the morning whether the phone let it run at night.
- The buttons while recording have small pictures. TracBack is now called Retrace: it still leads you back the way you came.
- Boat mode has no Lap button any more. It can be turned on in Settings → Boat and MOB.
- Important: some phones close apps to save power, and no app can fully prevent that. Look at the check page before you leave. The alarm is only an aid.

## v3.13
- New in Boat mode: sea boundary alarm. The app shows how far it is to the sea boundary with Myanmar and India, and warns you before you cross it: one sound first, then a loud alarm until you stop it. Naf River: 500 m and 200 m. East of St Martin's: 1 and 0.5 nautical miles. Open sea: 5 and 2 nautical miles. It works without internet, while you record a Boat trip (also with the screen off) or while the anchor alarm is on. The line is also on the Track map. Tap the boundary line on the screen for a map and details. Can be turned off in Settings → Boat and MOB.
- Important: the boundary alarm is only an aid. At sea the line comes from the court judgments of 2012 and 2014. In the Naf River and on the arc south of St Martin's PathRecord has worked it out itself. The Coast Guard and the Navy have not checked it. The Naf River is narrow: after the loud alarm there may be only about 15 to 30 seconds before the line. The rivers of the Sundarbans are not covered.
- Fix: a recording indoors, with the phone lying still, no longer adds false distance and speed. The app now asks the motion sensor whether the phone really moves. Can be turned off in Settings → Recording.
- New: elevation graph under the speed graph of a trip in History, with the climb. Can be turned off in Settings → Map and routes.
- Alarms: the flash light blinks more slowly, because some phones did not show it, and the screen of the open app blinks too. "Try the alarm" says why when the phone refuses the light.
- New installs start with the Auto theme again. Your theme stays as it is.

## v3.12
- Fix: with weak GPS, for example indoors, a jump of the position could count as speed and give a wrong average and maximum. Such jumps are left out now, and the maximum speed is taken only from good fixes.
- Fix: when the phone storage is full, the app says at once that the recording is not being saved. The points wait in memory and are saved as soon as there is room again. It also warns before the storage is full.
- Fix: the backup now holds all settings. A broken backup file no longer leaves half trips behind.
- Anchor alarm: a much sharper and longer sound at the full alarm volume, stronger vibration, and the flash light blinks. The flash light can be turned off in Settings → Boat and MOB.
- New in Boat mode: "Back before sunset". The riding screen shows how long the way back to your harbour takes and how long it is until sunset, and warns you when it is time to go. The time is for the straight way, without current, wind or land in between. Set your harbour first. Can be turned off in Settings → Boat and MOB.
- New: time for each kilometer (or mile) of a trip in History, also for trips you already have, and spoken while recording. Can be turned off in Settings → Map and routes.
- New: interval timer, for example 1 minute hard and 2 minutes easy, 8 times, with sound and voice, also with the screen off. Turn it on in Settings → Recording, then tap the Intervals line while recording.
- New: give a trip a name and a note. The name shows in History, and both are in the backup and in the GPX file. Can be turned off in Settings → Map and routes.
- New: share a picture of a trip with its distance, times and the shape of the way. The way near the start and end is hidden, so nobody sees where you live. PathRecord sends nothing by itself: you choose the app and the person. Can be turned off in Settings → Map and routes.
- New installs start with the SportLover theme. If you already use PathRecord, your theme stays as it is.

## v3.11
- Recording goes on by itself when the phone closes the app. If that was longer ago, the app asks when you open it: go on, or stop and save. The way in between is not recorded and not counted. It can't work when the phone is switched off, or when the app was closed with "Force stop" in the phone's settings. Can be turned off in Settings → Recording.
- Fix: recordings longer than 12 hours could get gaps with the screen off.
- New: battery warning at 20 % and at 10 % while recording. Can be turned off in Settings → Recording.
- New: "Send my position" on Navigate, and "Position" in Boat mode: your place in large letters to read out on the phone, or to send by SMS, WhatsApp, IMO or another app. PathRecord sends nothing by itself: you choose the person and press send. In Bangladesh with buttons for the Coast Guard (16111) and 999. Can be turned off in Settings → Map and routes.
- New in Boat mode: anchor alarm. It sounds until you stop it when the boat goes farther than 30, 50, 100 or 200 m from the place where you dropped the anchor, also with the screen off and without recording. It also sounds when GPS is lost or the battery is low. It is only an aid and does not replace a lookout.
- New in Boat mode: "Fish spot" saves the place with one tap, and "Harbour" shows the straight direction and distance back to your harbour.
- New: touch lock for rain and wet hands, in Boat mode and with the SportLover theme. Hold the bar at the bottom to unlock. The MOB button works while the screen is locked. Can be turned off in Settings → Recording.

## v3.10.1
- Man overboard (MOB): the button can be used only when GPS has found your position. Until then it is grey and says why: waiting for GPS, GPS too weak, or Location is off (a tap opens the phone's page for it). Before, a wrong place could be saved when GPS came late.
- MOB: when the phone has no storage left, the app now says that the position was not saved. The arrow back still works while the app is open.
- Security: the app is now built as a finished app, so its trips can't be read with a computer cable and developer tools.

## v3.10
- New Settings page. What is used most is on the first page, ready to change: theme, text size, daily goal, units, voice, keep screen on, backup and restore.
- Themes are chosen from small pictures instead of a list of names.
- Search in Settings: write "goal" or "sound", and the setting can be changed right there.
- The other settings are on pages of their own, such as Riding screen, Alerts and sounds, Map and routes. Nothing was removed, and everything you chose stays.
- Changes are saved at once, there is no Save button any more.

## v3.9.4
- Fix: a recording that the phone cut off, because it stopped the app or was switched off, is no longer lost. The next time you open the app it is put into History, and the app tells you. This also brings back older recordings that were cut off.
- Fix: altitude stayed "--" on some phones, also under open sky. Weak indoor heights are still left out. The Satellites page now shows the altitude, or why there is none.
- Fix: average and maximum speed show from the start of a recording instead of 0.0 for the first half minute.
- Maps: a man-overboard mark is named "MOB 15:05", so the name is no longer cut. The full name is in Places.
- Fix: with Extra large text the date and time in History stay on one line.
- Themes have clearer names, with a line about each: Retro LCD is now Classic LCD, Retro LCD Pro is Classic LCD Plus, Speed Gauge is Speedometer, Color Bands is Color Boxes and Color List is Neon. They look the same, and the theme you chose stays.
- New: today's sunrise and sunset on the first page, worked out on the phone without internet from your last position. Can be turned off in Settings → All other settings → Home page.
- New, only with the SportLover theme: your farthest and longest trip of each activity, at the top of the Summary page. Tap one to open it. Can be turned off in Settings → SportLover extras.

## v3.9.3
- New: the app tells you when a new version is out. It looks once a day when there is internet, never while recording. Each new version is announced only once; you can update then, or later in Settings → Updates. Only an urgent safety fix is announced again, once a week until you install it. The phone asks before it installs. Trips, waypoints and settings stay. The notice can be turned off there too.
- The app now has the internet permission, only for this check and the download. Nothing about you or your trips is sent. Everything else works without internet as before.
- Settings: a link to the developer's LinkedIn page, next to the version.

## v3.9.2
- New theme SportLover, for cycling: a white riding screen like a bike computer, with a map of your track and route on top, large plain numbers and the speed bar with average and maximum. Choose it in Settings → Appearance. The other themes look and work as before.
- Only with SportLover, each with its own switch under the theme list:
  - the next turn with its distance, and the one after it, on the riding screen;
  - arrows on the route;
  - an orange frame around the screen while the recording is paused, and a wide Resume button;
  - sound and voice for all turns, for sharp turns only, or for none.
- SportLover keeps its own choice of dashboard fields.
- Fix: on the Track page, "Track up" turned the map the wrong way round. This was so in all themes.

## v3.9.1
- New Home page: today's distance in large digits, a small ring that fills up to your daily goal, the last 7 days as bars, and START always on the screen. Tap the ring to set or change the goal. It follows the theme and the text size. Can be turned off in Settings → Features, then the old page comes back.
- The menu at the top is lighter: one line of words. On the riding screen it is as before.
- Navigate: the button to stop is fixed at the bottom of the screen on Compass, Track and Satellites, so there is no need to scroll for it. For a man-overboard mark it now says "End MOB". It still asks first, and the position stays in Places.

## v3.9
- History: the map of a saved trip can be moved and zoomed. Pinch, double tap or use − and +; when zoomed in, one finger moves it. "Full trip" shows all of it again. Can be turned off in Settings → Features.
- History: speed graph of a trip, by distance or by time, with the average speed. Touch it to see the speed, distance and time there, and the place on the map. Works for trips already saved. Can be turned off in Settings → Features.
- New: text size Normal, Large or Extra large in Settings → Appearance. With Extra large, "Auto" shows fewer fields on the dashboard with larger numbers.
- Fix: in the Sunlight theme the track of a saved trip is black instead of yellow on white.

## v3.8
- Following a route now works with the screen off while recording: turns, off route and arrival come with sound, vibration and voice. Can be turned off in Settings → Features.
- New off-route alert: sounds once after about 10 s farther than 50 m from the route (30, 50, 100 or 200 m in Settings → Features), and "Back on route" when you return. Can be turned off.
- Turn cues also come in wide bends, and stand-still knots in a recorded trip give fewer false turns. The cue comes earlier when you go faster.
- Navigate shows the next turn with its distance, and says when you are off the route or going against it.
- Fix: a route that ends where it starts no longer says "Arrived" at the start.
- Track page: "My position" is a small round button.
- Fix: long questions, for example "Stop going back to the MOB position?", are shown in full.

## v3.7.3
- Track page: move the map with one finger, and pinch to zoom around the place under your fingers. "My position" brings you back, "Full track" shows the whole track. Double tap to zoom in; double tap and drag to zoom with one hand. Settings → Features turns this off, or lets the page go back to your position by itself after 15 s (off at first).
- Track page: long tracks stay sharp when you zoom in.
- Fix: weak GPS fixes, for example indoors, no longer give false altitude and ascent. Altitude shows "--" until several fixes agree, and when there is no good fix for a minute. Trips already saved keep their old values.
- New: a reminder when a recording runs for 10 minutes without movement, with a Pause button in the notification. Can be turned off in Settings → Features.
- Fix: with the app open, the phone's pop-up notification no longer covers the alert banner. The notification is still in the list.
- Fix: with the MOB panel on the Compass page, the heading under the compass stays on the screen.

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
