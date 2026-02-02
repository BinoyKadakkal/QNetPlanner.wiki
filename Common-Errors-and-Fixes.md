This section summarises frequent issues encountered while using QNetPlanner, their underlying causes, and recommended corrective actions.

---

### 1. Invalid or Missing Input Layers

**Symptom**

* Plugin fails to run
* Error message such as _“Invalid gateway layer”_ or _“Invalid DEM”_

**Cause**

* Input vector or raster layer cannot be loaded by QGIS
* Unsupported data source or corrupted file

**Fix**

* Verify that all input layers load correctly in QGIS before running QNetPlanner
* Use standard formats (e.g., GeoPackage, Shapefile, GeoTIFF)
* Ensure file paths are accessible and not locked by other applications

---

### 2. CRS Mismatch Between Layers

**Symptom**

* No sensors detected as visible
* Coverage map contains empty lists
* Unexpected optimisation results

**Cause**

* Gateway, sensor, and DEM layers use different coordinate reference systems
* DEM is not in a projected coordinate system (PCS)

**Fix**

* Ensure all layers use the **same projected CRS**, preferably **UTM**
* Avoid geographic CRS (e.g., EPSG:4326) for DEM-based analysis
* QNetPlanner automatically reprojects vector layers to match the DEM, but **DEM CRS must be correct and projected**

---

### 3. DEM Coverage Does Not Enclose All Features

**Symptom**

* Sensors or gateways are ignored during viewshed analysis
* Debug logs indicate features outside DEM extent

**Cause**

* DEM spatial extent does not fully cover gateway or sensor locations

**Fix**

* Use a DEM that completely encloses all gateway and sensor features
* Check DEM extent visually in QGIS prior to execution

---

### 4. No Sensors Selected After Optimisation

**Symptom**

* Optimisation completes but returns empty sensor selections

**Cause**

* Sensors are not visible from any gateway
* Sensor count requirements cannot be satisfied
* Gateway range or observer height too restrictive

**Fix**

* Increase gateway `range` or `height` attributes
* Verify viewshed rasters visually
* Reduce sensor count requirements or adjust gateway placement

---

### 5. Solver Failure or Fallback to Greedy Mode

**Symptom**

* Status reported as `"Greedy"`
* Objective value is missing (`None`)

**Cause**

* External ILP solver (CBC / GLPK) not available or fails to execute
* Infeasible constraint configuration

**Fix**

* Ensure PuLP is correctly installed
* Install a system solver such as **CBC (coin-or-cbc)** or **GLPK**
* Simplify constraints or reduce required sensor counts

_Note:_\
QNetPlanner automatically falls back to a greedy heuristic when exact optimisation is not feasible.

---

### 6. Unexpected Optimisation Results Due to Cost Attributes

**Symptom**

* Less obvious gateways selected over seemingly better ones

**Cause**

* Higher `cost` values assigned to certain gateways or sensors
* Costs act as **penalties**, not priorities

**Fix**

* Review `cost` attributes:
  * Lower values = more preferred / easier to deploy
  * Higher values = less preferred / harder to deploy
* Use cost values consistently across layers for meaningful comparison

---

### 7. Viewshed Computation Failure

**Symptom**

* Missing viewshed rasters
* Error logged during viewshed processing

**Cause**

* GDAL viewshed algorithm failure
* DEM resolution or format issues

**Fix**

* Ensure GDAL is correctly installed with QGIS
* Use a continuous elevation raster (no categorical data)
* Avoid extremely coarse or extremely fine DEM resolutions

---

### 8. Attribute Fields Not Recognised

**Symptom**

* Gateway height, range, or cost appears ignored

**Cause**

* Attribute field names are incorrect or use unsupported data types

**Fix**

* Use case-insensitive field names:
  * `cost`
  * `height`
  * `range`
* Ensure attributes are numeric

---

### 9. Log File Required for Diagnostics

**Symptom**

* Issue cannot be easily diagnosed

**Fix**

* Use **“Show Log”** in the plugin interface
* Review `QNetPlanner.log` generated in the plugin directory
* Logs include:
  * CRS handling
  * Viewshed parameters
  * Solver status and fallback behaviour

---

### Final Note

Most issues arise from **data preparation and CRS configuration** rather than the optimisation logic itself.\
Careful validation of inputs and incremental testing is strongly recommended for reliable results.