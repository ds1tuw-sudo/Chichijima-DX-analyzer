# Chichijima DX Site Analyzer

A free, open-source tool for amateur radio operators planning to operate from Chichijima (Ogasawara Islands, JD1). It shows how the local terrain helps or hurts each DX direction, and adds that terrain effect to a VOACAP-style propagation wheel.

- Targets: EU, EU long path, NA, NA long path, the Caribbean, JA, VK/ZL, SA, AF, the six-region average, the EU/NA/Caribbean average, and all directions
- Seven heatmaps:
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
- At the selected point: skyline, takeoff profile (2, 10 or 16 km) with angle labels and horizon-obstacle distance, elevation pattern, absolute and relative gain table (dBi and Δ), and direction wedges on the map scaled by absolute gain (dBi) or by the change versus flat ground (dB). The table gives center-bearing and maximum sector horizon angles at the selected antenna height. The site summary includes center-bearing gain at 3–5° and the lower tenth percentile of sector terrain gain. Tap a row to switch targets, or hover over a map wedge (tap on touchscreens) to inspect its elevation pattern.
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
