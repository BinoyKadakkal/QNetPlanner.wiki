## Overview

QNetPlanner is a **QGIS plugin for spatial network optimisation**, specifically designed to support **gateway placement and sensor selection problems** where **terrain visibility, deployment costs, and coverage constraints** must be jointly considered.

The plugin addresses a common planning challenge:

> _How can a minimum-cost set of gateways and sensors be selected such that required sensors are visible from at least one gateway, given terrain constraints?_

Unlike simple proximity-based tools, QNetPlanner explicitly models **line-of-sight constraints** using DEM-based view shed analysis, making it particularly relevant for:

* IoT and LoRaWAN gateway planning
* Environmental monitoring networks
* Smart infrastructure and smart city deployments
* Temporary or emergency communication networks for disaster response.
* Academic research in spatial optimisation and GIS-based decision support

## Key technical capabilities

* DEM-based **terrain-aware visibility modelling**
* Support for **multiple sensor types** with independent requirements
* **Cost-weighted optimisation** using feature attributes
* Solver-agnostic ILP formulation (CBC / GLPK / fallback)
* Automatic CRS validation and reprojection
* Fully scriptable and auditable workflow via logging

QNetPlanner is implemented entirely using **open-source GIS and optimisation libraries**, ensuring long-term maintainability and reproducibility.