# CELENE

**Where in Finland would you test a drone?** CELENE is an interactive map that scores every square kilometre of the country for drone testing and training, and explains each score.

https://github.com/user-attachments/assets/6f80ae42-501f-4fc2-988f-38d350b9e513

*4-minute demo, sound on. The source code is private while I continue building. I want it to be polished before I publish it.*

## The problem

A good test site depends on many things at once: weather, people nearby, roads, terrain, protected nature and airspace rules. That information is public, but it is spread over many organisations, file formats and map systems. The best place also changes with the drone, the season and the goal.

CELENE brings it together in one map. You choose a purpose, a drone and a season, and decide how much each factor counts. The map then shows which places are worth a closer look, and which are ruled out and why.

<img width="1920" height="1080" alt="CELENE map with a card explaining a score of 99 out of 100: Road 20, Cold 49 and Snow 30 points" src="https://github.com/user-attachments/assets/c715726e-8550-4379-84ea-62a729caa657" />

*A square in Lapland that scores 99 out of 100 for cold-weather testing. The card shows how many points each factor added.*

## In numbers

| What | Amount |
| --- | --- |
| **Area scored** | 393,206 squares of 1 km, covering all of Finland |
| **Data sources** | 14 public datasets from 9 organisations |
| **Map layers** | 29 |
| **Weather history** | 5 years, hour by hour |
| **Data size** | 23.5 GB of raw data, reduced to 289 MB for the browser |
| **Automated tests** | 1,924 |

## The engineering

<img width="1920" height="930" alt="Diagram of the CELENE pipeline, from public sources to the map in the browser" src="https://github.com/user-attachments/assets/b9da08ee-2c11-49c7-916b-d408850efe2d" />

*How it works: everything left of the dashed line is prepared ahead of time. Everything right of it runs live in the browser.*

- **No server does the scoring.** The browser scores the squares on the viewer's graphics card, so the map updates at once when a weight changes.
- **Data sources are plug-ins.** All 29 layers use the same interface, and switching to another source takes one line of settings.
- **Bad data stops the build.** Each layer is checked for its grid, data type and value range before it can reach the map.
- **Every score can be explained.** A click shows what each factor added, or why the square was ruled out.
- **Tests run before every commit,** together with type checks and a scan for leaked keys.

## Technologies

| Area | Tools |
| --- | --- |
| **Data pipeline** | Python, NumPy, xarray, Zarr, GeoPandas, Rasterio, Pydantic |
| **Web app** | TypeScript, WebGL 2, MapLibre GL JS, Vite |
| **Quality** | pytest, Vitest, Playwright, mypy, Ruff, Biome |

## Limits

CELENE is a decision aid for choosing where to test drones. It works from public data downloaded in advance, so it doesn't reflect live information such as temporary airspace restrictions. It isn't a flight-planning tool, and a high-scoring square is not permission to fly. Treat the map as a guide to your decision, not as ground truth. CELENE is still in active development.

<details>
<summary>Credits</summary>

The data was processed into 1 km squares and scores. Unless noted, the sources are licensed under [CC BY 4.0](https://creativecommons.org/licenses/by/4.0/).

- Generated using Copernicus Climate Change Service information 2021-2025
- Generated using E.U. Copernicus Marine Service Information, winters 2021-22 to 2024-25, https://doi.org/10.48670/moi-00131 ([Copernicus Marine licence](https://marine.copernicus.eu/user-corner/service-commitments-and-licence))
- Contains data from the National Land Survey of Finland: Elevation model 10 m, 2026-12-26; Topographic Database, 2026-12-26; Municipal division 1:10 000, 2026
- © Finnish Environment Institute (Syke): CORINE Land Cover 2024; Natura 2000 areas (Åland not included) 2026-05-26
- © Metsähallitus and Finnish Environment Institute (Syke), nature reserves 2026-11-26
- © Natural Resources Institute Finland, 2023, The Multi-source National Forest Inventory Raster Maps of 2023
- © Statistics Finland, population grid 2025
- © Fintraffic, Digiroad
- Airspace traced from eAIP Finland, AIRAC 2026-12-24 (licence not stated)
- UAS geographical zones and test area outlines: Traficom, version 2026-12-20 (licence not stated)
- Map design changed from OpenMapTiles styles, based on CartoDB Basemaps by Stamen and Paul Norman for CartoDB Inc.
- Background map: [OpenFreeMap](https://openfreemap.org) [© OpenMapTiles](https://www.openmaptiles.org/) Data from [OpenStreetMap](https://www.openstreetmap.org/copyright)
- Music made with Suno. Narration made with Kokoro, a text-to-speech model.

</details>
