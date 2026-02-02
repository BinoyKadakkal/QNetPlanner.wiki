This page describes the complete operational workflow of **QNetPlanner**, illustrated through a **worked example using the provided sample datasets**.\
It integrates procedural guidance with a concrete example to help users understand both **how to run the plugin** and **how to interpret its outputs**.

---

## 1. Example Overview and Datasets

This example demonstrates a full planning workflow to identify an **optimal subset of gateway locations and sensors**, accounting for terrain-based visibility, deployment preferences, and sensor-type requirements.

### Sample Data

The datasets are distributed with the QNetPlanner repository for demonstration and testing.

**Archive:** [`Sample_Data.zip`](https://gitlab.com/binoy194/QNetPlanner/-/blob/main/Sample%20Data/Sample_Data.zip?ref_type=heads)

**Included layers:**

* **Sample_Gateways** – candidate gateway locations
* **Temp** – temperature sensors
* **Humid** – humidity sensors
* **Wind** – wind sensors
* **Sample_DEM** – digital elevation model

Users are encouraged to load these datasets directly into QGIS to reproduce the workflow.

---

## 2. Input Data Requirements

### 2.1 Gateway Layer

* **Geometry:** POINT

#### **Optional attributes (case-insensitive):**
You can add new columns to the attribute table to specify the observer height, range, and cost, as described in the table below. The observer height and range values are used to generate the viewshed for each gateway, while the cost value is used during the optimization process. These fields are optional. If no values are provided, the system will use the default values.

| Attribute | Description |
|-----------|-------------|
| `cost` | Relative deployment preference (1–10). Lower values indicate preferred locations. Default = 10. |
| `height` | Observer height above ground for viewshed computation. Default = 10 units. |
| `range` | Maximum visibility distance. Default = 5000 units. |

> The `cost` attribute represents **relative preference**, not monetary cost.

---

### 2.2 Sensor Layers

* **Geometry:** POINT or MULTIPOINT
* **Grouped by sensor type** (e.g., Temp, Humid, Wind)

**Optional attribute:**

* `cost` – Relative deployment preference (1–10), default = 10

Each sensor feature is internally assigned a unique ID for optimisation tracking.

---

### 2.3 Digital Elevation Model (DEM)

* **Type:** Continuous elevation raster
* **CRS:** Projected (mandatory)
* **Coverage:** Must fully cover all gateway and sensor locations

The DEM directly influences visibility analysis and result sensitivity.

---

## 3. Loading and Assigning Inputs

1. Add gateway, sensor, and DEM layers to the QGIS project.
2. Verify CRS consistency and valid geometries.
3. Open the **QNetPlanner plugin** and assign:
   * Gateway layer
   * DEM layer
   * Sensor layers under their respective sensor types

![Screenshot from 2026-01-13 16-44-06.png](uploads/0858846bb7b4070b377c61694fffcaf7/Screenshot_from_2026-01-13_16-44-06.png){width=900 height=440}

QNetPlanner automatically reprojects vector layers to match the DEM where required.

> [!NOTE]
> A **DEM** in a geographic coordinate system cannot be added; an error message will be displayed.

---

## 4. Defining Planning Constraints

This step defines the **constraints and preferences** that guide gateway–sensor selection during optimisation. Once configured, QNetPlanner proceeds to viewshed analysis and optimisation.

* **Sensor count requirements (mandatory)**
  * Users must specify the required number of sensors for each sensor type.
  * These values are treated as **hard constraints** and must be satisfied for a solution to be valid.
  * Sensor counts are enforced independently for each sensor type.
  * Example:
    * Temperature sensors (Temp): 3
    * Humidity sensors (Humid): 4
    * Wind sensors (Wind): 5
* **Deployment preferences using cost attributes (optional)**
  * Gateway and sensor layers may include a numeric **cost** attribute to indicate relative deployment preference.
  * Lower values represent more suitable or easier deployment locations.
  * Higher values represent less preferred or constrained locations.
  * Valid range: 1 (most preferred) to 10 (least preferred).
  * If not provided, a default value of 10 is applied.
  * Costs influence optimisation as **relative weights**, not as hard exclusions.
* **Gateway operational constraints**
  * Gateway attributes affect coverage feasibility and viewshed computation:
    * **Observer height** is used during terrain-based visibility analysis.
    * **Maximum range** limits the distance over which sensors can be considered reachable.
  * These parameters determine which sensors are eligible for selection by each gateway.
* **Minimum gateway enforcement**
  * If any sensor count is specified, QNetPlanner ensures that **at least one gateway** is selected.
  * This prevents solutions where sensors are chosen without gateway coverage.
* **Solver execution**
  * Solver configuration is handled automatically by QNetPlanner.
  * No manual tuning is required.
  * An exact solver is attempted first, with a fallback strategy applied if necessary.

---

## 5. Terrain-Based Viewshed Analysis

For each gateway, QNetPlanner:

* Computes a DEM-based viewshed
* Applies gateway-specific height and range
* Samples visibility at all sensor locations

This produces a **gateway–sensor coverage map** used in optimisation.\
Intermediate viewshed rasters are generated temporarily and logged for diagnostics.

---

## 6. Optimisation Process

Using coverage relationships and constraints, QNetPlanner builds a **constraint-based optimisation model** that:

* Minimises total weighted deployment cost
* Enforces visibility-based coverage
* Satisfies sensor count requirements per type

An **Integer Linear Programming (ILP)** solver is used by default, with an automatic greedy fallback if required. Solver status and diagnostics are recorded in the plugin log.

---

## 7. Results and Interpretation

After optimisation, QNetPlanner produces a **consolidated result layer** (e.g., `result.geojson`) containing both gateway and sensor features selected during the analysis.

### 7.1 Result Layer Structure

![Screenshot from 2026-01-14 11-00-46.png](uploads/2b27ea09136db51db7e61d58bf52d89a/Screenshot_from_2026-01-14_11-00-46.png){width=627 height=600}

Key attributes in the result layer include:

| Field | Description |
|-------|-------------|
| `feature_type` | Identifies the feature as a gateway or sensor |
| `stype` | Sensor category (e.g., Temp, Wind); NULL for gateways |
| `orig_cost` | User-defined relative deployment preference |
| `selected` | Indicates whether the feature is part of the final solution |
| `gateways_covering` | For sensors, lists gateway IDs providing visibility |

---

### 7.2 Interpreting Selected Gateways

Gateways marked `selected = yes` represent the **optimal deployment locations** identified by the optimisation model.

Users should evaluate whether:

* Locations are physically realistic and deployable
* Terrain and elevation context is reasonable
* Access, land use, or site constraints may affect feasibility

A gateway may be selected because:

* It provides essential visibility coverage
* It enables satisfaction of sensor-count constraints
* It represents a lower relative deployment cost compared to alternatives

> [!NOTE]
> The results may not fully reflect field conditions. If adjustments are required, the values in the `orig_cost` column and the `gateways covering` can be used to decide which gateway or sensor should be selected next. Additional iterations of the optimization process can be performed to incorporate any such changes.
---

### 7.3 Interpreting Selected Sensors

Sensors marked `selected = yes`:

* Satisfy the required count for their sensor type
* Are visible from one or more selected gateways

The `gateways_covering` field indicates:

* Which gateways provide coverage
* Whether coverage redundancy exists
* Whether a sensor is critical to meeting constraints

Sensors with higher cost values may still be selected if they are necessary to achieve coverage or meet sensor-type requirements.

---

### 7.4 Optimisation Objective and Trade-offs

The optimisation process minimises the **total weighted deployment cost** derived from `orig_cost`, while strictly enforcing coverage and sensor-count constraints.

As a result:

* Solutions represent **trade-offs**, not absolute optima in all dimensions
* Lower-cost, well-covered features are preferred
* Higher-cost or marginal features may appear when required by constraints

---

## 8. Validation and Sensitivity Considerations

QNetPlanner results should always be interpreted with practical validation in mind.

Users are encouraged to verify:

* Whether selected gateways are realistic deployment locations
* Whether each sensor type meets its required count
* Whether sensors are adequately covered by one or more gateways

### Sensitivity to Key Parameters

Results may change when key input parameters are modified:

* **Gateway range**\
  Affects how many sensors each gateway can potentially cover. Small changes can alter gateway selection.
* **Observer height**\
  Influences line-of-sight over terrain. Minor height adjustments may enable or block visibility.
* **Cost attributes**\
  Adjust relative preference between alternatives and can shift the optimisation balance.
* **DEM resolution and quality**\
  Coarser DEMs may overestimate visibility, while higher-resolution DEMs produce more realistic results.

Users are encouraged to explore **multiple scenarios** by varying these parameters and comparing outcomes.

---

## 9. Intended Use

QNetPlanner outputs are intended to support:

* **Comparative scenario analysis**, enabling evaluation of alternative gateway and sensor deployment strategies.
* **Feasibility assessment**, helping identify whether specified coverage and constraint requirements can be met under given conditions.
* **Early-stage network planning**, providing decision support during the preliminary design and exploration phase.

The results produced by QNetPlanner are **indicative and exploratory in nature**. They should **not be interpreted as final or authoritative deployment decisions** and must be complemented with **field validation and on-site assessment** prior to implementation.