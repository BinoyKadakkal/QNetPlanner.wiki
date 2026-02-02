This section describes the software requirements and installation procedures for deploying **QNetPlanner** in a QGIS environment.

---

### Requirements

#### Core Dependencies

* **QGIS**\
  Version **3.22 (LTR)** or later is recommended to ensure compatibility with processing algorithms and plugin APIs.
* **Python**\
  Bundled with QGIS. No separate Python installation is required.
* **GDAL**\
  Required for terrain-based viewshed computation. GDAL is included with standard QGIS distributions.
* **PuLP**\
  Used for formulating and solving the optimisation model. Installed automatically as part of the plugin’s Python dependencies.

#### Optional System Solvers (Recommended)

For improved optimisation performance and reliability, the use of an external solver is recommended:

* **COIN-OR CBC**

  **C**oin-or **B**ranch and **C**ut\
  An open-source mixed-integer linear programming (MILP) solver developed under the **COIN-OR (Computational Infrastructure for Operations Research)** initiative.
* **GLPK**

  **G**NU **L**inear **P**rogramming **K**it\
  A free software package for solving large-scale linear programming (LP), mixed-integer programming (MIP), and related optimisation problems.

If available, QNetPlanner will automatically use these solvers through PuLP. If no external solver is detected, the plugin falls back to internal or heuristic approaches.

---

### Installation via QGIS Plugin Manager

1. Open **QGIS**
2. Navigate to **Plugins → Manage and Install Plugins**
3. Search for **QNetPlanner**
4. Click **Install**
5. Restart QGIS if prompted

> [!NOTE]
> It is recommended to use the **QPIP** plugin for easy installation of required dependencies.

Once installed, QNetPlanner will be available from the QGIS plugin menu and toolbar.

---

### Development / Manual Installation

For development, testing, or contributing purposes, QNetPlanner can be installed manually:

1. Clone the repository:

   `git clone https://gitlab.com/binoy194/QNetPlanner
   `
2. Copy the cloned **QNetPlanner** folder into your local QGIS plugins directory:
   * Linux:  `~/.local/share/QGIS/QGIS3/profiles/default/python/plugins/`
   * Windows:  `%APPDATA%\QGIS\QGIS3\profiles\default\python\plugins\`
   * macOS:  `~/Library/Application Support/QGIS/QGIS3/profiles/default/python/plugins/`
3. Restart QGIS
4. Enable **QNetPlanner** from **Plugins → Manage and Install Plugins → Installed**

---

### Post-installation Notes

* Ensure that **GDAL processing tools** are enabled in QGIS.
* Verify that the **Processing Toolbox** is available.
* For optimisation tasks involving large datasets, installing a system-level solver (CBC or GLPK) is strongly recommended.