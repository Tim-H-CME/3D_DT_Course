# Exercises – Answer Sheet

### LIST OF EXERCISES

**Student name:** Tim Hoeijmakers
**Date:** 14 December 2026

The exercises count for 5% of the final grade (results 2% + reflection 3%). Completing the other track as well gives a bonus of +2%.

## How to fill in this sheet

1. Choose **one** track and tick it below.
2. For each exercise in your track, give:
   - **Result:** one or two screenshots, an output file or a link that shows the exercise works.
   - **Reflection:** about half a page that answers the three questions.
3. Put your screenshots and output files in [`figures/track-a/`](figures/track-a/) or [`figures/track-b/`](figures/track-b/) and link or embed them with relative paths, e.g. `![Exercise 1](figures/track-a/ex1_result.png)`.
4. For the bonus, also fill in the section of the other track. Delete the section of a track you did not do.

## Chosen track

- [X] **Track A – no programming:** the 5 initial exercises
- [ ] **Track B – advanced (programming needed):** cross-domain digital twin and sensor data integration
- [ ] **Bonus:** I completed both tracks

---

## Track A – no programming

### Exercise A1: Visualizing existing data

**Result**

![Exercise A1 result: 3D BAG LoD2.2 buildings imported in Blender](figures/track-a/a1_result.png)

![Exercise A1: AHN raster tile R_34FN2 visualised as a map](figures/track-a/a1_ahn_raster.png)

Blender file: [`a1_exercise1.blend`](figures/track-a/a1_exercise1.blend)

**Reflection**

- **What did you do?**
  I downloaded existing open 3D data for the area around the campus and looked at it in different tools. I took 3D BAG tiles (8-960-664 and 8-968-664) as OBJ files at three levels of detail (LoD1.2, LoD1.3 and LoD2.2) and imported them into Blender to compare how much detail each level gives. I also downloaded the AHN height raster tile R_34FN2 and turned it into a map image, so I could see the buildings and trees in the elevation data.
- **What did you struggle with, and how did you solve it?**
  The data is large and not ready to use straight away. The AHN tile alone is about 490 MB, which made it slow to open and process, and the 3D BAG tiles import as many separate objects. I had to export and import the campus buildings several times before they came into Blender at the right place and scale, which is why there are several versions of the OBJ file. Working with a smaller selection of tiles made it manageable.
- **How useful is it for your own digital twin? Will you use it in your final?**
  Very useful. 3D BAG gives ready-made building models for any Dutch area, so I don't have to model every building by hand, and AHN gives terrain and vegetation heights. I expect to use 3D BAG (probably LoD2.2) as the base layer of buildings in my final digital twin.

### Exercise A2: QGIS to Blender

**Result**

![Exercise A2 result: QGIS map and extruded building footprint in Blender](figures/track-a/a2_result.png)

![Exercise A2: map exported from QGIS](figures/track-a/a2_qgis_map.png)

Files: [`a2_exercise2.qgz`](figures/track-a/a2_exercise2.qgz) (QGIS project), [`a2_exercise2.blend`](figures/track-a/a2_exercise2.blend) (Blender file)

**Reflection**

- **What did you do?**
  In QGIS I made a footprint for a building on campus with a buffer and a difference operation, so the footprint has an inner courtyard, and I added a path leading to it. I exported the OpenStreetMap background as a georeferenced image (with a world file) and brought both the image and the shapefiles into Blender with the BlenderGIS add-on, so the footprint sits in the right place on the map.
- **What did you struggle with, and how did you solve it?**
  The hardest part was getting QGIS and Blender to agree on location and scale. Blender has no idea of coordinate systems, so it only worked once the BlenderGIS add-on was installed from its zip file and the map image was exported together with its world file. After that the footprint lined up with the map.
- **How useful is it for your own digital twin? Will you use it in your final?**
  This workflow connects the GIS data with the 3D model, which is the core of a city digital twin. I will probably use it in my final to prepare and check data in QGIS before taking it into Blender, for example to place my own buildings or objects on the correct location.

### Exercise A3: 3D building in Blender

**Result**

![Exercise A3 result: modelled building with windows, floors and a path](figures/track-a/a3_result.png)

Files: [`a3_exercise3.blend`](figures/track-a/a3_exercise3.blend), [`a3_exercise3.fbx`](figures/track-a/a3_exercise3.fbx)

**Reflection**

- **What did you do?**
  Starting from the footprint of exercise A2, I modelled the building in 3D in Blender. I extruded the footprint to the building height, split the facades into floors and windows, added the raised parts on the roof, and gave the walls, windows and roof their own materials. I exported the result as FBX so it can be used in other programs.
- **What did you struggle with, and how did you solve it?**
  Getting a regular pattern of windows on all the angled facades took the most time. Modelling every window by hand was too slow, so I used Blender's edit tools (loop cuts and inset/extrude of faces) to make the windows in one go per facade. Keeping the geometry clean so the materials were applied to the right faces also took a few tries.
- **How useful is it for your own digital twin? Will you use it in your final?**
  Detailed modelling by hand takes a lot of time, so I won't model a whole neighbourhood this way. It is useful for one or two key buildings where open data like 3D BAG does not give enough detail. I may use it in my final for a landmark building that needs more detail than the rest.

### Exercise A4: OSM to 3D model

**Result**

![Exercise A4 result: OpenStreetMap buildings and roads imported as 3D in Blender](figures/track-a/a4_result.png)

Files: [`a4_exercise4.qgz`](figures/track-a/a4_exercise4.qgz) (QGIS project), [`a4_exercise4.blend`](figures/track-a/a4_exercise4.blend), [`a4_exercise4.fbx`](figures/track-a/a4_exercise4.fbx)

**Reflection**

- **What did you do?**
  I made a 3D model of a larger area straight from OpenStreetMap. I selected the area, imported the OSM buildings and roads into Blender with the BlenderGIS add-on, and extruded the buildings to get a quick 3D city model. I exported the result as FBX so it can be used in Twinmotion in the next exercise.
- **What did you struggle with, and how did you solve it?**
  OSM data is not complete: many buildings have no height information, so they all get a default height, and some areas have few buildings mapped. The import also brings in a lot of roads and paths at once. I kept the selected area limited so Blender stayed responsive, and accepted the default heights for this exercise.
- **How useful is it for your own digital twin? Will you use it in your final?**
  OSM is a fast way to get the context of an area, especially roads, which 3D BAG doesn't have. For buildings I would rather use 3D BAG because it has measured heights. In my final I may use OSM for the road network and surrounding context and 3D BAG for the buildings.

### Exercise A5: Twinmotion

**Result**

Video of the Twinmotion scene: [`a5_twinmotion_video.mp4`](figures/track-a/a5_twinmotion_video.mp4) (59 MB, click **View raw** on GitHub to download)

The Twinmotion project file itself (about 700 MB) is too large for GitHub.

**Reflection**

- **What did you do?**
  I imported the 3D model into Twinmotion and turned it into a realistic visualisation. I applied materials, added vegetation and context, set the lighting, and rendered a short video that moves through the scene.
- **What did you struggle with, and how did you solve it?**
  The files get very large: the Twinmotion project is almost 700 MB and the first video export was over 180 MB. That is too big for GitHub, so I exported a shorter, smaller video (59 MB) to hand in. Getting a smooth camera path for the video also took a few attempts.
- **How useful is it for your own digital twin? Will you use it in your final?**
  Twinmotion makes results look good and is easy to understand for people without a GIS background, such as residents or decision makers. It is less useful for analysis, because the data behind the model is lost. I will probably use it for the final video of my digital twin.

---

## Track B – advanced

### Exercise B1: Cross-domain digital twin

**Result**

Neighbourhood digital twin of Twekkelerveld, Enschede (exercise 8), built from open data with Python and QGIS.

![Exercise B1 result: building opportunity scores in Twekkelerveld](figures/track-b/b1_result.png)

![Exercise B1: 3D map view in QGIS with buildings and tree canopy](figures/track-b/b1_3d_map_view.png)

Files in [`figures/track-b/twin_twekkelerveld/`](figures/track-b/twin_twekkelerveld/):

- [`data/processed/twin_twekkelerveld.gpkg`](figures/track-b/twin_twekkelerveld/data/processed/twin_twekkelerveld.gpkg): the GeoPackage with all layers
- [`area_manifest.json`](figures/track-b/twin_twekkelerveld/area_manifest.json) and [`outputs/columns_provenance.csv`](figures/track-b/twin_twekkelerveld/outputs/columns_provenance.csv)
- [`outputs/figures_of_record.json`](figures/track-b/twin_twekkelerveld/outputs/figures_of_record.json)
- [`scripts/`](figures/track-b/twin_twekkelerveld/scripts/): the Python scripts, run in order from `00_setup_check.py` to `06_integrate.py`
- [`twin_twekkelerveld.qgz`](figures/track-b/twin_twekkelerveld/twin_twekkelerveld.qgz): the QGIS project

Answers to the 20 exercise questions: [`b1_answers.md`](figures/track-b/b1_answers.md)

**Reflection**

- **What did you do?**
  I built a small digital twin of the neighbourhood Twekkelerveld in Enschede from open data only. Python scripts download the official CBS neighbourhood boundary, the BAG buildings and 3D BAG heights, AHN elevation data, PVGIS solar data and OpenStreetMap bus stops and charging points. They combine three domains in one building table: energy (estimated gas demand and rooftop solar potential), ecology (tree canopy within 25 m, from AHN) and mobility (distance to the nearest bus stop). Every column is labelled with its provenance class (registered, measured, modelled, derived or assumed). In QGIS I styled the result as a map of building opportunity scores and looked at it in a 3D map view.
- **What did you struggle with, and how did you solve it?**
  Setting up the Python environment with the geospatial packages took time before the scripts would run. The bigger challenge was understanding why the datasets don't line up perfectly: only 87.5% of buildings had a 3D BAG height, mostly new buildings built after the laser scan, and my dwelling count (2,385) was slightly higher than the CBS figure (2,351). Checking individual buildings in QGIS and reading `figures_of_record.json` helped me explain these differences instead of just accepting the numbers. Testing the tree height threshold (2 m instead of 3 m raised canopy cover from 8.5% to 11.5%) showed how much an assumption changes the outcome.
- **How useful is it for your own digital twin? Will you use it in your final?**
  Very useful. The approach of linking datasets through one "spine" (area code, building ID, coordinate system and date) and recording the provenance of every number is something I want to use in my final digital twin. The scripts can be pointed at another neighbourhood by changing the neighbourhood code, so I can reuse them for my own case study area.

### Exercise B2: Sensor data integration

**Result**

![Exercise B2 result](figures/track-b/b2_result.png)

_Optional: link to your code, an output file or an online result._

**Reflection**

- **What did you do?**
  _Your answer here._
- **What did you struggle with, and how did you solve it?**
  _Your answer here._
- **How useful is it for your own digital twin? Will you use it in your final?**
  _Your answer here._
