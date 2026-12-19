# Tacx Route Rider

A single-page web app for riding routes on a Tacx smart trainer from an Android tablet or phone. It reads power, cadence and speed over Bluetooth, and sets the trainer's resistance from the gradient of the route you are riding.

There is no build step. The app is `index.html`, plus a few small files that let you install it on your device (see below).

## What it does

- Connects to a Tacx trainer over Bluetooth and shows live power, cadence and speed
- Sets the road gradient (simulation mode) or a target power (ERG mode)
- Loads routes from GPX files, with an elevation profile and a topographic map
- Looks up elevation automatically for GPX files that have none
- Runs structured workouts in ERG mode, such as a warm-up, 5 × 4 minutes at 250 W and a cool-down, with a countdown, beeps and a full-screen target display
- Shows the climbs on a route, marks them on the elevation graph, and tells you what is coming ("Cat 4 climb in 1.2 km: 1.9 km at 5.0%, 97 m gain")
- Lets you ride against an earlier ride on the same route, with a ghost marker on the graph and maps and a live "you're 40 s ahead" readout
- Shows weekly totals, best efforts and an FTP estimate, and a page for each ride with power, cadence and heart rate charts
- Makes one compressed backup of everything and shares it from the tablet to email or cloud storage, with a reminder when it has been a while
- Remembers the routes you load or plan, opens on the last one you rode, and lets you pick any saved route from a list
- Lets you plan a new route by tapping on a map, following roads and paths that suit bikes
- Moves you along the route at a speed calculated from your power, the road's gradient, your weights, rolling resistance and air drag (or, if you turn that off in Settings, at the speed the trainer reports), and sends the gradient ahead of you to the trainer, eased so it never jumps
- Keeps a record for each rider: a gradient scale, rider weight and bike weight, plus a history of rides
- Exports rides as FIT files (virtual rides) and as CSV, and backs up all records
- Has a full-screen ride display with large numbers over the map and elevation graph
- Shows real street-level photos from Mapillary along the route as you ride, in a Street mode on the ride screen
- Has an optional 3D view with real terrain, 3D buildings, roads, relief shading, vineyards and orchards, forest texture, and a sky, seen from a camera that follows you along the route
- Smooths the power you see over a few seconds, and can colour it by training zone from the rider's FTP
- Pauses the clock automatically when you stop pedalling
- Shows the energy used on the ride in kilojoules (for cycling, kilocalories burned is about the same number), and saves it with the ride
- Shows heart rate from a Bluetooth heart rate strap and saves it with the ride
- Works in kilometres or miles
- Reconnects to the trainer by itself if Bluetooth drops, and carries on with the ride
- Saves a ride in progress every 30 seconds, and recovers it if the app stops
- Can be installed on the home screen and opened full screen like an app
- Has an **Appearance** panel to change the size, colour and opacity of the ride screen numbers, the 3D camera, and which scenery is shown

## What you need

| Item | Notes |
| --- | --- |
| **Browser** | Chrome on Android. Web Bluetooth is not available in Firefox or Safari. |
| **Hosting over HTTPS** | Web Bluetooth only works on secure pages. GitHub Pages works. A plain `http://` address on your home network does not. |
| **Heart rate strap (optional)** | Any strap that uses the standard Bluetooth heart rate service. |
| **Trainer** | Developed and tested with a Tacx Flux. It uses the Tacx FE-C over Bluetooth service (`6e40fec1-b5a3-f393-e0a9-e50e24dcca9e`). Other Tacx trainers that offer this service may work. Trainers that only offer the standard FTMS service are not supported. |
| **Internet** | Needed for map tiles, route planning, elevation lookup and the 3D view. Trainer control and the elevation profile of an already loaded route do not need it. |
| **WebGL** | Needed only for the 3D view. |

## Setting it up

1. Create a public repository on GitHub and upload all of these files to the main folder: `index.html`, `manifest.webmanifest`, `sw.js`, `icon-192.png`, `icon-512.png` and `icon-maskable-512.png`. The names must match exactly.
2. In the repository, open **Settings > Pages**, set the source to **Deploy from a branch**, choose the `main` branch and the `/ (root)` folder, and save.
3. After a minute or two, GitHub shows the address of your page, such as `https://yourusername.github.io/your-repo/`.
4. Open that address in Chrome on your Android device.

**Installing as an app:** press **Install app** at the top of the page. If Chrome is ready, it asks to install. If not, the page checks that all the files above are on GitHub and tells you what is missing, or points you to Chrome's menu, where you choose **Install app** or **Add to Home screen**. The button disappears once the app is installed. It then opens full screen without the address bar. Installed or not, the page fetches the newest files each time you open it while online.

To see a new version after you update the files, add something like `?v=2` to the end of the address, or clear only the cached files in Chrome. Do not clear site data, because that also deletes your riders and rides.

## Using it

The page has five tabs. **Ride** holds the live numbers, the controls, the workout card, the elevation graph and the map. **Routes** has your saved routes, loading a GPX file and the route planner. **Workouts** is where you build and choose structured workouts. **History** has your rides, and **Settings** has the rider, riding settings and the log. The rider is chosen at the top of every page, and a light next to **Trainer** shows whether the trainer is connected. On a wide screen the Ride tab has two columns.

**First ride**

1. Close Zwift or any other app that is connected to the trainer.
2. Wake the trainer by pedalling, then press **Connect to trainer** and pick it in the pop-up.
3. Add a rider with **New rider**, then set the rider's gradient scale and weights.
4. Choose a route (see below), press **Start ride**, and pedal.
5. Press **Finish & save** when you are done, or let it save itself at the end of the route.

**Structured workouts**

Open the **Workouts** tab. Four starter workouts are provided, including *Warm-up, 5 × 4 min at 250 W, cool-down*. They are yours to edit, copy or delete.

- **Building one:** a workout is a list of steps and repeats. A step has a name, a time (mm:ss, or just minutes) and a target power. Give it a second target to make it a ramp, for example a warm-up from 100 W to 180 W. A repeat has a number of times, a work part and a rest part (set the rest time to 0 for none). Use the arrows to reorder and the cross to remove. Targets are in watts, or in % of the rider's FTP, which suits sharing a workout between riders. Switching the unit converts the numbers using the FTP.
- **Running one:** pick it under **Workout** on the Ride tab and press **Start workout** (it also starts the ride). The trainer holds each target power (ERG mode) instead of following the road, and a ramp changes the target smoothly through the step. The card shows the step, the target, how close you are (green, amber or red), a countdown, what is next, and the whole workout with your progress. **Skip step** jumps ahead and **Stop workout** hands the trainer back to the route.
- **Sound:** short beeps in the last three seconds of each step, a longer beep at every change, and a triple beep at the end. The tablet also vibrates if it can. Turn this off in **Riding settings**. Sound needs a tap on the page first, which pressing Start workout provides.
- **Ride screen:** the target power and the countdown appear in large type in the middle, with the next step beneath the graph, and a **Skip step** button.
- **Clock:** the workout runs on the ride's moving time, so it waits when you stop pedalling or pause. After a pause, the target is sent again. A ride started from a workout is saved with the workout's name, in the CSV too.

**Street photos**

Press **Street** on the ride screen (next to **3D**) to see real photos of the road, from Mapillary, instead of the map. Press **Map** to go back.

- **Setting up:** the photos are free, but Mapillary needs a free token. Sign in at mapillary.com, open the Developers page, register an application, and copy its *Client Token* (it starts with `MLY|`). Paste it in **Settings, Street photos** and press **Check it**. The token stays on the device and is not included in backups.
- **How it works:** the page looks up where the photos are up to 1.5 km ahead, picks photos closely spaced along the route (set **Street photos** in Settings: most, many, normal or few), and blends from one photo to the next (this can be turned off) that faces your way, and downloads them before you get there. It starts on the first stretch as soon as a route is loaded. It uses 512-pixel images to load quickly, and prefers photos from one capture. This is a series of photos, not video. The **Log** in Settings shows how long searches and slow photos take. A small map in the bottom-left corner shows where you are, with north up and an arrow for your direction. Tap it to make it bigger, or choose its size (or turn it off) in Settings.
- **What you may see:** "No Mapillary photos on this stretch" where nobody has captured the road, or "No photo facing your way" where the photos only face the opposite direction. Coverage varies a lot from place to place. At the moment only ordinary photos are used, not 360-degree panoramas.
- **Coverage check:** on the Ride tab, press **Check street photo coverage** under the elevation graph. The page scans the loaded route, in small parts, and reports how much of it has photos facing your way, how much only has photos facing the wrong way, how much only has 360° panoramas (which it cannot show yet), and how much has none, plus the longest stretch without usable photos. It also draws a strip along the bottom of the elevation graph, on the Ride tab and the ride screen: green for photos facing your way, amber for the wrong way, blue for 360° only, grey for none. The result is kept with a saved route, so it is there when you load the route again. Check again after a while, because coverage grows.
- **Licence:** Mapillary photos are shared under CC BY-SA, and the page shows the credit "Photo: Mapillary, CC BY-SA, by @contributor" on screen. The page asks for small areas only, as Mapillary's terms ask, and does not keep the photos.

**Climbs and the ghost**

- **Climbs:** the page finds the climbs on the route (a rise of at least 20 m, 400 m long and 2.5% on average) and draws them as white lines with a flag on each summit, on the Ride tab and the ride screen. It tells you what is coming, and on a climb how far and how much is left. Bigger climbs get a category from their length times their average gradient, from Cat 4 up to HC.
- **Ghost rider:** under **Ride against**, pick an earlier ride on the same route, from any rider. A grey marker rides it again on the graph and the maps, and the page shows how many seconds ahead or behind you are. In the history, **Ghost** loads that ride's route and sets it as the ghost. Only rides recorded since the second-by-second data was saved can be used, and the ghost compares moving time, so auto-pauses do not count against you.

**Routes**

- **Demo route:** built in, with a few climbs. It has no map coordinates, so the map and 3D view are not available for it.
- **Load GPX file:** pick a GPX file from your device. If it has no elevation, the page looks it up online.
- **Saved routes:** every route you load or plan is kept on the device (the 25 most recent). The page opens on the last route you used, and the **Saved routes** list switches to another. **Delete route** removes one from the list but keeps your ride history. In the ride history, **Ride again** loads the route of a past ride.
- **Plan a route:** open the section, search for a place, and tap the map to add points. Leave **Follow roads** ticked to snap to bike-friendly roads. Press **Ride this route** to ride it, or **Download GPX** to keep it.

**Riding settings**

Open **Riding settings** on the main page.

- **Units:** kilometres, km/h, metres and kg, or miles, mph, feet and lb. Weights are shown in your units and stored in kg. CSV exports stay in metric.
- **Auto-pause:** after about 3 seconds without moving, the ride clock and the saved data stop until you pedal again. The trainer keeps its resistance.
- **Power smoothing:** the power on screen is averaged over 0 to 10 seconds (3 by default). Saved rides keep the raw power.
- **Power zones:** set the rider's **FTP** (in watts) with the other rider settings. The power number is then coloured by zone, Z1 to Z7 on the usual percentages of FTP, and shows the zone and percentage. An FTP of 0 turns zones off.
- **Energy:** the main page and the ride screen show kilojoules so far. It is the sum of your power over the ride, counted only while the clock runs, and it is saved in the history, the CSV and the FIT file.
- **Heart rate:** press **Heart rate** at the top and pick the strap. It shows on the main screen and the ride screen, is saved with the ride (average and maximum, and in the FIT file), and reconnects by itself if it drops. Press the button again to disconnect.

**Rider settings**

- **Gradient scale:** a percentage applied to every gradient before it goes to the trainer. At 75%, a 10% climb is sent as 7.5%.
- **Rider and bike weight:** sent to the trainer when a ride starts, so that the virtual speed matches the rider.

**Ride screen**

Press **Ride screen** for a full-screen display. It shows power, cadence, gradient and speed over the map, and distance, distance to go and time over the elevation graph. Start/Pause, Finish & save and Exit are on screen. Press **3D** to switch the map to the 3D view and **2D** to switch back. In 3D, the **Topo** button switches to a lighter topographic map without buildings, and **Detailed** switches back.

**Ride history**

The **History** tab starts with **weekly totals** for the selected rider (rides, time, distance, climb, energy and average power for each of the last 12 weeks, with a bar chart of riding time) and their **best efforts** (best power over 5 seconds, 1, 5, 20 and 60 minutes, with W/kg and the date).

- **FTP estimate:** 95% of the best 20 minutes. A button sets it as the rider's FTP. It is only a good guide if that effort was all out, as in an FTP test.
- **Ride list:** each saved ride has **Analyse**, **Ride again**, **Ghost**, **FIT** and **Delete** buttons. **Export rides (CSV)** saves the table for the selected rider.
- **Analyse** opens a page for that ride: power, cadence and heart rate charts over time (touch or move over a chart to read the values at that moment, and choose how much to smooth the power), normalised power, average and maximum power, W/kg, energy, average heart rate, the best efforts in that ride, and, when the rider has an FTP, intensity, training load (TSS) and time in each power zone. Rides saved before the second-by-second data was kept cannot be analysed.

**Appearance panel**

On the ride screen, press **Appearance** to open the panel. Changes apply straight away.

- **Top and bottom numbers:** size, opacity and colour, a separate colour for power, and a switch for colouring the gradient by steepness. The **Default**, **Night** and **High contrast** presets set these in one go.
- **3D camera:** tilt, zoom, how far ahead the camera looks, where the rider sits on screen, how fast the camera turns, and how much the hills are exaggerated.
- **3D scenery:** switches for buildings, vineyards and orchards, forest texture and relief shading, and an experimental switch for 3D trees beside the road.

These settings are saved on the device and are the same for every rider. **Reset all** returns everything to the defaults.

**Connection and recovery**

- If Bluetooth drops, the page tries to reconnect for about a minute. A ride that was running resumes where it stopped, and the ride screen shows a banner meanwhile. Pressing **Disconnect** turns this off.
- While you ride, a checkpoint is saved every 30 seconds. If the app stops or the tablet restarts, the unfinished ride is saved to the rider's history the next time you open the page, with a notice and a **Delete it** button.

## Where your data is kept

Everything is stored in the browser on the device you use (local storage). Nothing is sent to a server of mine, and there is no account.

- Clearing Chrome's site data deletes everything the app has stored, so make a backup now and then (see below). The page reminds you if you have rides and it has been over 30 days, or you have never made one.
- Browsers allow a page to keep only a limited amount of data, roughly 5 million characters. Second-by-second ride data is the biggest part, about 150 KB per hour. **Settings** shows how much is in use. Delete old rides you no longer need, or keep them in a backup file.

**Backup and restore**

In **Settings**, **Backup and restore** makes one file with everything: riders and rides, the second-by-second data (you can leave it out to make the file much smaller), saved routes, workouts, your settings and your appearance choices. The file is compressed, and a typical hour of riding takes well under 100 KB.

- **Share backup** opens the tablet's share sheet, so you can send the file to your email, or save it to Drive, Dropbox or any other app. If the tablet cannot share it, the file is saved to your Downloads folder instead, and the page says so.
- **Save to Downloads** just saves the file.
- **Restore from a backup file** reads a file made by this page (compressed or plain, and older riders-only backups too) and asks what to do. **Add to this device** keeps what is here and adds anything missing, with no duplicates. On an empty device it also restores your settings and workouts. **Replace everything** makes the device match the file exactly, after a confirmation. If the browser's storage fills up part-way, the page says how many items were skipped.
- Per-second ride data uses roughly 150 KB per hour of riding.

## Online services used

The page calls these free services from your browser. They are meant for light, personal use.

| Purpose | Service |
| --- | --- |
| Topographic map tiles | OpenTopoMap |
| Street map tiles | OpenStreetMap |
| Elevation lookup | Open-Meteo Elevation API (Copernicus DEM, about 90 m resolution) |
| Bike routing when planning | OpenStreetMap bike router at routing.openstreetmap.de |
| Place search | Nominatim (OpenStreetMap) |
| Street-level photos (optional, needs a free token) | Mapillary |
| 3D map, buildings and roads | OpenFreeMap (Liberty style) |
| 3D terrain | AWS terrain tiles (Tilezen) |
| Map libraries | Leaflet (cdnjs) and MapLibre GL JS (jsDelivr) |

Elevation from a terrain model smooths out small bumps, bridges and tunnels. A file recorded with a GPS device will generally be more accurate than a looked-up one.

## How it talks to the trainer

The page uses the Tacx FE-C over Bluetooth service.

- **Reads:** data page `0x10` (speed) and `0x19` (cadence and power).
- **Writes:** page `0x33` (track resistance, the gradient), `0x31` (target power) and `0x37` (rider and bike weight).

## Known issues and to do

- Very large GPX files, such as one of about 7.6 MB, still fail with a "maximum call stack size exceeded" error. A first fix was not enough.
- FIT export has been checked with a standard FIT reader, but I have not yet confirmed an upload to Strava or Garmin Connect.
- The 3D view has not yet been tried on a trainer ride. It needs WebGL, which some browsers, including some on a Raspberry Pi, do not provide.
- The **3D trees** switch is experimental. Trees are only placed beside the road where the map shows forest, and they may appear late or not at all. The forest texture is the more reliable way to show woodland.
- Planned: a ride-along video mode that plays a filmed route in step with your speed.

## Credits and licences

- Map data is by [OpenStreetMap contributors](https://www.openstreetmap.org/copyright). OpenTopoMap is licensed CC-BY-SA.
- Elevation data is Copernicus DEM, served by [Open-Meteo.com](https://open-meteo.com/).
- The 3D map uses [OpenFreeMap](https://openfreemap.org/) vector tiles, built from OpenStreetMap data, and [Tilezen](https://github.com/tilezen/joerd/blob/master/docs/attribution.md) elevation tiles.
- Street photos are from [Mapillary](https://www.mapillary.com) contributors, under CC BY-SA.
- Maps are drawn with [Leaflet](https://leafletjs.com/) and [MapLibre GL JS](https://maplibre.org/).

This project does not yet have a licence. Add a `LICENSE` file if you intend to share or reuse it.

## Other trainers

Tacx trainers connect through their FE-C service as before. Other smart trainers can connect if they offer the standard Bluetooth Fitness Machine Service (FTMS). FTMS support follows the standard but has not yet been tried on a real trainer.
