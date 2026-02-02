QNetPlanner follows a structured, reproducible workflow that integrates terrain-based visibility analysis with constraint-based optimisation to support gateway and sensor deployment planning.

### 1. Input Configuration and Validation

Users select:

* A **Gateway layer** (point features with optional height and range attributes)
* One or more **Sensor layers**, grouped by sensor type
* A **Digital Elevation Model (DEM)** covering the full study area

QNetPlanner validates coordinate reference systems (CRS) and automatically reprojects layers where required to ensure spatial consistency with the DEM. Feature IDs are reindexed internally to maintain stable references throughout processing.

---

### 2. Sensor Type Definition and Constraints

Each sensor layer is assigned a semantic **sensor type** (e.g., Temperature, Wind), and the user specifies the **required number of sensors per type**.\
These values define **hard constraints** in the optimisation stage, ensuring the final solution satisfies planning requirements rather than merely maximising coverage.

---

### 3. Terrain-Based Viewshed Analysis

For each gateway:

* A viewshed raster is computed using the DEM
* Gateway-specific **observer height** and **maximum range** are applied where available
* Sensor visibility is evaluated by sampling the viewshed at sensor locations

The result is a **coverage map** that records which sensors (by type and ID) are visible from each gateway. Intermediate viewshed rasters are generated and can be exported for diagnostic inspection.

![Screenshot from 2026-01-14 10-57-17.png](uploads/f56852051e053cde28b3402bd37d4215/Screenshot_from_2026-01-14_10-57-17.png){width="411" height="362"}

---

### 4. Cost and Preference Modelling

QNetPlanner derives **relative deployment costs** for gateways and sensors using:

* Terrain context (elevation)
* Visibility potential (viewshed area and sensor coverage)
* User-defined `cost` attributes (if provided)

These factors are normalised, scaled, and combined into a single **weighted cost score** for each gateway and sensor.\
Lower values indicate more preferred deployment options, while higher values reflect less favourable or more constrained locations.

---

### 5. Constraint-Based Optimisation

Using the visibility relationships and computed costs, QNetPlanner constructs a **constraint-based optimisation model** that:

* Minimises total deployment cost
* Enforces visibility-based coverage
* Satisfies required sensor counts per type

An **Integer Linear Programming (ILP)** solver is used by default. If unavailable, the plugin automatically falls back to a greedy heuristic. Solver status and objective value are logged for transparency.

---

### 6. Result Generation and Output

The optimisation produces:

* A subset of **selected gateways**
* A subset of **selected sensors**, grouped by type
* An **objective value**, representing the total weighted deployment cost of the solution

Results are exported as a single GeoJSON layer containing both gateways and sensors, with attributes indicating selection status, original cost, and gateway–sensor coverage relationships.

---

### Intended Use

QNetPlanner outputs are designed to support:

* Comparative scenario analysis
* Feasibility assessment
* Early-stage network planning

They should be interpreted as **decision-support outputs**, not as final deployment prescriptions.