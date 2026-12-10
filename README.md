# Chichijima DX Site Analyzer

A free, open-source tool for amateur radio operators planning to operate from Chichijima (Ogasawara Islands, JD1). It shows how the local terrain helps or hurts each DX direction, and adds that terrain effect to a VOACAP-style propagation wheel.

- Tap anywhere on the island to get the skyline, the takeoff-angle profile, the antenna's elevation pattern and the terrain gain toward EU, NA, JA, VK/ZL, plus EU and NA long path
- Heatmap of terrain advantage for a horizontal dipole or a 1/4λ vertical, including the saltwater effect for verticals and slope/cliff effects for horizontal antennas
- Propagation wheels for each target, 24 hours by band (160 m to 6 m), using SFI, K and A (live from NOAA SWPC when the page can reach it, otherwise entered by hand)
- Japanese and English interface; works on phones; one self-contained HTML file that runs offline

**The code is completely free.** You may use, copy, modify, share and sell it, for any purpose, without asking. The only condition is the short MIT notice (see [LICENSE](LICENSE)). The map and elevation data inside the file come from the Geospatial Information Authority of Japan (GSI) and have their own conditions, explained below.

---

## How to use

1. Open `Chichijima DX analyzer.html` in a current browser (Chrome, Edge, Safari, Firefox). No installation, no server, no account.
2. Pick band, antenna, target, power and mode at the top. The default is 50 W CW.
3. Tap the map or choose a point from the list. Save your own candidate sites with "Save this point" (stored only in your browser).

To put it online for others, upload the single HTML file to any static host (for example GitHub Pages).

## Licence

| Part | Owner | Terms |
|---|---|---|
| Program code (HTML, CSS, JavaScript, propagation and terrain models) | DS1TUW and contributors | MIT License: free for any use, including commercial, with no warranty |
| Elevation, aerial photo, standard map and place-name data embedded in the file | Geospatial Information Authority of Japan (GSI) | GSI Content Terms of Use, plus the Survey Act where it applies (see below) |
| Space-weather values fetched at run time | NOAA Space Weather Prediction Center | US Government data; not stored in the file |

No third-party code libraries or fonts are bundled. "VOACAP" is mentioned only to describe the style of the chart. This project does not contain VOACAP code and is not affiliated with it.

## Data credits and conditions (GSI)

Source: Geospatial Information Authority of Japan (国土地理院), GSI tiles (地理院タイル): elevation tiles DEM10B, seamless aerial photos, standard map and annotations. https://maps.gsi.go.jp/development/ichiran.html

**This app was created by processing GSI tiles** (reprojection, cropping, hillshading and terrain analysis). It was not made or endorsed by GSI.

What GSI asks of anyone who uses or redistributes this file:

- **Keep the credit.** GSI asks users to always state the source, and to say separately that the content was edited or processed. Processed content must not be presented as if GSI made it. While the maps are on screen, the credit should stay visible. The app already shows it in the map corner and in the Data section. Please do not remove it.
- **Public redistribution may need a free GSI approval.** GSI tiles that a website loads live from GSI's own servers need only a credit, with no application. This file is different: it embeds copied and reprojected map, photo and elevation images. Under the Survey Act (測量法, Articles 29 and 30), copying basic survey results to make them available to an unspecified public requires GSI's prior approval. Approval carries no fee and no royalty, and usually takes about two weeks. If you publish this file widely, apply first through GSI's online one-stop service (https://service.gsi.go.jp/onestop/). Alternatively, change the app to load GSI tiles live instead of embedding them.

This is not legal advice. Check GSI's current rules before publishing: https://www.gsi.go.jp/LAW/2930-index.html

## Model limits

- Terrain: a two-ray model (direct plus ground reflection) using seawater or average-ground Fresnel coefficients at the reflection point, with a simple knife-edge loss for blocked directions. Use it to screen sites, not as a replacement for HFTA or NEC.
- Propagation: a simplified model inspired by VOACAP: foF2 by hour and season, D-layer absorption, auroral absorption that grows with K, ITU-R P.372 noise. Long path assumes chordal hops in mid-path. Sporadic-E and atmospheric noise are not modelled. Confirm operating plans with VOACAP itself.
- Point positions follow GSI annotations. Peaks are snapped to the nearby DEM maximum, and beaches and capes to the nearest land cell.

## Contributing

Issues and pull requests are welcome. Ideas: other islands, more antenna types, a proper VOACAP back end, better noise models. By contributing you agree that your code is released under the MIT License.

---

## 日本語

アマチュア無線の父島（JD1）運用向けの、無料・オープンソースの地形と伝搬の解析ツールです。**プログラムは MIT ライセンスで、商用を含めて自由に利用・改変・再配布できます。** ただし、内蔵している地図・標高・写真・注記のデータは国土地理院のコンテンツです。

- **出典表示:** 「出典：国土地理院（地理院タイルを加工して作成）」を消さないでください。
- **広く公開する場合:** 地理院タイルを複製して埋め込んでいるため、測量法第29条・第30条の承認申請（無料）が必要になる場合があります。

本アプリは国土地理院が作成したものではありません。

## 한국어

일본 오가사와라 치치지마(JD1)에서 운용할 햄을 위한 무료 오픈소스 지형·전파 분석 도구입니다. **프로그램 코드는 MIT 라이선스라서 상업적 이용을 포함해 누구나 자유롭게 쓰고, 고치고, 배포할 수 있습니다.** 다만 파일 안에 든 지도·표고·항공사진·지명 데이터는 일본 국토지리원 자료입니다.

- **출처 표기:** "出典：国土地理院（地理院タイルを加工して作成）"를 지우지 말아 주세요.
- **공개 배포할 때:** 지도 데이터를 복제해 내장하고 있어서, 일본 측량법에 따른 국토지리원 승인(무료)이 필요할 수 있습니다.
