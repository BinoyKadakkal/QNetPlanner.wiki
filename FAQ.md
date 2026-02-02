# Frequently Asked Questions

---

### 1. Is QNetPlanner intended for real-world network deployment design?

QNetPlanner is primarily intended for **planning-level and comparative analysis**. It helps identify _spatially and economically plausible_ gateway–sensor configurations under terrain constraints.\
It does **not** replace detailed RF propagation modelling, spectrum analysis, or field calibration required for final deployment.

---

### 2. What types of networks can QNetPlanner be used for?

QNetPlanner is suitable for a wide range of **terrain-constrained spatial networks**, including:

* IoT and LoRaWAN gateway planning
* Environmental and weather monitoring networks
* Smart agriculture sensor deployments
* Disaster monitoring and early-warning systems
* Academic and policy-driven spatial optimisation studies

The plugin is **technology-agnostic**, as long as line-of-sight visibility is a meaningful constraint.

---

### 3. How does QNetPlanner determine whether a sensor is “covered” by a gateway?

Coverage is determined using **DEM-based viewshed analysis**.\
A sensor is considered covered if:

* It lies within the gateway’s maximum range, and
* The DEM-based line-of-sight between the gateway and the sensor is unobstructed

This is evaluated using the **GDAL Viewshed algorithm**, where non-zero raster values (typically 255) indicate visibility.

---

### 4. What happens if the Coordinate Reference Systems (CRS) of layers do not match?

QNetPlanner automatically:

* Detects CRS mismatches between input layers and the DEM
* Reprojects vector layers to match the DEM CRS
* Reindexes feature IDs to ensure consistent internal referencing

This prevents common raster–vector sampling errors and ensures spatial correctness.

---

### 5. How are costs handled in QNetPlanner?

Costs are handled as **fixed weights** in the optimisation model:

* Gateway costs are read from a `cost` attribute (if present)
* Sensor costs are read from a `cost` attribute (if present)
* If no cost attribute is found, the cost defaults to `None` (effectively zero)

All costs are treated as:

* Static
* Additive
* Comparable within the same optimisation run

Users should ensure cost values are **normalised and meaningful** for their use case.

---

### 6. Can users add additional attributes beyond cost, height, and range?

Yes. While QNetPlanner currently **uses only specific attributes** (`cost`, `height`, `range`), users may:

* Add additional attributes for documentation or filtering
* Extend the plugin code to incorporate new attributes into:
  * Cost functions
  * Constraints
  * Optimisation objectives

The plugin architecture is designed to be **extensible for advanced users and developers**.

---

### 7. What optimisation method does QNetPlanner use?

QNetPlanner uses **Integer Linear Programming (ILP)** to find a minimum-cost solution subject to coverage constraints.

Key characteristics:

* Binary decision variables for gateways and sensors
* Exact sensor count constraints (if specified)
* Coverage dependency constraints
* Single-objective cost minimisation

When a solver is unavailable or fails, the plugin automatically switches to a **greedy heuristic fallback**.

---

### 8. What solvers are supported, and which one should I use?

QNetPlanner supports the following solvers via PuLP:

* **CBC (Coin-or)** – preferred and recommended
* **GLPK** – supported if installed
* **PuLP bundled CBC** – fallback option

For reliable results, it is strongly recommended to install a **system-level CBC or GLPK solver**.

---

### 9. Are the optimisation results deterministic?

Yes, under the following conditions:

* Identical input data
* Identical attribute values
* Same solver and solver version
* Same parameter settings

The greedy fallback is also deterministic, as it follows a fixed scoring and selection order.

---

### 10. How should users interpret the optimisation results?

Users should interpret results as **decision-support outputs**, not absolute prescriptions.

Key aspects to evaluate:

* Spatial plausibility of selected gateways
* Completeness of sensor coverage per type
* Sensitivity to gateway range and observer height
* Impact of cost weights on selection

Results are best used for **scenario comparison** rather than single-run decisions.

---

### 11. What are the main assumptions users should be aware of?

Key assumptions include:

* Line-of-sight implies communication feasibility
* No RF attenuation, interference, or capacity modelling
* Costs are fixed and independent
* Gateways and sensors are binary (selected or not)

Violations of these assumptions may require **custom extensions or post-processing**.

---

### 12. What should I do if no feasible solution is found?

If no feasible solution is returned:

* Check whether gateways actually cover the required sensors
* Increase gateway range or observer height
* Reduce required sensor counts
* Verify DEM coverage and resolution

If the ILP solver fails, QNetPlanner will automatically attempt a **greedy fallback solution**.

---

### 13. Can QNetPlanner handle large datasets?

QNetPlanner can handle moderate to large datasets, but performance depends on:

* Number of gateways
* Number of sensors
* DEM resolution
* Solver availability

For very large datasets, users should consider:

* Reducing DEM resolution
* Spatially filtering candidate gateways
* Running scenario-based subsets

---

### 14. Is QNetPlanner suitable for academic and policy studies?

Yes. QNetPlanner is particularly well-suited for:

* Methodological research
* Comparative planning scenarios
* Policy-level infrastructure assessment
* Teaching GIS-based optimisation concepts

Its transparent assumptions and open-source implementation support **reproducibility and peer review**.