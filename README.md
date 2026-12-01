# 木偶少女：火箭狂潮 · Rocket Girl (v0.3 prototype)

![炸楼](docs/screenshot_collapse.png)
![北口广场](docs/screenshot_station.png)

A GTA-style third-person sandbox in the browser. You play a little wooden toy girl with a rocket launcher, and you can blow up a real-layout city: the area around the north exit of 小岩站 (Koiwa Station), the 西小岩 neighbourhood to the north, and the streets between them.

## Run
Serve the folder over HTTP and open `index.html`, e.g. `python3 -m http.server`. The map (`map_koiwa.js`) loads from a `<script>` tag, but the north-exit LOD2 facade atlas (`facades.jpg`) needs HTTP (file:// will fall back to the block look). Three.js r160 comes from the unpkg CDN.
Files the game needs: `index.html`, `map_koiwa.js` (map data, ~420 KB), `facades.js` (~710 KB) plus `facades.jpg` (~1.6 MB, LOD2 textured meshes within 150 m of the north exit), and `cheer_strip.png` (title-screen sprite animation from sprite-gen).
URL params:
- `?lq=1`: low quality (no shadows, 0.75 pixel ratio, skip facade textures; buildings still use LOD2 height fields where available)
- `?ammo=inf`: unlimited rockets
- `?seed=N`: random seed

## Controls
WASD move · mouse look (pointer lock) · left click fire · right click aim/zoom · Space jump · Shift sprint · R reload · Esc/P pause.
Touch devices get a basic joystick, look-drag, and fire/jump/aim buttons.

## Features
- **Real map.** Built from PLATEAU 江戸川区 2025 CityGML, bldg and tran, meshes 53394770 and 53394780.
  - 941 destructible buildings come from real footprints and real heights, clamped to 60 m.
  - Footprints are voxelised on a 2 m × 3 m grid (≈104k potential voxels). Each building has a hollow shell, floor slabs every 3 floors, and a roof.
  - Road surfaces are drawn from the tran polygons.
  - 2,154 more buildings form a static backdrop ring.
  - The elevated JR line runs through 小岩駅 (it has a station sign), and two trains run on it.
  - The north-exit plaza is the spawn point.
- **Textured facades (near the north exit).** About 160 buildings within 150 m of spawn use PLATEAU LOD2 meshes and appearance textures (packed into `facades.jpg`).
  - イトーヨーカドー小岩店 (`buildings[7]`) uses its real LOD2 shape: a ~7-storey department store plus the rooftop sign tower, not a 14-floor glass extrusion.
  - On the first rocket hit, the textured mesh is hidden and the building swaps to the destructible voxel shell, with colours sampled from the texture.
  - `?lq=1` skips the atlas and keeps the block look.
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
- `src/` holds the HTML and JS parts. `./build.sh` concatenates them into `index.html` and wraps the map JSON into `map_koiwa.js`. Facade data (`facades.js` / `facades.jpg`) is built separately.
- The map preprocessing scripts live outside this folder (`rocket-girl-mapgen/parse.py`, `build.py`, `build_facades.py`).
- Tests: `test.py` (Playwright, swiftshader; it steps the simulation deterministically with `__game.step`). Screenshots are in `shots/`.

Map credit (also shown on the title screen and the pause menu): 出典：国土交通省「PLATEAU」（3D都市モデル 東京都江戸川区 2025年度）を加工して作成. Used under terms compatible with CC BY 4.0. Position reference © OpenStreetMap contributors.
Dataset: https://www.geospatial.jp/ckan/dataset/plateau-tokyo23ku

## 角色原稿

![角色原稿](art/original.jpg)
