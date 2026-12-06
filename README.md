# SimpleGlance Weather Widget (Open-Meteo)

![Widget on Fenix 6 Pro](store_assets/cover_500x500.png)

## About the app

SimpleGlance Weather is a clean, minimal weather widget for Garmin fenix watches.

- Live conditions for two places, where you are and a home location you set, switched with one button.
- Temperature, feels-like, high and low, rain and wind, plus an hourly and a 4-day forecast.
- A glance view showing both places at once, refreshed in the background.
- Weather from Open-Meteo; no account or key needed. Available in the Garmin Connect IQ Store.

## Get help

Questions, problems or ideas? Email **[mahoneyclanapps+simpleglance_weatherwidget@gmail.com](mailto:mahoneyclanapps+simpleglance_weatherwidget@gmail.com)**.

If you're reporting a problem, please include:

- what you were doing and what happened
- your watch model and its software version (on the watch: Settings → System → About)
- the app version (shown in the Connect IQ Store or the Garmin Connect app)
- a screenshot, if it helps

**Please note:** I'm a novice developer and make this app as a hobby, in my spare time. I'm happy to help and I read every message, but replies and fixes may take a while, and some problems may be beyond what I can fix.

The code is shared under the GPL-3.0 licence (see [Licence](#licence)), but I'm not taking code contributions; please send questions and ideas to the email above.

## Privacy

See the [privacy policy](PRIVACY.md).

---

# Technical details

A clean, minimal weather widget for Garmin Fenix watches. Displays live conditions for two locations — your current GPS position and a configurable home location — with a single button toggle between them. Home starts as Brisbane CBD; change it in the settings, or clear both values and the Home page mirrors your current GPS location.

| Current Conditions | Hourly Forecast | Daily Forecast | Glance |
|:---:|:---:|:---:|:---:|
| ![Current conditions](store_assets/preview_current_500x500.png) | ![Hourly forecast](store_assets/preview_hourly_500x500.png) | ![Daily forecast](store_assets/preview_daily_500x500.png) | ![Glance](store_assets/preview_glance_500x500.png) |

## Features

- Radial layout — temperature (top), rain (bottom-left), wind (bottom-right)
- Temperature, feels-like temperature, and today's high/low
- Wind speed, gust and compass direction (N, NE, …)
- Rainfall (current hour) and chance of rain
- Follows the watch's settings: °C or °F, km/h and mm or mph and inches (from the distance setting), 12- or 24-hour time
- **Hourly forecast** — weather icon, temperature, rain (mm), wind speed and direction for Now + 3 hours ahead
- **Daily forecast** — weather icon, high/low temperature and rain for Today + 4 days ahead
- Two-location toggle (GPS ↔ Home) with indicator dots showing active location
- **Glance view** — two-column strip showing GPS (left) and Home (right), the same order as the widget's dots, each with place name, current temperature and a condition word (with a coloured dot when it fits)
- Background refresh on a configurable interval (15 / 30 / 60 min)
- Offline cache — last known data shown instantly on launch; when a refresh fails, a "No connection · 14:05" line says how old the data on screen is
- No API key required — powered by [Open-Meteo](https://open-meteo.com) (free, no sign-up)

## Supported Devices

Fenix 6, Fenix 6 Pro, Fenix 6S, Fenix 6S Pro

## Navigation

| Button | Action |
|--------|--------|
| DOWN / UP | Next / previous page: Current Conditions → Hourly → Daily |
| SELECT | Toggle between GPS location and home location |
| MENU | Menu: **Refresh** (skipped if the data is newer than the refresh interval and you have not moved about 1 km), or **Set Home here** (saves your current position as Home, after a confirmation) |

The two dots at the bottom of every page show the active location: left dot = GPS, right dot = Home.

## Settings

| Setting | Default | Options |
|---------|---------|---------|
| Background Refresh Interval | 30 min | 15 / 30 / 60 min |
| Home Latitude | -27.4698 (Brisbane CBD) | Decimal degrees, −90 to 90 (e.g. -33.8688) |
| Home Longitude | 153.0251 (Brisbane CBD) | Decimal degrees, −180 to 180 (e.g. 151.2093) |

New installs start with Brisbane CBD as Home; updates keep whatever the watch already holds. While both values are blank, Home is not set and the Home page mirrors your GPS location. (Versions before 1.5.0 shipped preset coordinates; watches that still hold exactly that preset are also treated as "not set". Any other value, even nearby, counts as a real Home.) If a value is not a number, is out of range (latitude −90…90, longitude −180…180), or only one of the two is filled in, the Home page shows **Check Home settings in Garmin Connect** and no Home weather is fetched until it is fixed.

## Setting Home

**Use where you are now (on the watch, no typing):**
1. Stand at the place you want as Home and open the widget.
2. Press MENU (on most Fenix models, hold UP). The **Set Home here** line shows the position it will save, or "No GPS position yet" (step outside and wait for a fix).
3. Choose **Set Home here**, then **Yes**. The Home page opens with that place's weather, and the Garmin Connect app shows the new coordinates.

**Type coordinates (on the phone):**
1. In the **Garmin Connect app**: My Device → Apps & Widgets → SimpleGlance Weather Widget → Settings.
2. Enter Home Latitude and Home Longitude in decimal degrees. To find them, long-press the place in Google Maps or Apple Maps and copy the numbers it shows.
3. Save. The watch picks up the change within a few seconds.

To make Home follow you instead, clear both values; the Home page then mirrors your GPS location.

## Architecture

See [ARCHITECTURE.md](ARCHITECTURE.md) for how the widget, glance and background parts fit together. Security and privacy notes are in [SECURITY.md](SECURITY.md) and [PRIVACY.md](PRIVACY.md).

## Building

Requires the [Garmin Connect IQ SDK](https://developer.garmin.com/connect-iq/sdk/) (8.1+) and a developer key. Keep the key outside the repo (the examples use `~/.garmin_dev.der`).

```bash
# Build for the simulator / a Fenix 6 Pro
monkeyc -o bin/simpleglanceweather.prg -f monkey.jungle -y ~/.garmin_dev.der -d fenix6pro -w

# Build package for all devices (upload to Connect IQ Store)
monkeyc -o bin/simpleglanceweather.iq --package-app -f monkey.jungle -y ~/.garmin_dev.der -w

# Run the unit tests (opens the Connect IQ simulator)
connectiq &
monkeyc -o /tmp/simpleglance-test.prg -f monkey.jungle -y ~/.garmin_dev.der -d fenix6pro -w --unit-test
monkeydo /tmp/simpleglance-test.prg fenix6pro -t

# Generate API docs from the //! comments (output outside the repo)
monkeydoc -c private -f "$HOME/Library/Application Support/Garmin/ConnectIQ/Sdks/<your-sdk>/bin/api.mir" -o /tmp/simpleglance-doc source/*.mc source/test/*.mc
```

Before a store release, run the hand-test script in [docs/TESTING.md](docs/TESTING.md) on a real watch.

Or use the [VS Code Monkey C extension](https://marketplace.visualstudio.com/items?itemName=garmin.monkey-c).

## Data Source

Weather data provided by [Open-Meteo](https://open-meteo.com) — free, no API key required.
Reverse geocoding provided by [Nominatim / OpenStreetMap](https://nominatim.openstreetmap.org) — free, no API key required.

## Known issues

- After a Home change, Home is labelled "Home" until a place-name lookup succeeds.
- Hour and day labels use the watch's time zone, not the location's.
- The hourly page always uses daytime icons.
- Freezing drizzle and freezing rain (WMO codes 56, 57, 66, 67) show the ordinary rain icons; the icon set has no freezing icon.
- In °F, temperatures are converted from whole °C, so they can be up to 1 °F off.
- When Home changes from not set to set, the Home page shows the GPS data under the GPS name until the first Home reply arrives (usually a second or two).
- The "No connection" line and message only cover failures since the widget was opened; a failed background refresh is not shown.

## Licence

© 2026 Mahoneyclan. SimpleGlance is free software, released under the
[GNU General Public License v3.0](LICENSE) (GPL-3.0). You may share and change
it under that licence; it comes with no warranty.

The weather icons are the Met.no weathericons set, taken from
[BleachDev/Rainy](https://github.com/BleachDev/Rainy) and also licensed GPL-3.0.
The full source is at https://github.com/Mahoneyclan/simpleglance-weather-widget.

The store images (`store_assets/`, `image-generators/`) include a picture of a Garmin fēnix
watch. Garmin owns its product design and trademarks; those pictures are not covered by the GPL.
