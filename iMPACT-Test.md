---
title: iMPACT-Test
nav: true
---

<img src="images/iMPACT-Test_logo.png" alt="iMPACT-Test logo" style="width:60%;" >

The **iMPACT-Test** is a set of Notebooks explaining and implementing the necessary tasks to calibrate and evaluate a soil erosion model.  These notebooks provide a practical, hands-on approach to understanding and applying key model assessment techniques.

This is the list of the iMPACT-Test Notebooks, along with links to run them online. 

---

**1. Soil sampling optimization:** This notebook focuses on selecting the most informative locations for soil sampling points to maximize the information gained for model calibration and validation.

[**Click here to run the Notebook online**](https://mybinder.org/v2/gh/iMPACT-erosion/iMPACT-erosion/HEAD?urlpath=notebooks/iMPACT-Test/1.Optimized_soil_sampling.ipynb)

---

**2. Interpolation of spatial data:** This notebook demonstrates various spatial interpolation techniques to create continuous maps of soil properties and soil loss rates from discrete point measurements. It compares different interpolation methods (e.g., nearest neighbor, linear, cubic) and discusses their suitability for different types of data and spatial patterns.

[**Click here to run the Notebook online**](https://mybinder.org/v2/gh/iMPACT-erosion/iMPACT-erosion/HEAD?urlpath=notebooks/iMPACT-Test/2.Spatial_interpolation.ipynb)

---

### Uncertainty and sensitivity

These exercises use the maps from [iMPACT-Start 9](./iMPACT-Start.html) and run independently with the supplied data. The numbers match the files in the repository.

**7. Monte Carlo simulations**

How likely is the average soil loss to exceed a threshold you choose? Check a simple case by hand, then vary all five RUSLE factors. Compare the distribution of catchment averages with a map of the probability of exceeding the threshold at each location.

[**Run on Binder**](https://mybinder.org/v2/gh/iMPACT-erosion/iMPACT-erosion/HEAD?urlpath=notebooks/iMPACT-Test/7.Monte_Carlo_simulations.ipynb) · [View on GitHub](https://github.com/iMPACT-erosion/iMPACT-erosion/blob/main/iMPACT-Test/7.Monte_Carlo_simulations.ipynb)

---

**8. Global sensitivity analysis**

With one more day in the field, what would you measure first? Use the PAWN method in SAFE Toolbox to rank the five factors. Narrow the range of the cover factor, repeat the analysis and check whether your priorities change.

[**Run on Binder**](https://mybinder.org/v2/gh/iMPACT-erosion/iMPACT-erosion/HEAD?urlpath=notebooks/iMPACT-Test/8.Global_sensitivity_analysis.ipynb) · [View on GitHub](https://github.com/iMPACT-erosion/iMPACT-erosion/blob/main/iMPACT-Test/8.Global_sensitivity_analysis.ipynb)

---

*In development · Model calibration with field observations.*

*This website is under development and we will be gradually adding new Notebooks.*

If you find errors/bugs or you would like to contribute, please [contact](./contact.html) us.