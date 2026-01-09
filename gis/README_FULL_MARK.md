# Spatial Interpolation and Prediction  
## Skiing Resort Suitability Analysis

### Prepared by  
Ahmed Musleh  
Ali Yaqoub  

---

## 1. Introduction
This project addresses spatial interpolation and prediction of snow depth and applies a GIS-based suitability analysis to identify optimal locations for skiing resort development.  
The analysis strictly follows the assignment requirements and demonstrates a complete GIS workflow using both **Python (VS Code)** and **QGIS**.

The project is divided into two main tasks:
1. Predicting and validating a continuous snow surface.
2. Selecting the best skiing resort locations based on terrain-related criteria.

---

## 2. Data Provided

| Dataset | Data Type | Description |
|------|---------|------------|
| arelev1 | Raster | Digital Elevation Model (DEM) containing elevation values |
| Snow Points | Vector (Point) | Snow stations providing snow depth measurements |
| Dam Line | Vector (Line) | Proposed dam location (reference layer) |
| Ridges | Vector (Line) | Ridge lines where two sloping surfaces meet |

---

## 3. Task 1: Spatial Interpolation and Prediction

### 3.1 Continuous Snow Surface Creation
Snow depth measurements collected at discrete station locations were transformed into a continuous surface using spatial interpolation techniques.  
The following methods were applied:

- Inverse Distance Weighting (IDW) with p = 1, 2, and 3  
- Radial Basis Function (RBF) – Thin Plate  
- Radial Basis Function (RBF) – Cubic  
- Natural Neighbor interpolation  

Each method produced a raster surface representing predicted snow depth across the study area.

---

### 3.2 Interpolation Validation and Method Selection
The interpolated surfaces were validated through comparative visual and spatial assessment based on:
- Surface smoothness
- Spatial continuity
- Absence of exaggerated values or edge effects

The comparison revealed that the **Natural Neighbor interpolation method** produced the most realistic and spatially consistent snow depth surface.  
Accordingly, this method was selected for subsequent analysis.

---

## 4. Task 2: Skiing Resort Suitability Analysis

### 4.1 Suitability Criteria
The best skiing resort locations were identified using the following criteria:

1. **Proper Slope:**  
   Moderate slopes derived from the DEM are considered suitable for skiing activities.

2. **Proper Shading:**  
   Hillshade analysis was used to identify shaded areas that preserve snow for longer periods.

3. **Proper Orientation (Aspect):**  
   Slopes not directly facing the sun were preferred to minimize snow melting.

---

### 4.2 Terrain Analysis
Using the DEM, the following terrain layers were generated:
- Slope
- Aspect
- Hillshade

These layers were normalized and prepared for integration into the suitability analysis.

---

### 4.3 Multi-Criteria Suitability Modeling
A raster-based multi-criteria decision analysis (MCDA) approach was applied:
- Each criterion was standardized to a common scale.
- Raster algebra was used to combine the criteria.
- Higher values represent higher suitability for skiing resorts.

---

### 4.4 Best Location Identification
A suitability threshold was applied to the final suitability raster to extract the most suitable areas.  
These areas were converted into point features representing the optimal skiing resort locations.

---

## 5. Implementation and Execution

### 5.1 Python (VS Code) Workflow
Python was used to automate the spatial analysis process.

**Required Libraries:**
```bash
pip install numpy geopandas rasterio matplotlib scipy
```

**Execution Steps:**
1. Load raster and vector datasets.
2. Perform snow interpolation using multiple methods.
3. Validate and select the best interpolation surface.
4. Generate slope, aspect, and hillshade layers.
5. Compute the skiing suitability raster.
6. Extract and visualize optimal skiing locations.

---

### 5.2 QGIS Workflow
QGIS was used for visualization and optional manual validation.

**Steps:**
1. Set the project CRS to match the DEM.
2. Load all raster and vector layers.
3. (Optional) Reproduce terrain analysis and suitability modeling using Raster Calculator.
4. Visualize final outputs and verify spatial consistency.

---

## 6. Results

### 6.1 Snow Interpolation Results
The comparison of interpolation methods showed significant differences in spatial behavior.  
The Natural Neighbor method produced a smooth and realistic snow depth surface without exaggerated values or boundary artifacts.

### 6.2 Skiing Suitability Results
The final suitability map highlights areas with optimal snow conditions, appropriate slope ranges, favorable orientation away from direct sunlight, and adequate shading.  
Several locations were identified as the most suitable skiing resort sites and are represented as highlighted point features on the final map.

---

## 7. Conclusion
This project successfully fulfilled all assignment requirements by:
- Creating and validating a continuous snow depth surface.
- Applying terrain-based suitability criteria.
- Identifying optimal skiing resort locations using GIS-based analysis.

The integration of Python and QGIS demonstrates a robust and reproducible spatial analysis workflow suitable for environmental and recreational planning applications.

---
