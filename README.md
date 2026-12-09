# Terrain-Based Vineyard Heat & Water Stress Risk - Sonoma County, California

# Project Overview
This project evaluates terrain-based heat and water stress risk within vineyard areas of Sonoma County, California. A digital elevation model (DEM) was used to derive slope and aspect surfaces, which were reclassified according to their potential contribution to heat stress. These factors were combined using a weighted risk model and intersected with vineyard polygons to identify risk classes within vineyard blocks.

The workflow produces a vineyard risk layer, acreage summaries by risk level, and priority irrigation monitoring zones representing the highest-risk vineyard areas.

# Research Question
Which vineyard areas in Sonoma County face the greatest potential heat and water stress due to steep terrain and increased afternoon solar exposure?

# Objectives
  - Derive slope and aspect from a DEM
  - Reclassify terrain variables into heat stress risk categories.
  - Combine terrain variables into a weighted stress-risk surface.
  - Identify vineyard areas of exposed to elevated terrain-driven stress.
  - Quantify vineyard acreage by risk category.
  - Delineate priority irrigation monitoring zones.

# Data Sources
  - Vineyard Polygons
    - California Natural Resources Agency: California Crop Mapping 
  - Elevation Data
    - Sonoma Veg Map: Sonoma County Vegetation Mapping & LiDAR Program
  - County Boundaries
    - ArcGIS Pro Living Atlas: USA Census Counties
   
# Workflow
1. Project vineyard polygons to the DEM coordinate system.
2. Generate slope and aspect rasters from the DEM.
3. Reclassify slope into risk categories.
4. Reclassify aspect into risk categories based on directional solar exposure.
5. Create a weighted stress-risk raster.
6. Convert the risk raster to polygons.
7. Intersect risk polygons with vineyard polygons.
8. Summarize vineyard acreage by risk level.
9. Extract highest-risk vineyard areas as priority irrigation monitoring zones.
10. Automate the workflow using ArcPy.

# Outputs
Vineyard Risk Layer
  - Classifies vineyard areas into relative terrain-driven stress categories.
      - Low Risk
      - Moderate Risk
      - High Risk
      - Extreme Risk
        
Risk Acreage Summary Table
  - Summarizes vineyard acreage by risk class

Priority Irrigation Monitoring Zones
  - Identifies vineyard areas classified as the highest stress-risk category for focused monitoring and management.

# ArcPy Automation
This repository includes an ArcPy automation that recreates the complete workflow from input datasets through final outputs.

Automation products include:
  - Projected Vineyard Layer
  - Slope Raster
  - Aspect Raster
  - Slope Risk Raster
  - Aspect Risk Raster
  - Weighted Stress Risk Raster
  - Stress Risk Polygons
  - Vineyard Risk Layer
  - Acreage Summary Table
  - Priority Irrigation Monitoring Zones

# Skills Demonstrated
  - DEM Processing
  - Terrain Analysis
  - Slope and Aspect Modeling
  - Raster Reclassification
  - Raster Algebra
  - Weighted Overlay Modeling
  - Raster-to-Vector Conversion
  - Spatial Overlay Analysis
  - Summary Statistics
  - ArcPy Automation
  - Agricultural GIS Applications

# Resulting Maps
1. Terrain-Based Vineyard Heat & Water Stress Risk
<img width="2550" height="3300" alt="Terrain-Based Vineyard Heat   Water Stress Risk" src="https://github.com/user-attachments/assets/315e268d-1146-46b3-b6a0-c2f8f57b7c58" />

2. Priority Irrigation Monitoring Zones
<img width="3300" height="2550" alt="Priority Irrigation Monitoring Zones - Sonoma County" src="https://github.com/user-attachments/assets/4f70adba-1b37-43c2-9636-43f375dd3f1e" />

# Author
Adrie Hippard

M.S. Geography & Environmental Sustainability (Geospatial Technologies)

University of Oklahoma
