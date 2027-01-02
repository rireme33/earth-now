# Earth Now 🌍

**Follow the sunrise and sunset around the world.**

Earth Now is a single-file, browser-based globe that ranks public webcam destinations by their next or most recent sunrise or sunset. It lets you discover which part of the Earth is approaching golden hour — without manually searching through camera directories.

## Try it

Open the [live demo on GitHub Pages](https://rireme33.github.io/earth-now/). Use HTTPS hosting for embedded video; local files may fail YouTube referrer checks. No installation, build, account or paid API is required for the globe and calculations.

## Features

- Interactive rotating globe using real Natural Earth land data
- Real-time day/night visualization and solar-event ranking
- 4 previously visually checked embeds by default (2 Port of Cams, 2 CouchTourist/IPCamLive), 5 additional official candidates in World mode, plus 11 experimental YouTube candidates (20 total)
- Six TV modes: golden hour, sunrise, sunset, daytime, nighttime, and world tour
- Optional automatic channel switching every 30, 60, or 120 seconds; pause or skip whenever you like
- Time-simulation slider (pauses automatic touring)
- In-page Port of Cams and CouchTourist players. Select '世界版（試験を含む）' for nine official embeds across the US, UK, Japan, Norway, Italy and New Zealand, or '全候補（試験）' for all 20 candidates. Video and updated-image candidates are labeled separately.
- YouTube IFrame Player API error detection and automatic skipping during tour mode, plus in-page retry. No forced external navigation.

## Technical details

Everything runs in one self-contained HTML file: JavaScript, Canvas, CSS and embedded map data. No backend or paid API key is required. Video playback depends on third-party embedded players; the optional YouTube mode loads the free IFrame Player API. The UI is currently Japanese.

## Limitations

- Solar event times and day/night classification are estimates. With only 4 default cameras there may be no location in the requested time window; the interface identifies this and shows the closest candidates instead.
- Cloud cover and camera direction are not monitored. Cross-origin provider iframes do not expose playback health to Earth Now; YouTube callbacks report player errors, not whether content is truly live.
- Port of Cams' two operator-owned embeds displayed imagery in previous testing. On 2027-01-02 CouchTourist/IPCamLive's Hays and St Michael’s Mount embeds displayed actual camera imagery in the provider preview; Cornwall was dark and rainy. Full continuous playback is not guaranteed. Availability remains dependent on provider and network. The five new official embed candidates (Mount Fuji, Shirakawa-go, Tromsø Harbour, Venice Grand Canal and Milford Sound) have published embed codes; successful video playback and image freshness have not been verified. Shirakawa-go and Milford Sound are updated-image candidates, not video. Experimental YouTube entries may show archives, errors or stop.
- Location coordinates are approximate; the in-page player does not record or relay video.
- Changing the time slider simulates solar positions; it does not change the time of a live feed.

## Sources

- [Natural Earth](https://www.naturalearthdata.com/about/terms-of-use/): public-domain land polygons
- [NOAA solar position equations](https://gml.noaa.gov/grad/solcalc/solareqns.PDF): approximate astronomical calculations
- [Port of Cams](https://portofcams.com/embed/): two operator-owned cameras and five additional official embed candidates, using their published code with required credits retained.
- [CouchTourist](https://couchtourist.com/embed/): official published embeds for Hays and St Michael’s Mount, with credit retained.
- [Famelack Data](https://github.com/famelack/famelack-data) (MIT, Copyright (c) 2026 Famelack LLC): selected camera metadata; full upstream copyright and license notice included in `index.html`. The data license does not license third-party streams.
- Public camera links are attributed individually in the app. Camera footage belongs to its respective operators; this project does not record, proxy or redistribute it.

## 日本語

世界の日の出・日の入りを自動で探す地球儀。HTML1枚、API課金なしで動作します。[公開サイト](https://rireme33.github.io/earth-now/)で地球儀と埋め込みプレイヤーを試せます。朝焼け・夕焼け・昼景色・夜景・世界旅行を選び、自動巡回を開始すると一定間隔で選局します。初期設定は過去に画像表示を確認した4地点。世界版（試験を含む）では9地点、全候補（試験）では20地点を選局できます。映像が見えないボタンで現在の候補をスキップできます。追加の公式埋め込みは再生未確認で、更新画像も含みます。配信停止や接続障害による再生不能はあり得ます。

Feedback and suggestions are welcome via [GitHub Issues](https://github.com/rireme33/earth-now/issues).

