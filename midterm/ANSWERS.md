# Midterm Assignment

**Student name:** Tim Hoeijmakers
**Date:** 16 December 2026
**Case study:** IJssel flood twin for Stationskwartier, Kampen (CBS buurt code `BU01660013`)


## Preparation: existing Digital Twins

### Example 1: LIWO – Basisinformatie overstromingen

**Link for access:** https://basisinformatie-overstromingen.nl/#/maps

| Question | Answer |
| --- | --- |
| What is the goal of the Digital Twin? | To give water managers and safety regions one national picture of flood scenarios: where water goes after a dike breach, how deep it gets, and what the consequences are. |
| What questions can it answer? | Which areas flood after a breach at location X? How deep does the water get, and how fast? How many people and objects are affected? |
| What is positive? | National coverage, many breach scenarios, and one consistent method. |
| What would you have done differently? | It is a 2D map viewer with pre-computed scenarios. It is not linked to live water levels and does not show buildings in 3D, so you cannot see whether a building still has a dry floor.|
| Who are the target audience and stakeholders? | Professionals at safety regions, water boards and Rijkswaterstaat. Citizens are referred to overstroomik.nl. |
| How are outcomes measured? | Flood depth (m), arrival time (h), affected people and damage per scenario. |

### Example 2: 3DBAG viewer

**Link for access:** https://3dbag.nl

| Question | Answer |
| --- | --- |
| What is the goal of the Digital Twin? | To provide open 3D building models of the whole of the Netherlands at several levels of detail (LoD1.2, LoD1.3, LoD2.2), built automatically from BAG footprints and AHN point clouds. |
| What questions can it answer? | How tall is this building? What does the roof look like? What is the building's volume? |
| What is positive? | Open data (CC BY 4.0), national coverage, several LoDs, and standard formats (CityJSON, OBJ, GeoPackage, 3D Tiles). |
| What would you have done differently? | Strictly it is a 3D city model, not a twin: there is no dynamic data and no question it answers for a specific user. It is the 3D base for my twin, not the twin itself. |
| Who are the target audience and stakeholders? | Researchers, municipalities, consultants and developers who need 3D buildings. |
| How are outcomes measured? | Reconstruction quality per building (RMSE against the point cloud) and how up to date the data are. |

## 1. Decision Making

### 1.1 Your study case

**Study case:** Stationskwartier in Kampen lies close to the IJssel, just upstream of where the river enters the Ketelmeer. Kampen is protected by dikes and the Ramspol storm surge barrier, but high river discharge combined with a storm from the north-west can still threaten the town. I live in Kampen, so I know the area and can check results on the ground. The buurt is a manageable size for a 9-week prototype.

**What is your Digital Twin goal?**

To support evacuation planning for a river flood in Stationskwartier. The twin links the current IJssel water level to flood scenarios. It shows, building by building, whether residents can shelter on a dry floor or must be evacuated, and which roads stay passable.

**What questions can your Digital Twin answer?**

- If a dike near Kampen breaches at the current or forecast IJssel level, which buildings have **no dry floor**?
- How many residents need to be **evacuated** horizontally, and where are they?
- Which **roads stay passable** for evacuation and emergency vehicles, and which buildings can no longer be reached?
- Which **vulnerable locations** (care homes, schools) are affected first?
- How close is the **current IJssel level** to the alarm levels?

**Who are your target audience and stakeholders?**

| Stakeholder | Who are they? | What would make them happy? | What do they demand from a Digital Twin? | Geoinformation literacy (low / medium / high) | Domain knowledge of the theme (low / medium / high) |
| --- | --- | --- | --- | --- | --- |
| Veiligheidsregio IJsselland (primary user) | Plans and coordinates evacuation and emergency response | A quick, defensible answer to "who must leave, and which routes can we use?" | Building-level results, passable routes, link to the current water level, data it can load into its own systems | Medium: uses GIS viewers, not GIS analysis | High |
| Gemeente Kampen | Responsible for crisis communication and shelter locations | Numbers of evacuees per area, communication to residents | Clear maps and figures for briefings | Medium | Medium |
| Waterschap Drents Overijsselse Delta | Manages the dikes around Kampen | Correct use of its water levels and breach scenarios | Transparent assumptions and data sources | High | High |
| Residents of Stationskwartier | People living in the buurt | Knowing whether their home is at risk and what to do | Simple 3D view of their own street, no jargon | Low | Low |


**Summary of the user requirements: what are the expected outcomes and measurements?**

The safety region wants to know, per flood scenario and at the current water level, how many people must be evacuated, where they live, and which routes they can use. Residents want to see whether their own home has a dry floor. Both want to trust the numbers, so each figure must show its source and whether it is registered, modelled or assumed (the provenance approach from exercise 8).

**How will you measure these outcomes?**


| Indicator name | Description | Unit of measurement | Frequency |
| --- | --- | --- | --- |
| 1. Dwellings without a dry floor | Dwellings in buildings where the highest floor is below the flood water surface of the active scenario | count and % of dwellings in the buurt | Per scenario. Recomputed when the active scenario changes. |
| 2. Residents to evacuate | Dwellings from indicator 1 × the CBS average household size of the buurt | persons (modelled) | Per scenario |
| 3. Passable road length | Share of road length with flood depth below 0.3 m (assumed threshold for emergency vehicles) | % of road length | Per scenario |
| 4. Affected vulnerable sites | Care, education and health buildings (BAG use type) with water depth > 0 m at the building | count, with list | Per scenario |
| 5. Current IJssel level vs alarm level | Latest measured water level at the Kampen gauge minus the alarm level | cm NAP, and cm below alarm | Every 10 minutes |

## 2. Collection and Interactions

### 2.1 Data needs

| Data needed | Purpose in the Digital Twin | Available? (yes / no / partly) | Open source or proprietary | Licence and sharing | Source and link | How you will collect or access it |
| --- | --- | --- | --- | --- | --- | --- |
| CBS Wijken en Buurten 2024 | Buurt boundary, household size, inhabitants | Yes | Open | CC BY 4.0. Can share. | [PDOK OGC API](https://api.pdok.nl/cbs/wijken-en-buurten-2024/ogc/v1) | Script `01_area.py` from exercise 8 |
| BAG panden and verblijfsobjecten | Buildings, dwellings, use type (care, education) | Yes | Open | CC0. Can share. | [PDOK BAG WFS](https://service.pdok.nl/lv/bag/wfs/v2_0) | Script `02_buildings.py` |
| 3DBAG LoD1.2 | Building height, ground height, storeys, 3D geometry | Yes | Open | CC BY 4.0. Can share with attribution. | [3dbag.nl](https://3dbag.nl) | 3DBAG WFS for attributes, 3D Tiles or CityJSON for geometry |
| AHN (DTM 0.5 m) | Ground height for roads and for the fallback depth model | Yes | Open | CC0. Can share. | [PDOK AHN WCS](https://service.pdok.nl/rws/actueel-hoogtebestand-nederland/wcs/v1_0) | Script from exercise 8 (ecology step) |
| Flood scenarios (water depth after breach or overflow) | Water depth per scenario for the dike sections around Kampen | Yes | Government data; free public viewer with per-layer .zip export | © Watermanagementcentrum Nederland (WMCN). Parts may be reused if the source is credited as "LIWO, Watermanagementcentrum Nederland" ([Over LIWO](https://basisinformatie-overstromingen.nl/#/maps)). Not an open licence: share derived results, not the raw rasters. | [LIWO](https://basisinformatie-overstromingen.nl/#/maps) (version 2026.1.2; data from the Landelijke Database Overstromingsinformatie); fallback [Klimaateffectatlas](https://www.klimaateffectatlas.nl) flood depth maps | Export the individual dike-breach scenarios for Kampen as .zip from the LIWO viewer ([LIWO manual §2.3](https://iplo.nl/publish/pages/199506/11206815-000-zws-0002_v2-4-gebruikershandleiding-liwo.pdf)). Use individual scenarios, because the derived probability and risk maps are only updated in early 2027. |
| IJssel water level at Kampen | Dynamic data: current level, selects the active scenario | Yes | Open | CC0 / Public Domain. Can share; cite "Bron: Rijkswaterstaat – Waterwebservices". | Rijkswaterstaat DD-API 2.0, `POST https://ddapi20-waterwebservices.rijkswaterstaat.nl/ONLINEWAARNEMINGENSERVICES/OphalenLaatsteWaarnemingen`, Grootheid `WATHTE`, ProcesType `meting`, station `kampen.ijssel` ("Kampen, IJssel", 52.552 N 5.926 E, checked in the API catalogue on 14 Dec 2026) ([Swagger docs](https://ddapi20-waterwebservices.rijkswaterstaat.nl/swagger-ui/index.html)) | Python job every 10 minutes. |
| Alarm and warning levels for Kampen | Context for indicator 5 | Partly | Open | Can share | Rijkswaterstaat warning bulletins, e.g. [sector IJssel en Vecht, 27 Nov 2024](https://waterberichtgeving.rws.nl/data/127-745-waarschuwingsbericht_sector_ijssel_en_vecht_27_november_2024_1200.pdf): code yellow at 1.00 m NAP for the Kampen mobile barrier | Manual lookup, stored in the manifest |
| Road network | Passable roads (indicator 3) | Yes | Open | ODbL. Share with attribution. | OpenStreetMap via Overpass, or BGT wegdeel on PDOK | Script, reusing the OSM cache from exercise 8 |

### 2.2 Architecture

The twin is built from open web services and provides two services itself, so that the safety region can load the results into its own GIS or dashboard.

```mermaid
flowchart LR
  subgraph Consumed["Services consumed"]
    CBS["CBS buurten<br/>PDOK OGC API Features"]
    BAG["BAG<br/>PDOK WFS"]
    B3D["3DBAG LoD1.2<br/>WFS / 3D Tiles"]
    AHN["AHN DTM<br/>PDOK WCS"]
    LIWO["Flood scenarios<br/>LIWO download / WMS"]
    RWS["IJssel water level<br/>Rijkswaterstaat API"]
    OSM["Roads<br/>OSM Overpass"]
  end
  subgraph Processing["Processing (Python)"]
    ETL["ETL scripts<br/>(from exercise 8)"]
    IND["Indicators per scenario<br/>dry floor, evacuees, roads"]
    LIVE["10-min job<br/>latest level → active scenario"]
  end
  DB[("GeoPackage<br/>(PostGIS if time allows)")]
  subgraph Provided["Services provided"]
    OAF["OGC API – Features<br/>pygeoapi"]
    T3D["3D Tiles<br/>buildings LoD1.2"]
  end
  UI["CesiumJS web viewer"]
  EXT["Safety region GIS,<br/>dashboards, AI agents"]

  CBS & BAG & B3D & AHN & LIWO & OSM --> ETL --> DB
  RWS --> LIVE --> DB
  DB --> IND --> DB
  DB --> OAF
  B3D --> T3D
  OAF --> UI
  T3D --> UI
  OAF --> EXT
```

**Services I consume:** PDOK OGC API Features (CBS), PDOK WFS (BAG), PDOK WCS (AHN), 3DBAG WFS and 3D Tiles, LIWO (download or WMS), the Rijkswaterstaat water data API (JSON) and OpenStreetMap Overpass.

**Services I provide:**

1. **OGC API – Features with pygeoapi**, with three collections: `buildings` (dry floor, depth, dwellings, evacuees per scenario), `roads` (depth, passable per scenario) and `water_level` (latest measurement and active scenario). Any OGC client (QGIS, ArcGIS, a dashboard or an AI agent) can query it, for example `/collections/buildings/items?dry_floor=false`.
2. **3D Tiles** of the LoD1.2 buildings, joined to the indicators, for the web viewer.

**Why this architecture?**

- *pygeoapi (OGC API Features) rather than GeoServer WMS/WFS:* OGC API Features returns plain JSON over REST. That is easier for web clients and AI agents than WFS XML, it is the current OGC standard, and PDOK has moved to it too. GeoServer is more mature for styling map images, but the safety region needs the attributes, not a picture.
- *Open-source stack rather than ArcGIS Online:* ArcGIS Online would give a 3D web scene faster. But it needs a licence, locks the twin into one vendor, and makes the processing hard to reproduce. With open standards, any partner can connect.
- *GeoPackage rather than PostGIS:* a single file is enough for one buurt and keeps the twin portable. PostGIS (or 3DCityDB) becomes worthwhile when scaling up to the whole of Kampen.
- *Scenario selection rather than live flood simulation:* hydrodynamic modelling is out of scope for 9 weeks, and safety regions already plan with pre-computed LIWO scenarios. The twin's added value is linking those scenarios to live water levels and to individual buildings in 3D.

## 3. Process and Analysis

### 3.1 How can the data interact with each other?

The **BAG building ID** (`pand_id`) is the spine. BAG dwellings, 3DBAG heights and per-building flood depths all join on it, as in exercise 8. Flood depth rasters are sampled at each building footprint (maximum depth along the footprint edge, since that is where the doors are) and along each road segment. The **water level** is a time series on its own. It interacts with the rest only through the **active scenario**: the scenario whose design water level is closest to the current or forecast level. Every value keeps a provenance class (registered, measured, modelled, derived, assumed).

### 3.2 How can you process the data?

1. Reuse the exercise 8 scripts for the area, buildings and 3DBAG heights, with a new `BUURTCODE`.
2. Estimate storeys: `n_storeys = max(1, round(height_m / 3.0))` (assumed 3 m per storey). Elevation of the highest floor = `ground_m_nap + 0.2 + (n_storeys − 1) × 3.0` (assumed 0.2 m floor threshold).
3. Per scenario, flood water surface at the building = `ground_m_nap + depth_m`. A building has a **dry floor** if the highest floor is above the water surface plus 0.3 m.
4. Sample depth on road segments and flag them as passable if depth < 0.3 m. Find which buildings are cut off from the unflooded network (osmnx shortest path).
5. Every 10 minutes, fetch the latest IJssel level, store it, and set the active scenario.
6. Publish with pygeoapi; join indicators to the 3D Tiles for colouring in CesiumJS.



### 3.3 Flowchart

```mermaid
flowchart TD
  Q["User question:<br/>who must be evacuated, and how?"] --> I["Indicators 1–5"]
  I --> A["1. Define area<br/>CBS buurt boundary"]
  A --> B["2. Building spine<br/>BAG + 3DBAG LoD1.2"]
  B --> S["3. Storeys and top-floor height"]
  A --> F["4. Flood scenarios<br/>LIWO depth rasters"]
  F --> D["5. Depth per building and road"]
  S --> DF["6. Dry floor yes/no<br/>evacuees per building"]
  D --> DF
  D --> R["7. Passable roads<br/>cut-off buildings"]
  W["Live IJssel level<br/>every 10 min"] --> AS["8. Select active scenario"]
  DF --> P[("GeoPackage")]
  R --> P
  AS --> P
  P --> OAF["9. pygeoapi<br/>OGC API Features"]
  P --> T["10. 3D Tiles"]
  OAF --> UI["11. CesiumJS viewer"]
  T --> UI
  UI --> E["12. Evaluation<br/>decision task with a test user"]
```

### 3.4 Methods and tools

| Step | Method | Tool | Why this choice? |
| --- | --- | --- | --- |
| Data download and integration | Scripted ETL with provenance per column | Python (geopandas, rasterio, requests) | Reproducible. Reuses the exercise 8 pipeline. |
| Storeys and dry floor | Rule-based estimate from 3DBAG height | Python | Simple and transparent. Floor plans (BIM) are not available for houses. |
| Flood depth per building and road | Zonal statistics on scenario rasters | rasterio / rasterstats | Standard, fast for one buurt |
| Passable routes | Network analysis | osmnx / networkx | Shortest path on the road graph with flooded edges removed |
| Live water level | Scheduled API call | Python + Windows Task Scheduler (or cron) | Low effort; makes the model a digital shadow rather than a static model |
| Storage | Single-file spatial database | GeoPackage | Portable; enough for one buurt |
| Service | OGC API – Features | pygeoapi | Open standard, JSON, easy for clients and agents |
| 3D buildings | 3D Tiles from 3DBAG | 3DBAG tiles, or pg2b3dm / py3dtiles | Streams well in a browser |
| Visualisation | 3D web viewer | CesiumJS | Free, supports 3D Tiles and terrain. Alternative: QGIS 3D view as fallback. |

### 3.5 3D representation

I use **3DBAG LoD1.2** (block models with a flat roof at the median roof height) on top of an AHN terrain.

- The user's question depends on **building height and storeys** (is there a dry floor?) and on **terrain height** (how deep is the water at the door and on the road). LoD1.2 has both.
- **Roof shape (LoD2.2) does not change the answer**. It only makes the model heavier in the browser. LoD1.2 is the lowest LoD that answers the question, which is the point made by Biljecki et al. (2016).
- The limiting factor is not the LoD but the **floor levels**. 3DBAG has no interior. Storeys are estimated, and that is shown as "assumed" in the twin.
- The water is shown as a flat, semi-transparent surface at the scenario's water level, clipped to the flooded area. Residents understand this immediately, and it makes "dry floor or not" visible.

## 4. Insights

### 4.1 UI mockup

![UI mockup of the Digital Twin](figures/ui-mockup.svg)

*Mockup is made using AI

### 4.2 User interaction and expected outcomes

**How does the user interact with the Digital Twin?**

The planner opens the viewer and sees the current IJssel level and the active scenario in a status panel. Buildings are coloured green (dry floor), orange (ground floor wet, upper floor dry) or red (no dry floor). Flooded roads are red. The planner can switch scenarios with a dropdown, or slide a water level to explore "what if". Clicking a building shows its dwellings, estimated storeys, depth at the door, and the provenance of each value. A side panel lists indicators 1–5 and vulnerable sites. The same data can be loaded in QGIS through the OGC API.

**What are the expected outcomes?**

- Per scenario: the number of residents to evacuate, where they live, and which streets stay passable.
- A list of care and education sites that need early evacuation.


## 5. Work plan, risks and fallback

| Week | Dates | Work |
| --- | --- | --- |
| 1 | 10–16 Dec | Midterm plan and exercises. Run the exercise 8 scripts for the Kampen buurt. |
| 2 | 17–23 Dec | Get flood scenarios (LIWO) and confirm the water level API and station. Depth per building and road. |
| 3 | 24 Dec–6 Jan | Holiday, reduced time: storeys, dry floor, evacuee indicators, provenance. |
| 4 | 7–13 Jan | Road passability and cut-off buildings. pygeoapi service running locally. |
| 5 | 14–20 Jan | CesiumJS viewer with 3D Tiles and indicator colours. Live water level job. |
| 6 | 21–27 Jan | Presentation and demo video (22 Jan). User test with a fellow student. |
| 7 | 28–29 Jan | Final documentation, reflection questions, AI-use section, GitHub tag. Final deadline 29 Jan. |



| Risk | Likelihood | Fallback |
| --- | --- | --- |
| LIWO scenario rasters cannot be downloaded for Kampen | Medium | Use Klimaateffectatlas flood depth maps. Otherwise use a simple model: depth = scenario water level − AHN ground height, inside the dike ring only, labelled as a simplification. |
| Water level API changed or unavailable | Low to medium | Download a recent water level series as CSV and replay it as a simulated live feed |
| 3D Tiles conversion or CesiumJS takes too long | Medium | Use 3DBAG's own 3D Tiles with a GeoJSON overlay, or the QGIS 3D view plus a web map |
| Storey estimate is wrong for some buildings | High | Show it as "assumed", report the sensitivity, and check a sample against Street View |
| pygeoapi hosting | Low | Run it locally for the demo. Document how others can run it with Docker. |

## References

- Biljecki, F., Ledoux, H., & Stoter, J. (2016). An improved LOD specification for 3D building models. *Computers, Environment and Urban Systems*, 59, 25–37.
- Cárdenas-León, I., Nourian, P., Koeva, M., & Pfeffer, K. (2026a). Where to start with urban digital twins? Backward-chaining key indicators for cross-sector water, heat, and housing impact analysis. *Computers, Environment and Urban Systems*, 131, 102512.
- Riaz, K., & McAfee, M. (2023). Management of climate resilience: Exploring the potential of digital twin technology, 3D city modelling, and early warning systems. *Sensors*, 23(5), 2659.
