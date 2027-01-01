# Earth Now 🌍

**Follow the sunrise and sunset around the world.**

Earth Now is a single-file, browser-based globe that ranks public webcam destinations by their next or most recent sunrise or sunset. It lets you discover which part of the Earth is approaching golden hour — without manually searching through camera directories.

## Try it

Download [`index.html`](./index.html) and open it in a browser, or use it on any static hosting service. No installation, build, account or paid API is required for the globe and calculations.

## Features

- Interactive rotating globe using real Natural Earth land data
- Real-time day/night visualization and solar-event ranking
- 12 destinations, with local clock and estimated sunrise/sunset times
- Sunrise / sunset filters and a time-simulation slider
- Direct links to the operators' public cameras

## Technical details

Everything runs in one self-contained HTML file: JavaScript, Canvas, CSS and embedded map data. No backend, CDN dependency, API key or paid API is required. The UI is currently Japanese.

## Limitations

- Solar event times are estimates, not a guarantee that a sunrise or sunset is visible.
- Cloud cover, camera direction and stream availability are not monitored.
- Some webcam sources provide periodically refreshed still images rather than live video.
- The optional USGS image and video viewer is experimental; in-page playback was not reliably verified. Use the source link if it fails.
- Changing the time slider simulates solar positions; it does not change the time of a live feed.

## Sources

- [Natural Earth](https://www.naturalearthdata.com/about/terms-of-use/): public-domain land polygons
- [NOAA solar position equations](https://gml.noaa.gov/grad/solcalc/solareqns.PDF): approximate astronomical calculations
- Public camera links are attributed individually in the app. Camera footage belongs to its respective operators; this project does not record, proxy or redistribute it.

## 日本語

世界の日の出・日の入りを自動で探す地球儀。HTML1枚、API課金なしで動作します。`index.html` をダウンロードしてブラウザで開いてください。実際の景色は配信元で確認できます。

Feedback and suggestions are welcome via [GitHub Issues](https://github.com/rireme33/earth-now/issues).

