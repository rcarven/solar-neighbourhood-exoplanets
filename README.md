# 🌌 Exoplanets in the Solar Neighbourhood (d < 10 pc): Curated Catalogue & ELT-PCS Visibility

[![Live Dashboard](https://img.shields.io/badge/▶_Live_Dashboard-Open_in_browser-blueviolet?style=for-the-badge)](https://rcarven.github.io/solar-neighbourhood-exoplanets/)

![Python](https://img.shields.io/badge/Python-3776AB?style=flat&logo=python&logoColor=white)
![Pandas](https://img.shields.io/badge/Pandas-150458?style=flat&logo=pandas&logoColor=white)
![Jupyter](https://img.shields.io/badge/Jupyter-F37626?style=flat&logo=jupyter&logoColor=white)
![License: MIT](https://img.shields.io/badge/License-MIT-yellow.svg)
![Planets](https://img.shields.io/badge/Planets-132-blueviolet)
![Status](https://img.shields.io/badge/Status-Active-brightgreen)

🔗 **Live dashboard (no installation needed): <https://rcarven.github.io/solar-neighbourhood-exoplanets/>**

Developed during a research internship at the **Centro de Astrobiología (CAB, CSIC-INTA)** by an undergraduate physics student at **Universidad Complutense de Madrid (UCM)**. The work was presented as a poster at the **SEA (Sociedad Española de Astronomía) conference**.

---

## 📌 Executive Summary

**Problem.** Information on the exoplanets around our nearest stars (within 10 parsecs of the Sun) is spread across several excellent resources (Exoplanet.eu, the NASA Exoplanet Archive). Each one is built for its own purpose, with its own naming conventions, units, reference values and update schedule. As a result, getting a single, consistent view of this specific neighbourhood means combining them by hand and checking which value is the most recent and where it comes from.

**Solution.** A reproducible Python/Pandas pipeline merges the sources into one master catalogue (`data/Exoplanets_SolarNeighbourhood_Catalogue.csv`). It matches planets across sources, recomputes distances from Gaia parallaxes, applies documented manual literature corrections, derives habitable-zone (HZ) limits and planet size classes, and tags every key parameter with a clickable reference to its source. The same catalogue then feeds three interactive web pages.

**Impact.** Researchers and non-specialists can open one link and browse, filter and visualise **132 planets around 66 stars**. Each number can be traced to its origin. Adding newly published planets means updating the input files and re-running the notebooks, with no manual editing of the final tables. The same data is used to evaluate which planets could be directly imaged by the **Planetary Camera and Spectrograph (PCS)** of the **Extremely Large Telescope (ELT)**, building on the visibility framework of Kasper et al. (2021).

---

## 🔄 Data Pipeline & Architecture

```
 Exoplanet.eu  ─┐
 NASA Exoplanet ├─►  01 Ingest, merge &      ─►  Master catalogue   ─►  02 Interactive table    ─┐
 Archive        │      clean (Pandas)             (single source of      03 System architectures   ├─► docs/ (GitHub Pages
 Cif25 (FITS)  ─┤      + Gaia distances           truth, CSV)            04 ELT-PCS visibility    ─┘    dashboard)
 Gaia DR3      ─┤      + manual patches
 Manual fixes  ─┘      + HZ & size classes
```

| Stage | What happens | Notebook |
| :--- | :--- | :--- |
| **1. Ingestion & merge** | Loads the Exoplanet.eu base table, appends newly published planets (NASA Exoplanet Archive), and cross-matches stellar parameters with the Cif25 catalogue (FITS table). | `01_data_pipeline.ipynb` |
| **2. Cleaning & standardisation** | Unifies planet and star names, injects Gaia DR3 / Hipparcos-based distances with propagated uncertainties, applies a patch file of manual literature corrections, and converts to Earth units. | `01_data_pipeline.ipynb` |
| **3. Traceability** | Every tracked parameter (period, mass, radius, semi-major axis, eccentricity, stellar Teff, etc.) gets a `*_ref` column linking to the source paper. Colours show the origin: Cif25, Exoplanet.eu or NASA. | `01_data_pipeline.ipynb` |
| **4. Derived quantities** | Conservative and optimistic habitable-zone limits (Kopparapu et al. 2013, 2014), equilibrium temperature (Bond albedo = 0), and a theoretical radius fallback from mass (mxlib relations) with a size category. | `01_data_pipeline.ipynb` |
| **5. Web export** | Generates the interactive HTML table, the HZ architecture plots and the ELT-PCS visibility plot, all published through GitHub Pages. | `02`, `03`, `04` |

**Tools:** Python, Pandas, NumPy, Astropy, Plotly, Matplotlib, Jupyter, HTML/JS (GitHub Pages) and TOPCAT, used for catalogue cross-matching and inspection.

---

## 🗂️ Repository Structure

```
solar-neighbourhood-exoplanets/
├── data/
│   └── Exoplanets_SolarNeighbourhood_Catalogue.csv   # Master catalogue (132 rows x 153 columns)
├── notebooks/
│   ├── 01_data_pipeline.ipynb                        # Merge, clean, correct, derive -> master CSV
│   ├── 02_table_generator.ipynb                      # Master CSV -> interactive HTML table
│   ├── 03_systems_architecture.ipynb                 # Orbits vs habitable zones (Plotly)
│   └── 04_PCS_Visibility_SolarNeighbourhood.ipynb    # ELT-PCS detectability simulation
├── docs/                                             # Published dashboard (GitHub Pages)
│   ├── index.html                                    # Landing page / entry point
│   ├── exoplanets_catalogue.html                     # Interactive catalogue table
│   ├── exoplanets_system_architecture.html           # System architectures & HZ
│   └── exoplanets_visibility.html                    # ELT-PCS visibility plot
├── requirements.txt                                  # pip dependencies
├── environment.yml                                   # conda environment
├── LICENSE                                           # MIT
└── README.md
```

---

## 🚀 Quickstart / How to Run

**View only:** open the [live dashboard](https://rcarven.github.io/solar-neighbourhood-exoplanets/). To inspect the data, open `data/Exoplanets_SolarNeighbourhood_Catalogue.csv` in Excel or any CSV viewer.

**Re-run the pipeline** (Python 3.10+):

```bash
git clone https://github.com/rcarven/solar-neighbourhood-exoplanets.git
cd solar-neighbourhood-exoplanets

# Option A: pip
pip install -r requirements.txt
# Option B: conda
# conda env create -f environment.yml && conda activate solar-neighbourhood

jupyter notebook notebooks/
```

Run the notebooks in order:

1. `01_data_pipeline.ipynb`: builds the master catalogue and prints a summary of detection methods, planet status, HZ zones and size categories.
2. `02_table_generator.ipynb`: writes `exoplanets_catalogue.html`.
3. `03_systems_architecture.ipynb`: writes the HZ architecture plots.
4. `04_PCS_Visibility_SolarNeighbourhood.ipynb`: computes angular separation and contrast, then writes the ELT-PCS interactive plot.

> **ℹ️ Notes on paths and inputs**
> * File names are set in one "Inputs and Outputs" cell at the top of each notebook, using paths relative to the notebook's working directory. Notebooks 02–04 read `Exoplanets_SolarNeighbourhood_Catalogue.csv`, so place a copy next to them (or edit the path) to run from the provided data. Copy the generated HTML into `docs/` to update the dashboard.
> * Notebook 01 needs raw inputs that are **not in this repository** because of size and licensing: `eu_actualizado_cif2025.csv`, `nuevos_planetas.csv`, `eu_cif2025corr.fit`, `distancias_gaia.csv`, `discovery_refs.csv` and `correcciones_manuales.csv`. Without them, use the provided master catalogue to run notebooks 02–04.

---

## ✅ Data Quality & Maintenance Notes

**Latest update (December 2026):** the catalogue was refreshed with planets from papers published in summer 2026. It now has **132 planets around 66 host stars** (previously 130). The four notebooks and the three dashboard pages were regenerated from it.

| Parameter | Value |
| :--- | :--- |
| Planets / host stars | 132 / 66 (every planet name is unique) |
| Status | 103 Confirmed · 22 Candidate · 7 Discarded (all tracked, never silently deleted) |
| Distance range | 1.30 – 10.00 pc (all 132 rows populated) |
| Detection methods | RV 114 · Transit + RV 12 · RV + Astrometry 4 · TTV 1 · Astrometry 1 |
| Size categories | Terrestrial 62 · Sub-Neptune 49 · Gas Giant 13 · Ice Giant 8 |
| HZ classification | Too hot 67 · Too cold 28 · Conservative HZ 17 · Optimistic HZ 10 · No data 10 |
| Primary sources | Cif25, Exoplanet.eu, NASA Exoplanet Archive, Gaia DR3 |

**Conventions and checks applied**
* **Naming:** `snake_case` columns. `*_error_min` / `*_error_max` hold uncertainties, `*_ref` holds the source link, `*_earth` means Earth units, and `*_th` means a theoretical or fallback value. Measured values are always preferred over inferred ones, and the origin of each fallback is recorded (`mass_earth_th_source`, `radius_earth_th_source`).
* **Cross-source reconciliation:** planets are matched by name across Exoplanet.eu, NASA and Cif25. Manual literature corrections are applied from a dedicated patch file rather than by editing the output.
* **Traceability:** colour-coded source links per parameter, so any value can be checked against its paper.
* **Built-in diagnostics:** notebooks 01 and 04 print summary tables (counts by status, method, HZ zone and category, plus mass and radius source diagnostics) after every run. Compare them with the table above to spot unexpected changes.
* **Reproducibility:** all file paths sit in one configuration cell, the pipeline is fully scripted (no manual steps between raw inputs and the CSV), and dependencies are pinned by minimum version in `requirements.txt` and `environment.yml`.

---

## 📚 References & Acknowledgements

*This research has made use of the NASA Exoplanet Archive, which is operated by the California Institute of Technology, under contract with the National Aeronautics and Space Administration under the Exoplanet Exploration Program.*

If you use this repository or its data pipelines, please consider citing the original sources:

**Primary Data Sources & Frameworks:**
* **NASA Exoplanet Archive:** Christiansen, J. L. et al. (2025). *The NASA Exoplanet Archive and Exoplanet Follow-up Observing Program*. PSJ.
* **Exoplanet.eu:** Schneider, J. et al. (2011). *Defining and cataloging exoplanets: the exoplanet.eu database*. A&A.
* **Stellar Parameters:** Cifuentes, C. et al. (2025). *CARMENES input catalogue of M dwarfs: IX*. A&A.
* **Distances & Parallaxes:** Gaia Collaboration et al. (2016, 2023). *The Gaia mission* & *Gaia Data Release 3*. A&A.

**Models & Code Implementations:**
* **Habitable Zones:** conservative and optimistic limits from Kopparapu, R. K. et al. (2013, 2014).
* **Mass-Radius Relations:** theoretical radii and planet classifications use the piecewise empirical relations implemented in Jared Males' [mxlib framework](https://jaredmales.github.io/mxlib-doc/), derived from Rogers, L. A. (2015), Marcy, G. W. et al. (2014), and Fortney, J. J. et al. (2007, 2010).
* **ELT-PCS Observability Calculations:** angular separations and reflected-light contrasts are simulated using the Python orbital solutions framework by Pearce, L. A., Males, J. R., & Limbach, M. A. (2025).
* **Instrument Specifications:** the detectability threshold and contrast curves for the ELT Planetary Camera and Spectrograph are adapted from the roadmap by Kasper, M. et al. (2021).

**Software & Tools:**
* **TOPCAT:** Taylor, M. B. (2005).
* Analysis and visualisations were built with `pandas`, `numpy`, `plotly`, `matplotlib` and `astropy` (Astropy Collaboration).

## 📄 License

This project is open-source under the MIT License. The data is derived from public catalogues; if you use this curated dataset or pipeline, please cite the original sources. Special thanks to Dr. J.A. Caballero for his guidance during this research.

## 👤 Author

**Rafael Carmona Vendoiro** — Physics Undergraduate, Universidad Complutense de Madrid  
📧 rcarmo02@ucm.es · [GitHub](https://github.com/rcarven)
