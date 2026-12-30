# Thapar Campus 3D

![Status: in progress](https://img.shields.io/badge/status-in%20progress-orange)
![Stage 1 of 5](https://img.shields.io/badge/stage-1%20of%205-a8391f)
![Built with Three.js](https://img.shields.io/badge/built%20with-Three.js-black)

Explore the Thapar Institute campus in Patiala in 3D, right in your browser. Walk, run or cycle around the real campus layout at real scale.

> 🚧 **Work in progress.** The layout, roads and paths come from real map data. Building colours, windows, trees and many building heights are still placeholders, and will be replaced with realistic models over time.

![Cycling from the East Gate towards Main Block](docs/ride.gif)

## Screenshots

**Campus from above**
![Main Block and the lawns seen from above](docs/campus.jpg)

**Hostels at night**
![Tejas Hall at night with lit windows and street lamps](docs/night.jpg)

**Campus map with a route**
![Campus map showing a route to Main Block](docs/map.jpg)

## What works now

- The full campus, about 247 acres, with 159 buildings, roads, paths, sports grounds and the boundary wall
- Third-person walking, running and cycling, with collisions
- A searchable map of 83 places, with routes drawn on the ground and fast travel
- Places to discover as you explore
- Time of day, from morning to night, with lit windows and street lamps
- Other students walking around campus
- Keyboard, mouse and touch controls

## Controls

| Action | Keyboard and mouse | Touch |
| --- | --- | --- |
| Move | `W` `A` `S` `D` or arrow keys | On-screen circle |
| Run | Hold `Shift` | **Run** button |
| Cycle | `C` | **Cycle** button |
| Look around | Drag | Drag |
| Zoom | Scroll | Pinch |
| Open the map | `M` | Tap the small map |

## Run it on your computer

There is nothing to build. You need an internet connection, because Three.js loads from a CDN.

```bash
git clone https://github.com/anmolbuilds/thapar-campus-3d.git
cd thapar-campus-3d
python -m http.server 8000
```

Then open http://localhost:8000. Opening `index.html` directly will not work, because browsers block the game from loading its files that way.

## Roadmap

- [x] **Stage 1:** walkable campus on the real layout
- [ ] **Stage 2:** correct building heights, colours and missing details
- [ ] **Stage 3:** Main Block as the first realistic building, modelled from photos
- [ ] **Stage 4:** the rest of the campus, zone by zone
- [ ] **Stage 5:** quests, a few interiors and multiplayer

## Project structure

| File | What it does |
| --- | --- |
| `index.html` | Page, buttons and map screen |
| `game.js` | Player, camera, controls, routes and time of day |
| `world.js` | Builds the 3D campus from the data |
| `campus.json` | Every building, road and place on campus |
| `tools/build_campus.py` | Turns an OpenStreetMap export into `campus.json` |

To correct a building, edit its line in `campus.json`. For example, change `"floors"`, or add `"color":"#c98a6b"`.

To rebuild the data from a new map export (this replaces any edits made by hand):

```bash
python tools/build_campus.py map.osm
```

## Credits

Map data © [OpenStreetMap contributors](https://www.openstreetmap.org/copyright), available under the Open Database License (ODbL).

This is an unofficial student project. It is not affiliated with or endorsed by Thapar Institute of Engineering and Technology.

Made by [@anmolbuilds](https://github.com/anmolbuilds)
