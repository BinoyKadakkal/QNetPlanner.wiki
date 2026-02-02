The **QNetPlanner** Interface is a single-window dialog designed to support **terrain-aware gateway and sensor placement optimisation** within QGIS.\
The interface combines **data selection**, **sensor configuration**, **execution controls**, and **contextual documentation** in a compact and workflow-oriented layout.

## Interface Design Principles

The QNetPlanner interface is structured to reflect the **logical sequence of the planning workflow**:

1. Input data selection
2. Parameter specification
3. Optimisation and result interpretation

## Interface Layout

![QNetPlanner_Interface.png](uploads/e6754a3f0975d402612a5d67781a5536/QNetPlanner_Interface.png){width="900" height="505"}

The dialog is divided into two main sections:

* **_Left Panel_** – Input selection, sensor configuration, and execution controls
* **_Right Panel_** – Embedded documentation describing workflow, inputs, and outputs

This design allows users to configure and run the model while simultaneously referring to usage guidance.

## Core Interface Components

### Gateway and DEM Selection

* **_Select Gateway Layer_**
  * Point vector layer containing candidate gateway locations
* **_Select DEM Layer_**
  * Raster layer used for view shed and terrain-based visibility analysis

Browse buttons allow loading external layers if they are not already present in the QGIS project.

---

### Sensor Types and Files

Sensor inputs are managed through a **tabular configuration panel**:

* **_Sensor Type_**
  * Logical category (e.g., Humidity, Temperature)
* **_Files_**
  * Point vector layer representing sensor candidate locations
* **_Select Count_**
  * Minimum number of sensors required for that sensor type (hard constraint)
* **_Multi-Sensor Optimization Support_**
  * Enables multi-sensor-type optimisation within a single run

This structure allows each sensor category to be optimised independently while contributing to the global solution.

---

### Execution Controls

* **_Add Sensor Type_** – Adds a new sensor configuration row
* **_Show Log_** – Opens the plugin execution log for diagnostics and debugging
* **_OK_** – Executes the optimisation workflow
* **_Cancel_** – Closes the dialog without execution

## Embedded Description Panel

The **Description** panel on the right provides:

* A concise explanation of QNetPlanner’s purpose
* A step-wise summary of the workflow
* A list of required inputs and generated outputs

This panel acts as **inline documentation**, reducing dependency on external manuals.

## Outputs Generated

Upon execution, QNetPlanner produces:

* Selected gateway locations
* Selected sensors grouped by sensor type
* View-shed rasters (automatically added to the QGIS project)
* A result layer and summary file indicating the optimised solution

## 