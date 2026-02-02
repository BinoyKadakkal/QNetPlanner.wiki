**QNetPlanner** operates on two core components: viewshed analysis and gateway optimization using Integer Linear Programming (ILP).
The first component uses GDAL-based viewshed analysis to determine terrain-aware visibility and coverage between gateways and sensors, ensuring that only physically reachable connections are considered. The second component applies ILP techniques, implemented through the PuLP library, to optimally select and allocate gateways based on coverage, cost, and network constraints. Together, these two components provide a robust, data-driven framework for designing efficient and reliable spatial networks.

---

## Viewshed Analysis

The GDAL Viewshed algorithm is used to determine visibility and coverage between gateways and sensors. It calculates which locations on the ground are visible from a given observer point based on a Digital Elevation Model (DEM). In QNetPlanner, each gateway acts as an observer, and each sensor location is evaluated to check whether it is within the visible line-of-sight of that gateway.

GDAL’s viewshed tool works by simulating rays from the observer point across the DEM and checking whether terrain blocks the line of sight. If no terrain obstruction is encountered, the location is marked as visible; otherwise, it is considered not visible. This allows accurate modeling of terrain-based signal coverage, which is critical for wireless networks, sensor networks, and gateway placement.

Key inputs to the GDAL Viewshed algorithm include:

* DEM raster representing ground elevation

* Observer location (gateway)

* Observer height (height of the gateway antenna)

* Target height (height of the sensor)

* Maximum viewing distance (range)

The output is a raster coverage map where visible areas are marked with a positive value (typically 255) and non-visible areas are marked as zero. QNetPlanner samples this raster at sensor locations to determine which sensors are covered by each gateway.

By using GDAL Viewshed, QNetPlanner incorporates real-world terrain effects such as hills, ridges, and valleys, ensuring that the computed network coverage reflects actual line-of-sight conditions rather than simple distance-based assumptions.

## Optimization using Integer Linear Programming (ILP)

Once network coverage is identified through viewshed analysis, QNetPlanner uses Integer Linear Programming (ILP) to determine the most efficient network configuration. In this approach, the selection of gateways and sensors is modeled as a set of binary decision variables, where each gateway or sensor is either selected or not selected.

The objective of the ILP model is to minimize the total network cost, which includes the costs associated with selected gateways and sensors. At the same time, the model enforces several constraints to ensure a valid and practical network design. These constraints ensure that a sensor can be selected only if it is covered by at least one selected gateway, and that user-defined requirements—such as selecting a specific number of sensors for each sensor type—are satisfied.

By evaluating all feasible combinations of gateways and sensors within these constraints, the ILP approach guarantees a globally optimal solution, making it well suited for accurate and cost-effective network planning.

## Greedy Fallback Optimization

In situations where an ILP solver is not available, fails to converge, or produces an infeasible solution, QNetPlanner automatically switches to a greedy fallback optimization method. This approach provides a practical alternative that ensures the system can still produce a usable result.

The greedy method works iteratively. At each step, it selects the gateway that covers the maximum number of currently unmet sensors relative to its cost, effectively prioritizing gateways that offer the best coverage-to-cost ratio. After selecting a gateway, the algorithm assigns the lowest-cost sensors that are visible from that gateway, continuing until the required number of sensors for each type is reached or no further improvement is possible.

Although the greedy method does not guarantee a globally optimal solution, it is computationally efficient and robust. This makes it especially useful for large datasets, constrained environments, or systems where exact solvers are not available.

---

## Assumptions

* The Digital Elevation Model (DEM) accurately represents the terrain, and its coordinate reference system is projected (units in meters).

* Gateways and sensors are represented as point features.

* A sensor can be selected only if it is visible from at least one selected gateway.

* Gateway range, observer height, and cost values are provided in the attribute table.

* Sensor and gateway costs are numeric values, typically in the range of 1.0 to 10.0.

* Network optimization aims to minimize total cost while satisfying coverage and selection constraints.

* Environmental factors other than terrain (such as buildings, vegetation, or signal interference) are not explicitly modeled.
