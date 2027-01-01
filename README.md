# Earth Now 🌍

**Follow the sunrise and sunset around the world.**

Earth Now is a single-file, browser-based globe that ranks public webcam destinations by their next or most recent sunrise or sunset. It lets you discover which part of the Earth is approaching golden hour — without manually searching through camera directories.

## Try it

Open the [live demo on GitHub Pages](https://rireme33.github.io/earth-now/). Use HTTPS hosting for embedded video; local files may fail YouTube referrer checks. No installation, build, account or paid API is required for the globe and calculations.

## Features

- Interactive rotating globe using real Natural Earth land data
- Real-time day/night visualization and solar-event ranking
- 12 destinations, with local clock and estimated sunrise/sunset times
- Six TV modes: golden hour, sunrise, sunset, daytime, nighttime, and world tour
- Optional automatic channel switching every 30, 60, or 120 seconds; pause or skip whenever you like
- Time-simulation slider (pauses automatic touring)
- In-page YouTube embeds for 12 curated camera candidates, with source links and muted autoplay (subject to browser and provider availability)

## Technical details

Everything runs in one self-contained HTML file: JavaScript, Canvas, CSS and embedded map data. No backend, CDN dependency, API key or paid API is required. The UI is currently Japanese.

## Limitations

- Solar event times and day/night classification are estimates. With 12 cameras there may be no location in the requested time window; the interface identifies this and shows the closest candidates instead.
- Cloud cover, camera direction and stream availability are not monitored.
- Embeddability and live status are not individually guaranteed; this release uses Famelack's published camera metadata. Playback remains unverified in the current test browser. A stream may stop or become restricted.
- Location coordinates are approximate; the in-page player does not record or relay video.
- Changing the time slider simulates solar positions; it does not change the time of a live feed.

## Sources

- [Natural Earth](https://www.naturalearthdata.com/about/terms-of-use/): public-domain land polygons
- [NOAA solar position equations](https://gml.noaa.gov/grad/solcalc/solareqns.PDF): approximate astronomical calculations
- [Famelack Data](https://github.com/famelack/famelack-data) (MIT, Copyright (c) 2026 Famelack LLC): selected camera metadata; full upstream copyright and license notice included in `index.html`. The data license does not license third-party streams.
- Public camera links are attributed individually in the app. Camera footage belongs to its respective operators; this project does not record, proxy or redistribute it.

## 日本語

世界の日の出・日の入りを自動で探す地球儀。HTML1枚、API課金なしで動作します。[公開サイト](https://rireme33.github.io/earth-now/)で地球儀と埋め込みプレイヤーを試せます。朝焼け・夕焼け・昼景色・夜景・世界旅行を選び、自動巡回を開始すると一定間隔で選局します。配信状況によってはYouTubeでの確認が必要です。

Feedback and suggestions are welcome via [GitHub Issues](https://github.com/rireme33/earth-now/issues).

