# Exercise 8B – Answers to the questions

Neighbourhood digital twin of Twekkelerveld, Enschede (buurtcode BU01530301).
The same answers are in [`b1_exercise8b_answers.docx`](b1_exercise8b_answers.docx).

**Question 1.**
Practical: The script can retrieve the boundary using Twekkelerveld's neighbourhood code, so there's no manual tracing.
Scientific: The official boundary matches the area used for the CBS statistics and lets someone else repeat the analysis for the same area.

**Question 2.**
EPSG:4326 uses degrees, so calculations that assume metres would give incorrect distances, buffers, and areas. EPSG:28992 uses metres, so the script can correctly create a 100 m margin around the study area and calculate building footprints in square metres.

**Question 3.**
I would keep the assumptions unchanged so the two neighbourhoods can be compared using the same method. I would recalculate the solar yield for Aadorp using PVGIS, but keep the fallback value of 950 kWh/kWp for cases where PVGIS returns no result.

**Question 4.**
A representative point gives each building one location for assigning it to a neighbourhood. Requiring the entire footprint to be inside would exclude buildings that cross the boundary, while using any intersection could count the same building in two neighbouring areas.

**Question 5.**
My match rate was 87.5%, meaning 87.5% of the BAG buildings in Twekkelerveld had a 3D BAG height. A building may have been added to BAG after the laser scan used for 3D BAG, or the available scan points may have been too sparse to reconstruct its roof reliably. The three buildings I checked with missing heights were built in 2023 or 2026, so the timing of the scan is a plausible explanation.

**Question 6.**
The 3D BAG table has one row per roof part, but each row repeats the building's total flat and sloped roof areas. Using first takes each total once. Using sum would count it once per roof part.
`b3_h_50p` is the median elevation of each roof part above NAP. The script averages those elevations, weighting each roof part by its area so larger parts contribute more. It then subtracts the ground elevation (`b3_h_maaiveld`) to get the building's estimated height above local ground.

**Question 7.**
The model assigns each dwelling the same CBS neighbourhood average of 770 m³ of gas per year. Because both houses contain one dwelling, they get the same estimate. RVO's EP-Online dataset provides energy labels and performance indicators by address. A better model could use those indicators to give the houses different estimates if their energy performance differs.

**Question 8.**
My script counted 2,385 dwellings, compared with 2,351 in CBS. The ratio is 2,385 ÷ 2,351 ≈ 1.0145, so the BAG count is 34 dwellings higher, or about 1.45%. One possible reason is timing: the script uses a more recent BAG extract than the 2024 CBS figures, so new homes or conversions may have been added. Another is how dwellings are assigned to the neighbourhood: the script counts units by their building's representative point, which can affect the count for buildings along the boundary.

**Question 9.**
I would look up the Dutch emission factors for natural gas and electricity on https://co2emissiefactoren.nl/downloads/. I would record the year of the list in `area_manifest.json` because factors can change over time, for example as the electricity mix changes. Recording the year lets someone reproduce the calculation using the same factors.

**Question 10.**
The 25 m area around a building can extend across the neighbourhood boundary. Masking buildings throughout the download box prevents roofs just outside Twekkelerveld from being counted as canopy. The 1 m buffer also helps exclude roof overhangs and pixels along roof edges where the elevation raster and building footprints don't line up exactly.

**Question 11.**
Lowering the threshold from 3 m to 2 m increased estimated canopy cover from 8.5% to 11.5%, because vegetation between 2 and 3 m could now qualify. Raising the threshold to 5 m would decrease estimated cover by excluding shorter vegetation and lower parts of tree crowns.

**Question 12.**
The estimated canopy cover of 8.5% describes Twekkelerveld at the time of the AHN laser survey. Trees can grow, be planted, or be removed between surveys. Recording the survey year lets someone reproduce the estimate using the same data and helps them interpret changes when comparing it with a later survey.

**Question 13.**
Straight-line distance overstates access most where a barrier forces a detour. For example, a bus stop might be close across a railway, but residents have to walk to the nearest crossing. I would build a pedestrian network with `ox.graph.graph_from_polygon(..., network_type="walk")`, use `ox.distance.nearest_nodes()` to connect buildings and stops to the network, and use `ox.routing.shortest_path(..., weight="length")` to find the shortest walking route. I would compare routes to nearby stops because the closest stop in a straight line may require a longer walk than another stop.

**Question 14.**
I would put © OpenStreetMap contributors on the published map and link the credit to openstreetmap.org/copyright. For a printed map, I would write out the URL. This credits the source of the bus stop and charging point data and gives readers access to the licence information.

**Question 15.**
Building 0153100000234881 was built in 2008 (registered in BAG). The twin estimates annual gas demand at 18,480 m³ and rooftop solar potential at 88,303 kWh/year (both modelled). It calculates 0% canopy cover within 25 m, rounded to a whole percent, and a 67 m straight-line distance to the nearest mapped bus stop (both derived). Its high opportunity ranking depends on the exercise's chosen weights (assumed). The twin does not know the building's actual gas consumption, whether its roof can support solar panels, or the actual walking distance to the stop.

**Question 16.**
The municipality should agree on the weights with residents and relevant partners, based on what they want the score to prioritise. The twin should publish the weights and explain why they were chosen. In this exercise, gas demand and solar potential each get 35%, and low canopy cover and bus stop access each get 15%. Showing how the rankings change under different weights would make the effect of those choices visible.

**Question 17.**
I would use `figures_of_record.json` because it records each figure with its unit, provenance class, calculation basis, neighbourhood code, and date. This lets someone trace and reproduce the numbers on my slides. For example, the file records 8.5% canopy cover as a modelled figure based on AHN and the 3 m threshold. The console is useful for checking a run, but its output can include results from earlier runs, such as my 11.5% result from testing the 2 m threshold.

**Question 18.**
In `01_area.py`, `BUURTCODE = "BU01530301"` selects Twekkelerveld, and the comment beside it names Twekkelerveld and Enschede. In `twin_utils.py`, the output filename `twin_twekkelerveld.gpkg` also contains the neighbourhood name. The later scripts read the study boundary, bounds, and CBS figures from the outputs generated by `01_area.py`.
For Aadorp, I would use a fresh project folder so the run starts with an empty cache, replace `BUURTCODE` with Aadorp's CBS neighbourhood code, and rename the GeoPackage in `twin_utils.py` to `twin_aadorp.gpkg`. Then I would rerun the scripts in order to generate Aadorp's boundary, manifest, and results. I would keep the same modelling assumptions so the two neighbourhoods can be compared.

**Question 19.**

| Provenance class | Columns |
| --- | --- |
| Registered | 6 |
| Measured | 0 |
| Modelled | 14 |
| Derived | 12 |
| Assumed | 1 |
| **Total** | **33** |

Most columns are modelled or derived (26 of 33). Some use measured data as input, such as the AHN laser scans used to estimate canopy cover, but none of the columns is classified as directly measured. A planner could use the twin to identify buildings for further investigation, then verify the relevant estimates before making decisions about individual buildings.

**Question 20.**
I would use open PDOK aerial imagery taken as close as possible to the AHN survey date to manually trace tree crowns in several sample areas in Twekkelerveld. I would calculate the percentage of each sample area covered by the traced crowns and compare it with the modelled canopy percentage for the same area. I would also compare the outlines to see where the model misses visible crowns or counts other objects as trees.
