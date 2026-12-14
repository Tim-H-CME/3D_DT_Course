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
  One of the difficulties I encountered was determining the correct resolution of the heightmap in TerreSculptor. Initially, it was unclear where I could find the current resolution and which values I needed to select. I solved this by checking the status bar at the bottom of the application and selecting the closest supported resolution (2017 × 4033). I also experienced some difficulties with importing and positioning the building models in Blender. By repeating the import and export process and checking the scale and positioning, I managed to obtain the desired result.
- **How useful is it for your own digital twin? Will you use it in your final?**
  This exercise is very relevant to my own digital twin, which focuses on flood scenarios in Kampen. Accurate terrain elevation is essential for determining potential water depths and identifying vulnerable areas. The 3DBAG models can also help visualise which buildings are affected by flooding. I intend to use both AHN and 3DBAG in my final assignment. However, I expect LoD1.2 to be sufficient for my application, as detailed roof structures add little value to the flood analysis. I would also preserve the original georeferenced elevation data for calculations to avoid losing accuracy during conversion. This exercise taught me that the required level of detail should depend on the purpose of the digital twin.

### Exercise A2: QGIS to Blender

**Result**

![Exercise A2 result: QGIS map and extruded building footprint in Blender](figures/track-a/a2_result.png)

Files: [`a2_exercise2.qgz`](figures/track-a/a2_exercise2.qgz) (QGIS project), [`a2_exercise2.blend`](figures/track-a/a2_exercise2.blend) (Blender file)

**Reflection**

- **What did you do?**
  In this exercise, I designed a new building on the University of Twente campus using QGIS. I created a building footprint and used the Buffer and Difference tools to create an inner courtyard containing water. I also connected this water feature to the existing water network. Afterwards, I exported both layers as shapefiles and imported them into Blender using the BlenderGIS add-on, where I turned the 2D building footprint into a 3D model.
- **What did you struggle with, and how did you solve it?**
  I struggled with connecting the different water polygons correctly. Initially, I could not find the snapping tool in QGIS, which turned out to be hidden in a separate toolbar. In Blender, merging the vertices was also confusing because the operation did not seem to change anything visually. I learned that vertices can have exactly the same coordinates while still being separate points. Using the Merge by Distance function and checking the number of removed vertices helped me understand how to verify whether the operation was successful.
- **How useful is it for your own digital twin? Will you use it in your final?**
  This exercise was useful for understanding how 2D geographical data can be converted into 3D objects. For my flood digital twin in Kampen, the QGIS tools are particularly relevant for processing building footprints, water surfaces and other geographical features. However, manually modelling every building in Blender would be too time-consuming for an entire neighbourhood. I therefore expect to use existing 3DBAG models and automated data processing for my final assignment. I will mainly apply the knowledge gained about spatial accuracy, coordinate systems and preparing geometries for 3D visualisation.

### Exercise A3: 3D building in Blender

**Result**

![Exercise A3 result: modelled building with windows, floors and a path](figures/track-a/a3_result.png)

Files: [`a3_exercise3.blend`](figures/track-a/a3_exercise3.blend), [`a3_exercise3.fbx`](figures/track-a/a3_exercise3.fbx)

**Reflection**

- **What did you do?**
  Starting from the footprint of exercise A2, I modelled the building in 3D in Blender. I extruded the footprint to the building height, split the facades into floors and windows, added the raised parts on the roof, and gave the walls, windows and roof their own materials. I exported the result as FBX so it can be used in other programs.
- **What did you struggle with, and how did you solve it?**
  GI initially struggled with assigning materials because the colours were not visible in the viewport. I solved this by switching to Material Preview and assigning materials to selected faces. Creating individual window frames was also challenging, as the inset tool initially only created an outer border around the entire selection. Enabling the Individual setting solved this problem. Additionally, irregularities in the mesh made it difficult to subdivide walls evenly. I learned that removing vertices can affect connected geometry and that additional cuts can help resolve these issues.
- **How useful is it for your own digital twin? Will you use it in your final?**
  Detailed modelling by hand takes a lot of time, so I won't model a whole neighbourhood this way. It is useful for one or two key buildings where open data like 3D BAG does not give enough detail. I may use it in my final for a landmark building that needs more detail than the rest.

### Exercise A4: OSM to 3D model

**Result**

![Exercise A4 result: OpenStreetMap buildings and roads imported as 3D in Blender](figures/track-a/a4_result.png)

Files: [`a4_exercise4.qgz`](figures/track-a/a4_exercise4.qgz) (QGIS project), [`a4_exercise4.blend`](figures/track-a/a4_exercise4.blend), [`a4_exercise4.fbx`](figures/track-a/a4_exercise4.fbx)

**Reflection**

- **What did you do?**
  In this exercise, I used OpenStreetMap data to create a 3D representation of the road network around the University of Twente. Using QGIS, I selected and classified different road types, including primary roads, residential roads, cycle paths and footpaths. I applied different buffer distances to give each road type a realistic width. Afterwards, I exported the different layers as shapefiles and imported them into Blender to prepare the network for 3D modelling.
- **What did you struggle with, and how did you solve it?**
  Initially, I struggled with understanding the purpose of buffering and how to select specific road types using expressions in QGIS. I also accidentally updated the attributes of all 1,282 features instead of only the 21 selected features. I solved this by resetting the attribute column and using the Update Selected function. During this process, I learned the difference between selecting features and editing their attributes. I also experienced some difficulties exporting shapefiles and entering Edit Mode in Blender. These issues helped me become more familiar with file management and object selection in both programs.
- **How useful is it for your own digital twin? Will you use it in your final?**
  OSM is a fast way to get the context of an area, especially roads, which 3D BAG doesn't have. For buildings I would rather use 3D BAG because it has measured heights. In my final I may use OSM for the road network and surrounding context and 3D BAG for the buildings.

### Exercise A5: Twinmotion

**Result**

Video of the Twinmotion scene: [`a5_twinmotion_video.mp4`](figures/track-a/a5_twinmotion_video.mp4) (59 MB, click **View raw** on GitHub to download)

The Twinmotion project file itself (about 700 MB) is too large for GitHub.

**Reflection**

- **What did you do?**
 In this exercise, I combined the results of the previous exercises into a 3D visualisation of the University of Twente campus using Twinmotion. I imported the terrain, road network, existing buildings and my own building model. I applied materials, modified the terrain, added water and vegetation, and created a video to showcase the final environment.
- **What did you struggle with, and how did you solve it?**
  One of the main difficulties was assigning different materials to the imported buildings. Initially, all buildings shared the same placeholder material, causing every surface to change simultaneously. I investigated the material assignments and resolved the issue by correcting the import. Additionally, the Twinmotion version used in the instructions differed from my version, making it difficult to locate certain tools, such as terrain sculpting. I solved this by exploring the properties panel and consulting additional documentation.
- **How useful is it for your own digital twin? Will you use it in your final?**
  I found Twinmotion particularly useful for creating realistic visualisations and communicating spatial information to stakeholders. However, manually adding vegetation and modifying terrain can be time-consuming and may introduce differences from the real-world situation. For my own digital twin, the usefulness of Twinmotion depends on the intended use case. Since my main interest lies in the functional and analytical capabilities of a digital twin, I would primarily consider using Twinmotion for the final presentation and visualisation of the model.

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
  When I lowered the canopy height threshold from 3 m to 2 m, Python could not overwrite the canopy raster because QGIS still had it open. I closed QGIS, reran the script, and found that estimated canopy cover rose from 8.5% to 11.5%. I then restored the 3 m threshold before exporting the final results. I also found that my first map was hard to read. Replacing the solid boundary fill with a thin outline and removing the busy basemap made the differences between buildings easier to see.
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
