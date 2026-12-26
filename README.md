<p align="center">
  <img src="assets/banner.svg" alt="Coastal Bangladesh Flood Simulation" width="100%">
</p>

<h1 align="center">Coastal Bangladesh Flood Susceptibility, Exposure and 3D Inundation Scenarios</h1>
<p align="center"><em>Ensemble susceptibility, building-level exposure, shelter deficit and centimetre-scale 3D scenarios for six coastal districts</em></p>

<p align="center">
  <img src="https://img.shields.io/badge/districts-6-FFCD00?labelColor=000000" alt="6 districts">
  <img src="https://img.shields.io/badge/villages-6%2C908-FFCD00?labelColor=000000" alt="6,908 villages">
  <img src="https://img.shields.io/badge/buildings-1.91%20million-FFCD00?labelColor=000000" alt="1.91 million buildings">
  <img src="https://img.shields.io/badge/EB5%20AUROC-0.976-FFCD00?labelColor=000000" alt="EB5 AUROC 0.976">
  <img src="https://img.shields.io/badge/scenario-0%E2%80%93300%20cm-FFCD00?labelColor=000000" alt="0-300 cm scenario">
</p>

<p align="center"><strong>Mirza Md Tasnim Mukarram</strong></p>
<p align="center"><sub>University of Iowa, Iowa City, IA, USA</sub></p>

---

## 3D flood simulation: water rising 0 to 300 cm

<p align="center">
  <img src="assets/animated_flood.svg" alt="3D animated flood inundation, Mathabhanga village, water rising 0 to 300 cm" width="100%">
</p>
<p align="center"><sub><strong>3D scene, animated.</strong> Mathabhanga village (Batiaghata, Khulna): satellite-draped 3D terrain, 766 buildings and census population allocated to buildings, as water rises from 0 to 300 cm. Buildings below the water level turn red. The teal shelter is a proposed dummy shelter and is not counted.</sub></p>

<p align="center">
  <img src="assets/Fig15_3D_cm_scenario.svg" alt="3D centimetre scenario at 50, 100 and 200 cm, Mathabhanga village" width="100%">
</p>
<p align="center"><sub><strong>3D scene at 50, 100 and 200 cm.</strong> 50 cm: 25 of 766 buildings, population 133. 100 cm: 689 buildings, population 3,343. 200 cm: all 766 buildings, population 3,776.</sub></p>

<p align="center"><strong><a href="https://mirza9003.github.io/Coastal-flood-simulation/">Open the live web app: Ensemble-based Coastal Flood Simulation &amp; Exposure</a></strong></p>
<p align="center"><sub>Iowa black/gold web app with four steps: explore the Earth Engine map, configure the centimetre water-level scenario, run the embedded 3D simulation (0–300 cm, also at <a href="slider.html">slider.html</a>, self-contained and offline), and view results. GitHub Pages: Settings → Pages → Deploy from branch → <code>main</code> / root.</sub></p>

## Animated flood map: water rising 0 to 3 m

<p align="center">
  <img src="assets/animated_flood_map.svg" alt="Animated map: inundation screening as water level rises from 0 to 3 m across six coastal districts" width="100%">
</p>
<p align="center"><sub>Scenario replay across Khulna, Bagerhat, Barisal, Patuakhali, Noakhali and Feni. Blue is land below the water level on DeltaDTM bare-earth terrain referenced to mean sea level; the counter is people in buildings below that level. Bathtub screening only: polders, embankments and hydrodynamics are not modelled.</sub></p>

| Water level | People below level | Monte Carlo mean ± sd (σ = 0.5 m) |
|:--:|:--:|:--:|
| 0.5 m | 1.61 million | 2.19 ± 0.72 million |
| 1 m | 4.60 million | 4.25 ± 0.81 million |
| 2 m | 7.81 million | 7.62 ± 0.49 million |
| 3 m | 9.97 million | 9.98 ± 0.46 million |



## Live Earth Engine app: Ensemble-based Coastal Flood Simulation & Exposure

<p align="center"><strong><a href="https://ee-phdstudentuiowa.projects.earthengine.app/view/coastalfloodsimu">Open the live Google Earth Engine app</a></strong></p>

<p align="center">
  <img src="assets/Fig16_EE_app_screenshot.svg" alt="Earth Engine app screenshot: CFEPI priority index map with cyclone shelters and water-level scenario slider" width="100%">
</p>
<p align="center"><sub><strong>App screenshot.</strong> CFEPI priority index across the six coastal districts, with cyclone shelters shown as small gold dots and the centimetre water-level scenario slider in the sidebar (130 cm shown). The app provides nine map layers (EB5 susceptibility, building-level exposed population, age 65+, households, population share, CFEPI, triple hotspot and shelter capacity), district zoom, village click inspection, road and shelter toggles, and the 0-300 cm scenario slider with Monte Carlo uncertainty. Susceptibility is a relative score, not flood depth or probability; scenario counts are bathtub screening bounds.</sub></p>

## Overview

This repository presents a coastal flood study for six districts of Bangladesh — **Khulna, Bagerhat, Barisal, Patuakhali, Noakhali and Feni** — that moves in sequence from susceptibility mapping to decision-ready exposure and scenario simulation:

1. **Susceptibility** — five base learners (XGBoost, LightGBM, Random Forest, ANN, CatBoost) combined as ensembles **EB1–EB5**; the final map is **EB5**, the AUROC-weighted mean.
2. **Exposure** — village census population disaggregated to **1.91 million building footprints**, so exposed people are counted where buildings actually stand, not spread uniformly over village polygons.
3. **Priority** — the Coastal Flood Exposure Priority Index (**CFEPI**), shelter-capacity deficit and triple hotspots (high susceptibility + high population + low shelter capacity).
4. **Scenarios** — DeltaDTM bare-earth terrain referenced to mean sea level, with water levels of 0.5, 1, 2 and 3 m and Monte Carlo uncertainty.

## Highlights

| Result | Value |
|:--|:--:|
| EB5 susceptibility AUROC (spatial-block CV) | **0.976** |
| Very high susceptibility class | **39.1%** of the study area |
| Building-exposed population (High+ zones) | **2.67 million** |
| Exposed age 65+ / households | **0.16 million / 0.65 million** |
| Weakest shelter provision | **Barisal 110, Khulna 135** places per 1,000 exposed |
| Triple hotspot | **263 villages, 0.50 million** building-exposed people |
| Road exposure | **12,601 km** in High+ zones (43.3%) |
| Scenario, 1 m / 2 m water level | **4.60 / 7.81 million** people below level |

Counting population at building level matters: a uniform village-polygon assumption gives 5.60 million exposed, so the building-level estimate of 2.67 million is **52% lower**. Buildings are concentrated on relatively higher ground inside village boundaries.

## Figures

<p align="center"><img src="assets/Fig06_EB5_susceptibility.svg" alt="EB5 flood susceptibility map" width="100%"></p>
<p align="center"><sub>EB5 ensemble flood susceptibility, six coastal districts.</sub></p>

<p align="center"><img src="assets/Fig08_building_exposure.svg" alt="Building-level exposed population" width="100%"></p>
<p align="center"><sub>Building-level exposed population by district.</sub></p>

<p align="center"><img src="assets/Fig10_shelter_deficit.svg" alt="Shelter capacity deficit" width="100%"></p>
<p align="center"><sub>Usable cyclone-shelter capacity per 1,000 building-exposed people. Barisal and Khulna have the weakest provision.</sub></p>

<p align="center"><img src="assets/Fig12_triple_hotspot.svg" alt="Triple hotspot villages" width="100%"></p>
<p align="center"><sub>Triple-hotspot villages: high susceptibility, high population density and low shelter capacity.</sub></p>

<p align="center"><img src="assets/Fig14_scenario.svg" alt="Inundation scenario map and chart" width="100%"></p>
<p align="center"><sub>Inundation screening scenarios at 0.5, 1, 2 and 3 m (DeltaDTM-MSL).</sub></p>

## Methodology in brief

- **Susceptibility.** Ensembles EB1–EB5 combine XGBoost, LightGBM, Random Forest, ANN and CatBoost; EB5 weights each learner by spatial-block cross-validation AUROC. Susceptibility is a relative score, not a probability or a depth. Fixed thresholds are used for the main analysis; Jenks and quantile classifications are reported only as sensitivity checks.
- **Building population.** Village census population $P_v$ is allocated to building $i$ in proportion to footprint area, $P_i = P_v A_i / \sum_j A_j$, following Huang & Wang (2020), https://doi.org/10.1016/j.ijdrr.2020.101731
- **CFEPI.** $\mathrm{CFEPI} = 0.40\,S + 0.25\,E + 0.20\,V + 0.15\,A$, where $S$ is susceptibility, $E$ exposure, $V$ vulnerability and $A$ adaptive-capacity deficit, following the IPCC AR6 hazard–exposure–vulnerability framing. District ranking: Patuakhali 0.527, Khulna 0.505, Bagerhat 0.448, Barisal 0.430, Noakhali 0.423, Feni 0.411.
- **Scenarios.** Building ground elevation $z_i$ comes from DeltaDTM bare-earth terrain referenced to mean sea level. A building is below level $h$ when $z_i < h$, and $E(h) = \sum_i P_i\, I(z_i < h)$. Monte Carlo uncertainty uses $\sigma = 0.5$ m with 500 draws: at 1 m, $4.25 \pm 0.81$ million people; at 2 m, $7.62 \pm 0.49$ million.
- **Caveat.** Scenarios are bathtub screening. Polders, embankments and hydrodynamics are not modelled, so scenario extents are not predicted inundation. Shelter and road counts below level are lower bounds where terrain data are missing.

## Datasets

- DeltaDTM: https://doi.org/10.4121/21997565 — verify the MSL-version licence before journal use, or apply the datum offset to the CC BY original.
- Microsoft Global ML Building Footprints: https://github.com/microsoft/GlobalMLBuildingFootprints
- Google Open Buildings 2.5D Temporal: https://developers.google.com/earth-engine/datasets/catalog/GOOGLE_Research_open-buildings-temporal_v1 — building height used for visualisation only, never in headline counts.
- Private village census, cyclone-shelter and road data are **not** in this repository. They remain private and will be shared through restricted Zenodo access on request.

## Repository contents

| Path | Contents |
|:--|:--|
| `index.html` | Live web app (GitHub Pages): map explorer, scenario, embedded 3D simulation, results |
| `slider.html` | 3D centimetre slider, 0–300 cm, self-contained and offline |
| `assets/animated_flood.svg` | 3D animated inundation shown at the top of this page |
| `assets/animated_flood_map.svg` | Animated flood map, water rising 0 to 3 m |
| `assets/Fig15_3D_cm_scenario.svg` | 3D scene at 50, 100 and 200 cm |
| `assets/Fig*.svg` | Key figures |
| `tables/` | District exposure and scenario tables (CSV) |

## Citation

If you use this work, please cite the author and this repository. A manuscript is in preparation; citation details will be added here when available.

## Author

**Mirza Md Tasnim Mukarram**, University of Iowa.
