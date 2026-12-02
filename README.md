# 木偶少女：火箭狂潮 · Rocket Girl (v0.3 prototype)

![炸楼](docs/screenshot_collapse.png)
![北口广场](docs/screenshot_station.png)

A GTA-style third-person sandbox in the browser. You play a little wooden toy girl with a rocket launcher, and you can blow up a real-layout city: the area around the north exit of 小岩站 (Koiwa Station), the 西小岩 neighbourhood to the north, and the streets between them.

## Run
Serve the folder over HTTP and open `index.html`, e.g. `python3 -m http.server`. The map (`map_koiwa.js`) loads from a `<script>` tag, but the Ito-Yokado facade atlas (`facades.jpg`) needs HTTP (file:// will fall back to the block look). Three.js r160 comes from the unpkg CDN.
Files the game needs: `index.html`, `map_koiwa.js` (map data, ~420 KB), `facades.js` (~22 KB) plus `facades.jpg` (~850 KB, stylised イトーヨーカドー小岩店 only), `cheer_strip.png` (title-screen sprite animation from sprite-gen), and `assets/christmas_tree.png` (north-exit plaza Christmas tree).
URL params:
- `?lq=1`: low quality (no shadows, 0.75 pixel ratio, skip the Ito-Yokado facade atlas). Ito-Yokado still uses its 7-storey + sign-tower height field; 小岩駅 keeps the 2-storey undercroft, north-exit opening and canopy massing. Other buildings stay in the original block style.
- `?ammo=inf`: unlimited rockets
- `?seed=N`: random seed

## Controls
WASD move · mouse look (pointer lock) · left click fire · right click aim/zoom · Space jump · Shift sprint · R reload · Esc/P pause. The pause menu has 继续 and 重新开始 (a full new run).
Touch devices get a basic joystick, look-drag, and fire/jump/aim buttons.

## Features
- **Real map.** Built from PLATEAU 江戸川区 2025 CityGML, bldg and tran, meshes 53394770 and 53394780.
  - 941 destructible buildings come from real footprints and real heights, clamped to 60 m.
  - Footprints are voxelised on a 2 m × 3 m grid (≈104k potential voxels). Each building has a hollow shell, floor slabs every 3 floors, and a roof.
  - Road surfaces are drawn from the tran polygons.
  - 2,154 more buildings form a static backdrop ring.
  - The elevated JR line runs through 小岩駅, and two trains run on it.
  - The north-exit plaza is the spawn point.
- **小岩駅 北口.** The station (`buildings[99]`, kind=station) is no longer a solid 5-storey bar. A height field makes it a 2-storey shop + concourse undercroft (~6 m) with a hole at the north exit, so the viaduct and trains are visible from the plaza.
  - Teal flat canopy (~4.5 m) with a hand-drawn 「小岩駅（北口）」 sign (typographic JR stand-in, not the official mark), stairs, escalator, glass lift shaft, and a Shapo shopfront, all procedurally textured.
  - The north-exit stairs and escalator are walkable up to a 2F Shapo shopping concourse (corridor, shopfronts, lighting, typographic 「シャポー小岩」 lettering — not official logos). A short stair continues to a 3F north deck beside the tracks. Walkable floors and walls disable when the station is destroyed.
  - Plaza brick paving, painted band, crosswalk, planters, and a simplified east pedestrian overpass (green underside, white columns). No north-exit bus rotary (the real bus station is on the south side).
  - On the first rocket hit, the decorative station mesh is hidden and the building swaps to the destructible voxel shell (2 floors, open at the entrance), same pattern as Ito-Yokado. Plaza extras stay. `?lq=1` keeps this massing (canvas textures, no extra atlas file).
- **イトーヨーカドー小岩店.** This building (`buildings[7]`, 西小岩1-24-1, opposite the north exit) has a custom facade. Every other ordinary building stays in the original block style, with its original height.
  - Massing: 7-storey cream main block (ground floor + 5 window floors + a dark 7th-floor band and setback) and a taller west-corner sign tower, from the PLATEAU footprint and `storeysAboveGround=7`, plus the 2019 plaza photo.
  - Facades are painted (horizontal tile bands, window strips, entrance canopy, stylised 7 & i rooftop sign), not the smeared PLATEAU photogrammetry UVs.
  - On the first rocket hit, the textured mesh is hidden and the building swaps to the destructible voxel shell (7 floors on the main block, taller on the tower), with cream / shop / roof colours sampled from the facade.
  - `?lq=1` skips the atlas and keeps the block look (IY still uses the same height field).
- **Scale.** 1 unit = 1 m. The girl is about 1.25 m tall; cars, lamps, and people are real size.
- **Performance (LOD).**
  - Intact buildings are merged exterior-face meshes in 12 chunks.
  - A building is turned into instanced voxels only when it is first hit, so the draw cost stays low until you start wrecking things.
- **Destruction.**
  - Rockets carve spherical holes and throw many small debris chunks with physics.
  - Disconnected parts fall as rigid clusters and pancake floor by floor, crushing what is below and setting off cascades.
  - A building whose two ground floors are under 50 % intact collapses from floor 2 up.
  - Collapse dust, fires, and scorch marks.
  - Trees, lamps, and cars break too. Cars flip, burn, and chain-explode.
- **Rockets.** 4-round clip with a 1.6 s reload. Backblast, smoke trail, fireball, shockwave ring, flash light, camera shake. Green ammo crates give +12.
- **Wanted system.** GTA-style HUD with damage $, 5 wanted stars, health and stamina bars, a rotating minimap of the real streets and rail line, and banners.
  - Police cars drive the real road network using BFS on a drivable-road mask. They chase you, stop, and shoot.
  - Stars decay after 14 s with no crime.
  - Dying shows "你倒下了 / WASTED" and you respawn at the plaza.
- **Life in the streets.** Traffic follows the road network, brakes, and honks at you. Pedestrians wander, flee from explosions, and get knocked over.
- **Sound.** All SFX are synthesized with WebAudio: launch, explosions, collapses, siren, gunfire, honks.

## Source / rebuild
- `src/` holds the HTML and JS parts (`station.js` builds the north-exit decor). `./build.sh` concatenates them into `index.html` and wraps the map JSON into `map_koiwa.js`. The Ito-Yokado facade (`facades.js` / `facades.jpg`) is built separately by `rocket-girl-mapgen/build_iy.py`.
- The map preprocessing scripts live outside this folder (`rocket-girl-mapgen/parse.py`, `build.py`, `build_iy.py`).
- Tests: `test.py` (Playwright, swiftshader; it steps the simulation deterministically with `__game.step`). Screenshots are in `shots/`.

Map credit (also shown on the title screen and the pause menu): 出典：国土交通省「PLATEAU」（3D都市モデル 東京都江戸川区 2025年度）を加工して作成. Used under terms compatible with CC BY 4.0. Position reference © OpenStreetMap contributors.
Dataset: https://www.geospatial.jp/ckan/dataset/plateau-tokyo23ku

The Ito-Yokado facade is a stylised reconstruction (painted textures, not a photo wrap). Visual reference: [File:Ito Yokado Koiwa.jpg](https://commons.wikimedia.org/wiki/File:Ito_Yokado_Koiwa.jpg) by Suikotei, 28 July 2019, [CC BY-SA 4.0](https://creativecommons.org/licenses/by-sa/4.0/).

The Koiwa Station north exit is also a stylised reconstruction (procedural / canvas textures, not a photo wrap). Visual references, all on Wikimedia Commons, no Google Street View:
- [File:Jr-koiwastation-north-april24-2016.jpg](https://commons.wikimedia.org/wiki/File:Jr-koiwastation-north-april24-2016.jpg) by Nesnad, 24 April 2016, [CC BY-SA 4.0](https://creativecommons.org/licenses/by-sa/4.0/)
- [File:JR Koiwa sta 001.jpg](https://commons.wikimedia.org/wiki/File:JR_Koiwa_sta_001.jpg) by 東京特許許可局, 31 July 2010, [CC BY-SA 3.0](https://creativecommons.org/licenses/by-sa/3.0/)
- [File:Ito Yokado Koiwa.jpg](https://commons.wikimedia.org/wiki/File:Ito_Yokado_Koiwa.jpg) by Suikotei, 28 July 2019, [CC BY-SA 4.0](https://creativecommons.org/licenses/by-sa/4.0/) (plaza and east overpass)

## 角色原稿

![角色原稿](art/original.jpg)

广场圣诞树的手绘原稿：

![广场圣诞树原稿](art/christmas_tree_original.jpg)
