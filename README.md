**DXplus** adds EU/NA/VK-ZL, regional weights, weakest-region site ranking, setup sensitivity, optional ridge diffraction and reflection area models, and NEC export and comparison. The NEC folder is optional for web deployment. See [the guide](DXplus.ko.md).

# Chichijima DX Site Analyzer

## DX and local terrain

The profile buttons cover 500 m, 2 km, 10 km and 20 km. Fine source data are sampled at 5 or 10 m within the first 500 m where available. The site grid stays unchanged. DX uses EU, NA, VK/ZL, SA and AF equally. JA remains selectable separately. Re-export offline maps to include the new model and local elevations.

The dipole model normalizes the free-space radiated power across apex angles. It evaluates complex incident and direct fields separately before summing each polarization. Predictions have not been calibrated against measured site gain. See the [model review in Korean](DX-model-review.ko.md).

## Field edition

- On phones, choose Filters above the map. Swipe up or tap the summary to open all tabs. Swipe down to collapse. On desktops the map stays beside the analysis tabs. The overview uses two columns from 1200 px.
- Add up to five sites. Scores are recomputed with the same antenna, targets, elevation window and weights. Delta is relative to the best valid site. The horizon column uses the highest horizon among the representative bearings. All compared sites must be in the current calculation area.
- Setup scans symmetric inverted Vs on level ground. Mast heights advance from the minimum in 0.5 m steps. Apex angles run from the minimum to 179° and axes from 0° to 179°, both in 1° steps. For a flat dipole use the axis-only tool.
- With height H, arm L and apex A, each straight extension needs H / cos(A/2) − L and the full span is 2H tan(A/2). Reserve rope for knots. Applying the result fixes the physical arm and rope lengths. Clear the arm to resume automatic sizing. The gain model assumes resonance on each band.
- 3D view uses the main band. Set a fixed wire bearing for an installed dipole. A blank bearing assumes broadside in each direction. The upper surface shows model gain in dBi. Its size does not indicate reach. Vertical exaggeration only affects the terrain display.
- Load terrain online before saving an offline HTML file. It includes merged elevations, site coordinates, analysis settings and a space weather snapshot. Open the file in a browser and test in airplane mode before travel. Only the saved area is available. Backgrounds use hillshade. No street or aerial tiles are downloaded for offline use.

A free, open-source tool for amateur radio operators planning to operate from Chichijima (Ogasawara Islands, JD1). It shows how the local terrain helps or hurts each DX direction, and adds that terrain effect to a VOACAP-style propagation wheel.

- Targets: EU, EU long path, NA, NA long path, JA, VK/ZL, SA, AF, the five-region DX average (EU, NA, VK/ZL, SA, AF), the EU/NA average, and all directions
- Nine heatmaps
  - **Multi-band low-angle gain** combines the selected bands using a weighted mean in dBi.
  - **Low-angle absolute gain (dBi)** by default averages the 3°, 4° and 5° dBi values at each target’s center bearing. Combined targets average their regions equally. The 360° option samples every 10°. Blue is negative, white is zero and red is positive. Automatic limits use each sign’s 99th percentile magnitude rounded up (minimum 2). Disable auto for fixed ±12 dBi. The table still averages each sector and its configured angle range.
  - terrain gain versus flat ground
  - vertical versus horizontal (blue = vertical better, red = horizontal better); fixed ±8 dB scale shared with direction A/B
  - horizon angle: how high the terrain blocks the target sector
  - direction coverage: how many of the shown directions beat flat ground
  - two directions A vs B: which of two targets the terrain favours
  - best dipole height: lowest of 5/10/15/20 m that comes within 1 dB of the best height
  - seawater effect on a vertical: gain over the same site with the sea replaced by land
- Up to five suggested points are numbered and listed after refining promising areas on the native 20 m analysis grid. When the two highest terrain-gain or seawater-effect scores differ by less than 1 dB, the app labels the result as a close comparison.
- Antennas: ground-mounted 1/4λ vertical, elevated 1/4λ ground plane, inverted-L (vertical and horizontal lengths set by you), horizontal dipole, inverted-V dipole, 2–5 element Yagi or a custom gain
- Dipole wire-axis bearings are measured from true north. 0° is north–south and 90° is east–west. Leave the axis blank to evaluate either dipole broadside toward each target. For an inverted-V, set the feed-point height and included apex angle (90–180°). At 180°, the model is equivalent to a horizontal dipole on the same axis. The same geometry applies to the map, the A/B comparison and the propagation wheel.
- At the selected point: skyline, takeoff profile (500 m, 2, 10 or 20 km) with angle labels and horizon-obstacle distance, elevation pattern, absolute and relative gain table (dBi and Δ), and direction wedges on the map scaled by absolute gain (dBi) or by the change versus flat ground (dB). The table gives center-bearing and maximum sector horizon angles at the selected antenna height. The site summary includes center-bearing gain at 3–5° and the lower tenth percentile of sector terrain gain. Tap a row to switch targets, or hover over a map wedge (tap on touchscreens) to inspect its elevation pattern.
- Pin a point as A and compare every direction with the point you select next
- Save the map, the selected point and the gain table as one PNG image
- Propagation wheels for every target, with sunrise and sunset ticks for your site and the far end (grey line), 24 hours × 160 m to 6 m, using SFI, K and A (live from NOAA SWPC when reachable), with power and mode set in the wheel section
- Jump by coordinates or Maidenhead grid (e.g. `QL17cb`), or pick a peak, lookout, beach or cape from the list (62 places from GSI annotations)
- Settings: which directions to show, Yagi or extra TX gain, far-end antenna gain, ground type, manual takeoff angles or a looser angle range that includes one more hop, sea-level threshold, coastline overlay, bands shown
- Viewed tiles can be kept in your browser for use where the connection is poor (elevation from the stored copy first; map tiles from GSI first)
- The page address keeps the selected point, band, target and antenna geometry
- Japanese (default), English and Korean interface; works on phones; one HTML file with no install

**The code is completely free.** You may use, copy, modify, share and sell it, for any purpose, without asking. The only condition is the short MIT notice (see [LICENSE](LICENSE)). **No map data is built into the file.** Maps, aerial photos and primary elevation data are loaded from the Geospatial Information Authority of Japan (GSI). AWS Terrain Tiles fill gaps in the DEM10B coverage, including open water. Neither data source is bundled. GSI's credit requirement is explained below.

---

## How to use

1. Open `index.html` in a current browser (Chrome, Edge, Safari, Firefox). No installation and no account are needed. An internet connection is required, because maps and elevation data are requested from GSI and AWS.
2. Pick band, antenna and target above the map. Power and mode are in the propagation card; the default is 50 W CW.
3. Tap the map or choose a point from the list. Save your own candidate sites with "Save this point" (stored only in your browser).

To put it online for others, upload the HTML file to any static host. With GitHub Pages: create a public repository, add the file renamed to `index.html` plus README.md and LICENSE, then turn on Pages under Settings → Pages (branch `main`, folder `/`).

## Licence

| Part | Owner | Terms |
|---|---|---|
| Program code (HTML, CSS, JavaScript, propagation and terrain models) | DS1TUW and contributors | MIT License: free for any use, including commercial, with no warranty |
| Maps, aerial photos and elevation tiles shown by the app (loaded live, not included) | Geospatial Information Authority of Japan (GSI) | GSI Content Terms of Use: attribution required |
| Fallback elevation tiles (loaded live) | AWS Terrain Tiles (Mapzen/Tilezen, SRTM, NOAA and others) | [Data-source attribution](https://github.com/tilezen/joerd/blob/master/docs/attribution.md) |
| Space-weather values fetched at run time | NOAA Space Weather Prediction Center | US Government data; not stored in the file |

No third-party code libraries or fonts are bundled. "VOACAP" is mentioned only to describe the style of the chart. This project does not contain VOACAP code and is not affiliated with it.

## Data credits and conditions (GSI)

Source: Geospatial Information Authority of Japan (国土地理院), GSI tiles (地理院タイル): elevation tiles DEM10B, seamless aerial photos, standard map and annotations. https://maps.gsi.go.jp/development/ichiran.html

**This app was created by processing GSI tiles** (reprojection, cropping, hillshading and terrain analysis). It was not made or endorsed by GSI.

Maps and photos are loaded in real time from GSI's tile servers and are not stored in this repository or in the HTML file. GSI states that websites and software that read GSI tiles from its servers in real time may use them with attribution only, and need no application.

What this means for anyone who uses or redistributes the app:

- **Keep the credit.** GSI asks that the source always be shown while its maps are on screen. If you edit or process the content, say so separately, and do not present the result as if GSI made it. The app shows this credit in the map corner and in the Data section. Please do not remove it.
- **Keep the tiles live.** If you change the app so that it bundles copies of GSI map, photo or elevation images, that copy may need a (free) approval from GSI under the Survey Act (測量法). The live-loading design avoids this.
- **Be gentle with GSI's servers.** The app loads only the tiles needed for Chichijima and caps the number of map tiles it requests at once. The optional tile store keeps only tiles you have already viewed, inside your own browser, and map tiles are always fetched from GSI first. There is no bulk download. Please keep it that way.
- Point positions in the app reference GSI annotations. Peaks are nudged to the local maximum of the live elevation data within 60 m, other places to the nearest land cell.

This is not legal advice. Check GSI's current rules if you change how the data is used: https://www.gsi.go.jp/LAW/2930-index.html

## Model limits

- Terrain: the same direct-plus-reflected field model as the Korea DX Site Analyzer. It uses a valid specular reflection off a terrain facet, polarization-specific ground or seawater Fresnel coefficients, and ITU-R P.526 single-edge diffraction attenuation for the direct ray. The reflection geometry follows the sloped-facet approach suggested by Dominique, F6EPY. The model omits diffraction phase and additional reflected paths.
- Terrain coverage: the primary data are GSI DEM10B at zoom 14, resampled to a 20 m analysis grid in the fixed 18 × 21 km area. The AWS Terrarium tiles at zoom 12 are coarser and supply elevation where GSI is unavailable. The app identifies fallback cells at a selected point and shows cells missing both datasets in gray. Outside the fixed box, the profile assumes open ocean. This can omit isolated outlying terrain and the fallback can shift the apparent coastline.
- Dipoles use a resonant, center-fed half-wave wire with sinusoidal current. The model evaluates horizontal and vertical components and uses the feed-point height for terrain interaction. It does not model matching losses or actual wire-tip clearance on sloping ground.
- Inverted-L: radiation is split between a vertical and a horizontal part in proportion to the squared standing-wave current on each part. This is a rough estimate, not a NEC model. The elevated ground plane is modelled with a fixed 0.5 dB radial loss.
- Takeoff-angle bands use the lowest-order F2 mode (fewest hops, each at most 4,000 km) across F2 heights of 250–350 km, with 1° below and 2° above. The loose option extends the top of the band to the angle of a mode with one more hop. You can also override them per band and target in Settings.
- Propagation: a simplified model inspired by VOACAP: foF2 by hour and season, D-layer absorption, auroral absorption that grows with K, ITU-R P.372 noise. Long path assumes chordal hops in mid-path. Sporadic-E and atmospheric noise are not modelled. The wheel can display the selected date in UTC or JST. A historical or future date still uses the space-weather inputs shown in the settings.

## Contributing

Issues and pull requests are welcome. Ideas: other islands, a proper VOACAP back end, better noise models. By contributing you agree that your code is released under the MIT License.

---

## 日本語

アマチュア無線の父島（JD1）運用向けの、無料・オープンソースの地形と伝搬の解析ツールです。**プログラムは MIT ライセンスで、商用を含めて自由に利用・改変・再配布できます。** 地図・標高・写真・注記のデータは国土地理院のコンテンツです。

- **データは内蔵していません:** 地図・写真・標高は国土地理院のサーバーから読み込みます。地理院DEM10Bの欠損はAWS Terrain Tilesで補完します。
- **出典表示:** 「出典：地理院タイル」の表示を消さないでください。

本アプリは国土地理院が作成したものではありません。

## 한국어

일본 오가사와라 치치지마(JD1)에서 운용할 햄을 위한 무료 오픈소스 지형·전파 분석 도구입니다. **프로그램 코드는 MIT 라이선스라서 상업적 이용을 포함해 누구나 자유롭게 쓰고, 고치고, 배포할 수 있습니다.** 지도·표고·항공사진·지명 데이터는 일본 국토지리원 자료입니다.

- **지도 데이터를 내장하지 않습니다:** 지도·항공사진·표고는 일본 국토지리원 서버에서 제공되며, DEM10B 결측은 AWS Terrain Tiles로 보완합니다. 두 자료 모두 파일에 포함하지 않습니다.
- **출처 표기:** 화면의 "出典：地理院タイル" 표기를 지우지 말아 주세요.

## Field planning

- Select either low-angle heatmap. Use presets or enter a range within 0–85°. Both endpoints are included, with up to 11 equally spaced samples. Multi-band defaults to equal weights on 20/17/15/12/10 m. Zero skips a band. This is a planning score averaged in dBi. The table and layout use the main band.
- Choose a dipole or inverted V and select land. Search wire bearings 0–179° in 1° steps for the highest mean gain. Apply the result to recalculate the map. The bearing runs along the wire. For directional comparisons enter a fixed axis.
- Blank arm length uses 75 / MHz metres. Length overrides only affect geometry. The footprint assumes level terrain and both ropes fully extended. Provide supports where the wire changes direction. For a straight continuation of an inverted V use the inline rope length per side, allowing extra for knots. Positions refer to the centre of the selected terrain cell. Verify all distances on site. Use ⤢ to exit.
- Once terrain has loaded, open map display settings to import an Esri ASCII Grid (.asc) with WGS84 longitude/latitude in degrees, square cells and heights in metres. Reproject other inputs first. Maximum 50 MB and 6 million values. Cell centres sample the source on a 20 m grid. NoData and uncovered cells retain the base elevation. The heatmap may use wider spacing. An import replaces the previous overlay, stays in this tab and can be cleared.
- Optional GSI 5 m lookup tries DEM5A, DEM5B and DEM5C in order on a 3 × 3 tile area at zoom 15. Coverage is partial or unavailable in some areas. The near profile also samples the original grid. [GSI tile catalogue](https://maps.gsi.go.jp/development/ichiran.html)
