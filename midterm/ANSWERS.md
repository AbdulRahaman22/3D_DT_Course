# Midterm Assignment – Answer Sheet

**Student name:** Yakubu Abdul Rahaman (Student ID: 3297624)
**Date:** 16 December 2026

## Preparation: existing Digital Twins

### Example 1: Virtual Gothenburg – Sweden

**Link for access:** [City of Gothenburg – official project page](https://goteborg.se/wps/portal?uri=gbglnk%3A20221014142244389)

| Question | Answer |
| --- | --- |
| What is the goal of the Digital Twin? | To improve urban planning and coordination through a 3D representation of the municipality, supporting the assessment of existing conditions and future development scenarios. |
| What questions can it answer? | How might proposed developments affect the cityscape, traffic, sunlight, noise and exposure to heavy rainfall? How can alternative development scenarios be compared? |
| What is positive? | It integrates municipal geodata in a 3D model covering approximately 700 km². Parametric modelling and scenario visualization support collaboration across planning departments. |
| What would you have done differently? | I would add a lightweight public interface, community reporting of drainage problems and explicit flood-exposure indicators to improve accessibility and relevance to vulnerable communities. |
| Who are the target audience and stakeholders? | Municipal planners, city administration departments, infrastructure managers, researchers, industry partners and residents affected by development decisions. |
| How are outcomes measured? | Published examples include urban development pilot studies. Suggested measurable indicators are traffic volumes, shaded area, noise levels and buildings exposed to simulated flooding, compared between scenarios. The cited sources do not establish a formal project-wide KPI framework. |

**Supporting sources:** [City of Gothenburg – applications](https://goteborg.se/wps/portal?uri=gbglnk%3A2022101414224398); [RISE – Virtual Gothenburg Lab](https://www.ri.se/en/urban-development/social-sustainability-in-urban-development/project/virtual-gothenburg-lab).

### Example 2: Destination Earth – Climate Change Adaptation Digital Twin (European Union)

**Link for access:** [DestinE Climate DT platform](https://platform.destine.eu/climate-dt/)

| Question | Answer |
| --- | --- |
| What is the goal of the Digital Twin? | To support climate adaptation decisions by simulating future climate conditions and translating climate information into sector-specific impact indicators. |
| What questions can it answer? | How might extreme rainfall and other climate hazards change under warmer conditions? How could historical extreme events unfold in a different climate? What are the implications for hydrology and adaptation planning? |
| What is positive? | It combines observations, multiple climate models and impact-sector applications, with kilometre-scale simulations and historical and future scenarios. This supports evidence-based climate adaptation. |
| What would you have done differently? | I would connect the climate outputs to local high-resolution terrain, drainage and building data, and provide simplified dashboards for municipal authorities. The global model alone is not sufficiently detailed for street-level drainage design in Jengbayiri. |
| Who are the target audience and stakeholders? | Policymakers, climate scientists, adaptation planners, disaster-risk authorities and climate-sensitive sectors such as water management and energy. |
| How are outcomes measured? | Outputs include precipitation and hydrological indicators and differences between climate scenarios. Model evaluation uses comparisons with observations, reanalysis and other simulations through the AQUA framework. These are measures of simulated conditions and model quality, not proof of actual reductions in flood damage. |

**Supporting sources:** [ECMWF – Climate Change Adaptation Digital Twin](https://destine.ecmwf.int/climate-digital-twin/); [European Environment Agency – Climate-ADAPT tool catalogue](https://climate-adapt.eea.europa.eu/en/navigator/tool-catalogue/climate-change-adaptation-digital-twin-destination-earth).

## 1. Decision Making

### 1.1 Your study case

**Study case:** Digital Twin for Drainage Infrastructure Planning and Flood Management in Jengbayiri, an informal urban settlement in Wa Municipality, Ghana.

**What is your Digital Twin goal?**

Develop a plan-driven digital twin that integrates terrain, drainage, buildings, roads and flood observations to support drainage investment, flood-risk reduction, development control and emergency preparedness. The project contributes to SDG 11.

**What questions can your Digital Twin answer?**

- Where should new drainage channels be installed to reduce exposure for the greatest number of buildings?
- Can additional housing be accommodated without increasing flood risk?
- Which households, roads and critical facilities are most exposed?
- Where are drainage gaps, damaged channels and recurring flood hotspots?
- How does terrain influence runoff, and which interventions could reduce flood risk most effectively?

**Who are your target audience and stakeholders?**

Add one row for each stakeholder.

| Stakeholder | Who are they? | What would make them happy? | What do they demand from a Digital Twin? | Geoinformation literacy (low / medium / high) | Domain knowledge of the theme (low / medium / high) |
| --- | --- | --- | --- | --- | --- |
| Wa Municipal Assembly | Municipal planning and infrastructure authority | Better allocation of scarce funds | Flood extent, exposure, drainage condition, capacity and connectivity | Medium–high: technical planning staff | High: infrastructure management |
| LUSPA | Land Use and Spatial Planning Authority | Safer development and effective development control | Flood-prone zones, elevation, runoff paths and land-use exposure | High: spatial planning | High: land-use regulation |
| NADMO | National Disaster Management Organization | Improved preparedness and response | Flood hotspots, depth, exposed facilities and road accessibility | Medium: operational mapping | High: disaster management |
| Community leaders | Local representatives | Evidence for infrastructure improvements | Clear maps of drainage gaps and vulnerable areas | Low–medium: local map use | High: local conditions |
| Residents | People living in Jengbayiri | Reduced flooding and safer access | Understandable flood-risk maps and drainage information | Low: nontechnical audience | High: lived experience |
| NGOs | Organizations supporting settlement improvement | Evidence for targeted interventions | Exposure maps and intervention comparisons | Medium: project mapping | Medium–high: settlement improvement |

**Summary of the user requirements: what are the expected outcomes and measurements?**


**How will you measure these outcomes?**

Define a few SMART indicators. Each indicator must be Specific, Measurable, Achievable, Realistic and Timely.

| Indicator name | Description | Unit of measurement | Frequency |
| --- | --- | --- | --- |
| Flood extent | Area classified as flood-prone for each assessed scenario | ha | Each scenario and after major rainfall events when observations exist |
| Building exposure | Buildings intersecting mapped flood-prone zones | Count and % | Each scenario and quarterly data update |
| Drainage coverage | Mapped drainage length per study-area hectare | m/ha | Quarterly and after upgrades |
| Blocked or damaged drains | Surveyed drainage segments recorded as blocked or damaged | Count | Monthly during rainy season |
| Flood frequency | Reported flood incidents within the study area | Count per month | Monthly during rainy season |
| Intervention effectiveness | Change in exposed building count relative to baseline under comparable conditions | % reduction | Before and after each intervention |
| Road exposure | Road length intersecting flood-prone zones | m | Each scenario |

*Measurement units and frequencies are proposed SMART operational definitions; the report does not specify them.*

Add as many indicators as you need.

## 2. Collection and Interactions

### 2.1 Data needs

Explain which data you need, whether it is available, and whether it is open source or proprietary.

| Data needed | Purpose in the Digital Twin | Available? (yes / no / partly) | Open source or proprietary | Source and link | How you will collect or access it |
| --- | --- | --- | --- | --- | --- |
| Buildings | LoD1 blocks and exposure assessment | Partly | ODbL | OpenStreetMap | Extract footprints as GeoJSON; validate coverage and approximate heights |
| Roads | Accessibility and exposure | Partly | ODbL | OpenStreetMap | Extract road network as GeoJSON |
| Drainage channels | Connectivity, gaps and condition | Partly | Mixed | OSM and field surveys | Map channels and record condition in GeoPackage |
| DEM | Elevation, slope, flow direction and accumulation | Yes (source identified) | Open | Copernicus DEM / SRTM | Download GeoTIFF and clip to study area |
| Satellite imagery | Settlement mapping and validation | Partly | Proprietary | Bing / Esri | Access under provider terms; do not redistribute |
| Administrative boundaries | Define study extent | Partly | Open | Ghana / Open Data | Obtain GeoJSON and verify local boundary |
| Flood observations | Hotspot validation and monitoring | Partly | Project license | Community survey | Collect georeferenced observations in CSV |
| Rainfall | Flood analysis and event comparison | Partly | Source-dependent | Meteorological department | Request rainfall records in CSV |
| Building heights, facilities and population | 3D modelling and exposure assessment | Partly | Not specified | Field verification / source to be confirmed | Collect or request suitable records; protect household information |

*Availability is indicative, not verified acquisition. The report names providers but does not supply URLs.*


## 3. Process and Analysis

### 3.1 How can the data interact with each other?

The DEM supplies elevation, slope, flow direction and accumulation. These outputs are combined with drainage networks to identify runoff paths and drainage gaps. Flood-risk layers are overlaid with buildings, roads and facilities to estimate exposure. Community flood observations validate hotspots, while rainfall records support event analysis when available. All layers are integrated in PostGIS and displayed in the LoD1 model. Updated observations support monitoring and comparison of intervention scenarios.

### 3.2 How can you process the data?

Acquire and clip data to the study area; clean, validate and harmonize coordinate systems; create a spatial database; map drainage channels; derive terrain and hydrological indicators; generate LoD1 building blocks using approximate heights; identify flood hotspots and assess exposure; compare drainage scenarios; publish services and develop the dashboard. Flood depth and hydraulic intervention effects require suitable additional data and modelling, which the report does not specify. Protect sensitive survey records and proprietary imagery.

### 3.3 Flowchart 
[Flow Chartof the Digital Twin](figures/flow chart.png)

Show the relationships and processes that need to occur in your Digital Twin. Save an image in `figures/` or write the flowchart in [Mermaid](https://docs.github.com/en/get-started/writing-on-github/working-with-advanced-formatting/creating-diagrams).

### 3.4 Methods and tools

| Step | Method | Tool | Why this choice? |
| --- | --- | --- | --- |
| Data acquisition | OSM extraction and field mapping | OSM API, field surveys | Obtain buildings, roads and drainage observations |
| Preprocessing | Cleaning, clipping and CRS harmonization | QGIS (proposed) | Integrate consistent spatial layers |
| Storage | Spatial database | PostGIS | Centralized storage and updating |
| Terrain analysis | Slope, flow direction and accumulation | QGIS (proposed) | Identify runoff paths and low-lying areas |
| Drainage analysis | Connectivity and gap assessment | QGIS / PostGIS (proposed) | Identify infrastructure priorities |
| Exposure analysis | Spatial overlay | QGIS / PostGIS (proposed) | Identify exposed buildings and roads |
| 3D modelling | LoD1 building blocks and terrain | CityJSON; modelling software to be selected | Practical detail for infrastructure planning |
| Service publication | Interoperable web services | OGC WMS, WFS, CityJSON, 3D Tiles | Support sharing and web visualization |
| Dashboard | Interactive 3D viewer and scenario comparison | Web platform to be selected | Support stakeholder decisions |


## 4. Insights

### 4.1 UI mockup




*Source: proposed dashboard layout, page 12 of the attached report.*

### 4.2 User interaction and expected outcomes

**How does the user interact with the Digital Twin?**

Users can pan, zoom and explore the 3D settlement, toggle layers, query individual features, filter by risk level, inspect drainage gaps and compare existing and proposed drainage plans. The dashboard combines a digital twin viewer, layers panel, interactive 3D terrain, analysis panel, scenario modelling panel and planning recommendations panel.

**What are the expected outcomes?**

Expected outcomes include identification of flood hotspots, exposed buildings and roads, drainage gaps and priority investment locations; improved development control and emergency preparedness; evidence for community advocacy; and monitoring of intervention effectiveness. If full web deployment is not feasible, the fallback is a 3D drainage-focused model, flood-risk maps and indicators, intervention scenarios and a prototype dashboard. These are intended outputs, not completed or validated results.


## Source

Yakubu Abdul Rahaman. *Digital Twin for Drainage Infrastructure Planning and Flood Management in Jengbayiri, an Informal Urban Settlement in Wa Municipality, Ghana.* Attached project report, pp. 1–14.
