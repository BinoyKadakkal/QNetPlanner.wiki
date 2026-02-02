Contributions to **QNetPlanner** are welcome and encouraged. The project is designed with a modular structure to support extensibility in analysis methods, optimisation strategies, and user interface components.

### How to Contribute

1. **Fork the Repository**\
   Create a personal fork of the QNetPlanner repository on GitLab.
2. **Create a Feature Branch**\
   Develop new functionality or fixes in a dedicated branch, clearly named to reflect the purpose of the change.
3. **Follow Coding Standards**
   * Adhere to **PEP 8** Python style guidelines
   * Follow **QGIS Plugin Development Best Practices**
   * Maintain consistency with the existing module structure (e.g., processing utilities, optimisation, logging)
4. **Logging and Error Handling**\
   All new features should include:
   * Informative logging using the plugin’s existing logging framework
   * Graceful handling of invalid inputs or processing failures
5. **Testing and Validation**\
   Validate changes using:
   * Sample datasets provided with the repository
   * Realistic terrain and sensor configurations where applicable
6. **Submit a Merge Request**\
   Open a merge request with:
   * A clear description of the changes
   * Motivation and expected impact
   * Any assumptions or limitations introduced

---

### Areas for Contribution

Potential areas where contributions are particularly valuable include:

* **Propagation and Visibility Models**\
  Integration of alternative RF propagation or terrain-aware coverage models beyond standard viewshed analysis.
* **Performance Optimisation**\
  Improvements in viewshed computation, raster sampling, or optimisation scalability for large datasets.
* **Optimisation and Solver Support**\
  Support for additional solvers, hybrid heuristics, or multi-objective optimisation strategies.
* **User Interface Enhancements**\
  Improved parameter validation, progress feedback, and result visualisation within the QGIS interface.
* **Documentation and Examples**\
  Enhancements to documentation, example workflows, and sample datasets to improve usability and adoption.

---

### Contribution Principles

All contributions should:

* Preserve reproducibility and transparency of results
* Avoid hard-coded assumptions unless clearly documented
* Maintain backward compatibility where feasible

By contributing to QNetPlanner, developers help improve an open-source, GIS-based decision-support tool for network planning and terrain-aware deployment analysis.