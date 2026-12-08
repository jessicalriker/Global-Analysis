# MB5370: Global Scale Analysis

This repository contains my coursework, Google Earth Engine JavaScript scripts, exported outputs, and Quarto documentation for Module 05 
(Global Scale Analysis) of MB5370: Techniques in Marine Biology 1 (Environmental Computing) at James Cook University (JCU).  The module introduces 
cloud-based geospatial computing in Google Earth Engine (GEE) using JavaScript to analyse global remote sensing and spatial datasets, communicate 
findings through interactive geospatial visualisations, and evaluate progress toward global conservation targets.  Across the workshops, the work 
progresses from navigating the Earth Engine Code Editor, JavaScript fundamentals, data structures (`Image`, `Feature`, `ImageCollection`, and 
`FeatureCollection`), and map visualisation to metadata and spatial filtering, image math and terrain computation, region and image reducers, mapping 
the world's deep ocean ecosystems, quantifying coastal development via nighttime lights and gridded population change, and assessing shallow coral 
reef cover around field research stations using the Allen Coral Atlas.

The repository is configured as an RStudio Project (`Global Analysis.Rproj`) with `.gitignore` and `README.md` at the root alongside the Earth Engine 
scripts migrated from GEE version control: `01_javascript_introduction`, `02_3.9_Assignment`, `02_Filters_and_Computations`, 
`02_Filters_and_Computations (copy)`, `03_Assets`, `03_Nightlights_in_Global_Coastlines`, and `04_Allen_Coral_Atlas`.  All scripts are compiled and 
documented in `Earth_Engine_Scripts.qmd` and rendered to `Earth_Engine_Scripts.html` (with supporting libraries in `Earth_Engine_Scripts_files/libs/`) 
for GitHub Pages and ePortfolio presentation.  Exported summary tables and visualizations from the Allen Coral Atlas research station analysis are 
stored at the repository root as `ACA_Stations_Ranked_Table.csv`, `ACA_Stations_Ranked_Table.md`, `ACA_Stations_Ranked_Table.png`, and 
`ACA_Stations_Sorted_LowCost.csv`.

Datasets used across these scripts are accessed directly through the Google Earth Engine Data Catalogue as well as external vector uploads. Foundational 
exercises use global elevation data (`CGIAR/SRTM90_V4`), World Database on Protected Areas polygons (`WCMC/WDPA/current/polygons`), national boundaries 
(`USDOS/LSIB_SIMPLE/2017`), `WORLDCLIM/V1/MONTHLY` climate layers, and `LANDSAT/LC08/C02/T1_TOA` imagery.  Problem-based global analyses incorporate 
`NOAA/NGDC/ETOPO1` bedrock bathymetry paired with marine vector layers for deep ocean ecosystem mapping, `CIESIN/GPWv411/GPW_Population_Count` and 
`NOAA/DMSP-OLS/NIGHTTIME_LIGHTS` with global grids and coastline masks for coastal development assessment, and Allen Coral Atlas benthic habitat data 
buffered around Great Barrier Reef and international research stations (including Heron, Hamilton, Lizard, Daydream, and Orpheus Islands). To reproduce 
or review the work, open `Earth_Engine_Scripts.html` directly or copy individual script files into the Google Earth Engine Code Editor 
(`code.earthengine.google.com`) with an active Earth Engine account.
