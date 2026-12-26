<p align="center">
  <img src="assets/banner.svg" alt="Ensemble-based Coastal Flood Simulation and Exposure — University of Iowa" width="100%">
</p>

<p align="center">
  <a href="https://mirza9003.github.io/Coastal-flood-simulation/"><img src="https://img.shields.io/badge/LIVE_WEB_APP-Open-FFCD00?style=for-the-badge&labelColor=111111" alt="Live web app"></a>
  <a href="https://ee-phdstudentuiowa.projects.earthengine.app/view/coastalfloodsimu"><img src="https://img.shields.io/badge/EARTH_ENGINE_APP-Open-FFCD00?style=for-the-badge&labelColor=111111" alt="Earth Engine app"></a>
  <a href="https://mirza9003.github.io/Coastal-flood-simulation/slider.html"><img src="https://img.shields.io/badge/3D_SIMULATION-0--300_cm-FFCD00?style=for-the-badge&labelColor=111111" alt="3D simulation"></a>
</p>

<p align="center"><strong>Mirza Md Tasnim Mukarram</strong> &nbsp;·&nbsp; IIHR—Hydroscience and Engineering | Civil and Environmental Engineering, University of Iowa</p>

<p align="center"><em>Ensemble susceptibility, building-level exposure, shelter deficit and centimetre-scale 3D flood simulation for six coastal districts: Khulna · Bagerhat · Barisal · Patuakhali · Noakhali · Feni</em></p>

<p align="center"><img src="assets/steps.svg" alt="1 Explore map, 2 Configure scenario, 3 Run 3D simulation, 4 View results" width="100%"></p>

## Explore the coastal flood map

Open the live Earth Engine app, or use the built-in coastal demo. Susceptibility is a relative EB5 ensemble score at 30 m — it cannot predict flood depth, timing or event probability.

> **Note:** This repository visualizes precomputed research outputs. Building-level exposure places village census population on 1.91 million building footprints, proportional to footprint area. Full methodology is described in the accompanying manuscript.

<table>
<tr>
<td width="50%"><a href="https://ee-phdstudentuiowa.projects.earthengine.app/view/coastalfloodsimu"><img src="assets/card_gee.svg" alt="Earth Engine app" width="100%"></a></td>
<td width="50%"><a href="https://mirza9003.github.io/Coastal-flood-simulation/slider.html"><img src="assets/card_3d.svg" alt="3D centimetre simulation" width="100%"></a></td>
</tr>
<tr>
<td width="50%"><a href="https://mirza9003.github.io/Coastal-flood-simulation/"><img src="assets/card_scenario.svg" alt="Water-level scenarios" width="100%"></a></td>
<td width="50%"><a href="https://github.com/Mirza9003/Coastal-flood-simulation"><img src="assets/card_github.svg" alt="GitHub repository" width="100%"></a></td>
</tr>
</table>

<p align="center">
  <a href="https://ee-phdstudentuiowa.projects.earthengine.app/view/coastalfloodsimu"><img src="assets/Fig16_EE_app_screenshot.svg" alt="Earth Engine app screenshot" width="100%"></a>
</p>
<p align="center"><sub><strong>Live Earth Engine app.</strong> CFEPI priority index, cyclone shelters and centimetre water-level scenario slider.</sub></p>

---

## 3D flood simulation: water rising 0 to 300 cm

<p align="center">
  <img src="assets/animated_flood.svg" alt="3D animated flood inundation, Mathabhanga village, water rising 0 to 300 cm" width="100%">
</p>
<p align="center"><sub><strong>3D scene, animated.</strong> Mathabhanga village (Batiaghata, Khulna): satellite-draped 3D terrain, 766 buildings and census population allocated to buildings, as water rises from 0 to 300 cm. Buildings below the water level turn red.</sub></p>

<p align="center">
  <img src="assets/Fig15_3D_cm_scenario.svg" alt="3D centimetre scenario at 50, 100 and 200 cm, Mathabhanga village" width="100%">
</p>
<p align="center"><sub><strong>3D scene at 50, 100 and 200 cm.</strong> 50 cm: 25 of 766 buildings, population 133. 100 cm: 689 buildings, population 3,343. 200 cm: all 766 buildings, population 3,776.</sub></p>

<p align="center"><strong><a href="https://mirza9003.github.io/Coastal-flood-simulation/">Open the live web app</a></strong> &nbsp;·&nbsp; <strong><a href="https://mirza9003.github.io/Coastal-flood-simulation/slider.html">Run the 3D simulation</a></strong> &nbsp;·&nbsp; <strong><a href="https://ee-phdstudentuiowa.projects.earthengine.app/view/coastalfloodsimu">Open the Earth Engine app</a></strong></p>

## Live Earth Engine app

<p align="center">
  <img src="assets/Fig16_EE_app_screenshot.svg" alt="Earth Engine app: CFEPI priority index map with cyclone shelters and water-level scenario slider" width="100%">
</p>
<p align="center"><sub><strong>Earth Engine app.</strong> CFEPI priority index across the six coastal districts, cyclone shelters as small gold dots, and the centimetre water-level scenario slider (130 cm shown). Nine map layers, district zoom, village click inspection, and road and shelter toggles. Susceptibility is a relative score, not flood depth or probability.</sub></p>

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

## Overview

This repository presents a coastal flood study for six coastal districts — **Khulna, Bagerhat, Barisal, Patuakhali, Noakhali and Feni** — that moves in sequence from susceptibility mapping to decision-ready exposure and scenario simulation:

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

- DeltaDTM: https://doi.org/10.4121/21997565
- Microsoft Global ML Building Footprints: https://github.com/microsoft/GlobalMLBuildingFootprints
- Google Open Buildings 2.5D Temporal: https://developers.google.com/earth-engine/datasets/catalog/GOOGLE_Research_open-buildings-temporal_v1 — building height used for visualisation.
- Village census, cyclone-shelter and road source data are not included in this repository; access is available on request subject to data-sharing restrictions.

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
