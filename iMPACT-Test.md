---
layout: page
title: iMPACT-Test
nav: true
---
<link rel="stylesheet" href="./assets/lessons.css">
<div class="impact">
<img class="brand section" src="./images/iMPACT-Test_logo.png" alt="iMPACT-Test">
<p class="kicker">10 interactive lessons</p>
<p class="intro">Would you trust your erosion map on the other side of the orchard? Choose sampling locations, check predictions against observations and investigate the uncertainty behind a management decision.</p>
<div class="guide"><p><strong>Planning fieldwork?</strong> Start with <a href="#lesson-1">sampling and interpolation</a>. For an existing map, begin with <a href="#lesson-4">observed soil redistribution</a>.</p>
<p><strong>Testing a model?</strong> Explore <a href="#lesson-7">uncertainty and sensitivity</a> or pair <a href="#lesson-9">calibration</a> with <a href="#lesson-10">validation</a>. You can use the supplied examples without completing <a href="./iMPACT-Start.html#lesson-10">Start 10</a>.</p>
<p><strong>Following the soil cores?</strong> Begin with <a href="./iMPACT-Start.html#lesson-11">Start 11</a>. A fallout radionuclide (FRN) estimate reflects net redistribution over time. Compare water and tillage together at the same locations, then ask what the cores can tell you about the outlet.</p></div>
<h2 id="lessons">Choose a lesson</h2>
<p>Choose <strong>Launch interactive lesson</strong> to experiment in Streamlit (beta) without writing code. Use Binder to run the Python notebook or GitHub to read it.</p>
<nav class="toc" aria-label="Lesson list">
<a href="#lesson-1"><span class="num">01</span>Optimised soil sampling</a>
<a href="#lesson-2"><span class="num">02</span>Spatial interpolation</a>
<a href="#lesson-3"><span class="num">03</span>Spatial interpolation uncertainty</a>
<a href="#lesson-4"><span class="num">04</span>Understanding observed soil erosion</a>
<a href="#lesson-5"><span class="num">05</span>Reconstructing soil erosion history</a>
<a href="#lesson-6"><span class="num">06</span>Model performance evaluation</a>
<a href="#lesson-7"><span class="num">07</span>Monte Carlo simulations</a>
<a href="#lesson-8"><span class="num">08</span>Global sensitivity analysis</a>
<a href="#lesson-9"><span class="num">09</span>Model calibration</a>
<a href="#lesson-10"><span class="num">10</span>Model validation and predictive uncertainty</a>
</nav>
<p>Open a diagram for a preview. In Jupyter, run the cells in order, change one setting and use the self-check to test your reasoning. Save buttons create new folders under <code>results</code>. To reuse files, stay in the same session or <a href="./Install.html">work locally</a>.</p>
<h2>From samples to maps</h2>
<article class="lesson" id="lesson-1">
<h3><span class="num">01</span>Optimised soil sampling</h3>
<p class="prompt">Where should the field team collect a fixed number of samples?</p>
<p>Compare random, grid, stratified and conditioned Latin hypercube sampling. Find gaps on the map and check how well each design represents terrain and flow conditions.</p>
<details open><summary>Preview the diagram</summary><a href="./images/lessons/Sampling_design_overview.png"><img class="preview" width="1800" height="652" loading="lazy" src="./images/lessons/Sampling_design_overview.png" alt="Compare the same sampling budget across a grid, stratified sampling and conditioned Latin hypercube sampling"></a></details>
<p>Save a field plan and measurement workbook. Enter measurements for <a href="./iMPACT-Test.html#lesson-2">Test 2</a>, or practise with elevation.</p>
<div class="actions"><a class="run launch" href="https://impact-erosion.streamlit.app/T1_Soil_Sampling" aria-label="Launch interactive lesson Test 1 on Streamlit">Launch interactive lesson</a><a class="run binder" href="https://mybinder.org/v2/gh/iMPACT-erosion/iMPACT-erosion/HEAD?urlpath=notebooks/iMPACT-Test/1.Optimized_soil_sampling.ipynb" aria-label="Run Test 1 on Binder">Run on Binder</a><a href="https://github.com/iMPACT-erosion/iMPACT-erosion/blob/main/iMPACT-Test/1.Optimized_soil_sampling.ipynb" aria-label="View Test 1 on GitHub">View on GitHub</a><a class="back" href="#lessons">Back to list ↑</a></div>
</article>
<article class="lesson" id="lesson-2">
<h3><span class="num">02</span>Spatial interpolation</h3>
<p class="prompt">How much should you trust a prediction far from a sample?</p>
<p>Compare nearest neighbour, linear, cubic, inverse distance weighting (IDW) and ordinary kriging. Hide a sample and evaluate coverage alongside prediction error.</p>
<details><summary>Preview the diagram</summary><a href="./images/lessons/Spatial_interpolation_overview.png"><img class="preview" width="1800" height="652" loading="lazy" src="./images/lessons/Spatial_interpolation_overview.png" alt="One set of sampling points, different maps and the limits of interpolation"></a></details>
<p>Export five maps and validation scores. K grids from the K_factor workbook can be selected in <a href="./iMPACT-Start.html#lesson-10">Start 10</a>.</p>
<div class="actions"><a class="run launch" href="https://impact-erosion.streamlit.app/T2_Spatial_Interpolation" aria-label="Launch interactive lesson Test 2 on Streamlit">Launch interactive lesson</a><a class="run binder" href="https://mybinder.org/v2/gh/iMPACT-erosion/iMPACT-erosion/HEAD?urlpath=notebooks/iMPACT-Test/2.Spatial_interpolation.ipynb" aria-label="Run Test 2 on Binder">Run on Binder</a><a href="https://github.com/iMPACT-erosion/iMPACT-erosion/blob/main/iMPACT-Test/2.Spatial_interpolation.ipynb" aria-label="View Test 2 on GitHub">View on GitHub</a><a class="back" href="#lessons">Back to list ↑</a></div>
</article>
<article class="lesson" id="lesson-3">
<h3><span class="num">03</span>Spatial interpolation uncertainty</h3>
<p class="prompt">Would another sample change the map more than changing the IDW power?</p>
<p>Repeat predictions using different sample subsets and distance weights. Inspect the two sources of variation, find an unsampled cell and translate uncertainty in K into uncertainty in soil loss.</p>
<details><summary>Preview the diagram</summary><a href="./images/lessons/Interpolation_uncertainty_overview.png"><img class="preview" width="1800" height="652" loading="lazy" src="./images/lessons/Interpolation_uncertainty_overview.png" alt="From a single IDW map to repeated predictions and a map of their spread"></a></details>
<p>Use the spread maps and held-out errors to justify one extra visit. Compare with the orchard-wide multipliers in <a href="./iMPACT-Test.html#lesson-7">Test 7</a>.</p>
<div class="actions"><a class="run launch" href="https://impact-erosion.streamlit.app/T3_Interpolation_Uncertainty" aria-label="Launch interactive lesson Test 3 on Streamlit">Launch interactive lesson</a><a class="run binder" href="https://mybinder.org/v2/gh/iMPACT-erosion/iMPACT-erosion/HEAD?urlpath=notebooks/iMPACT-Test/3.Spatial_interpolation_uncertainty.ipynb" aria-label="Run Test 3 on Binder">Run on Binder</a><a href="https://github.com/iMPACT-erosion/iMPACT-erosion/blob/main/iMPACT-Test/3.Spatial_interpolation_uncertainty.ipynb" aria-label="View Test 3 on GitHub">View on GitHub</a><a class="back" href="#lessons">Back to list ↑</a></div>
</article>
<h2>Observations and model performance</h2>
<article class="lesson" id="lesson-4">
<h3><span class="num">04</span>Understanding observed soil erosion</h3>
<p class="prompt">Why might a field measurement show deposition where a model predicts erosion?</p>
<p>Explore signed observations, compare them with terrain at sampling sites and inspect residuals. Change the neighbourhood and compare spatial clustering with shuffled values.</p>
<details><summary>Preview the diagram</summary><a href="./images/lessons/Observed_erosion_overview.png"><img class="preview" width="1800" height="652" loading="lazy" src="./images/lessons/Observed_erosion_overview.png" alt="Compare the terrain at field locations, inspect the association and map the residuals"></a></details>
<p>Use the point diagnostics to explain where observed redistribution and predicted sheet and rill erosion may differ.</p>
<p class="experiment"><strong>Investigate an outlier.</strong> Load the signed maps from <a href="./iMPACT-Start.html#lesson-11">Start 11</a>. Compare net water erosion with water plus tillage at the same cores. Where does adding tillage improve the sign but increase the error?</p>
<div class="actions"><a class="run launch" href="https://impact-erosion.streamlit.app/T4_Observed_Erosion" aria-label="Launch interactive lesson Test 4 on Streamlit">Launch interactive lesson</a><a class="run binder" href="https://mybinder.org/v2/gh/iMPACT-erosion/iMPACT-erosion/HEAD?urlpath=notebooks/iMPACT-Test/4.Understanding_observed_soil_erosion.ipynb" aria-label="Run Test 4 on Binder">Run on Binder</a><a href="https://github.com/iMPACT-erosion/iMPACT-erosion/blob/main/iMPACT-Test/4.Understanding_observed_soil_erosion.ipynb" aria-label="View Test 4 on GitHub">View on GitHub</a><a class="back" href="#lessons">Back to list ↑</a></div>
</article>
<article class="lesson" id="lesson-5">
<h3><span class="num">05</span>Reconstructing soil erosion history</h3>
<p class="prompt">How much more soil might earlier protection have saved?</p>
<p>Inspect rainfall gaps, build an annual erosivity proxy and compare histories with different starting years for cover management. Check how the data coverage rule changes the years retained.</p>
<details><summary>Preview the diagram</summary><a href="./images/lessons/Erosion_history_overview.png"><img class="preview" width="1800" height="652" loading="lazy" src="./images/lessons/Erosion_history_overview.png" alt="Rainfall coverage, modelled annual soil loss and the cumulative effect of an earlier cover change"></a></details>
<p>Export annual and cumulative scenarios. Compare assumptions with <a href="./iMPACT-Start.html#lesson-6">Start 6</a> before interpreting long-term changes.</p>
<p class="experiment"><strong>Reconstruct a field history.</strong> Change the timing of cultivation and cover. Follow erosion and deposition at opposite ends of a slope. Compare a wet year with the average over the period represented by the cores.</p>
<div class="actions"><a class="run launch" href="https://impact-erosion.streamlit.app/T5_Erosion_History" aria-label="Launch interactive lesson Test 5 on Streamlit">Launch interactive lesson</a><a class="run binder" href="https://mybinder.org/v2/gh/iMPACT-erosion/iMPACT-erosion/HEAD?urlpath=notebooks/iMPACT-Test/5.Reconstructing_soil_erosion_history.ipynb" aria-label="Run Test 5 on Binder">Run on Binder</a><a href="https://github.com/iMPACT-erosion/iMPACT-erosion/blob/main/iMPACT-Test/5.Reconstructing_soil_erosion_history.ipynb" aria-label="View Test 5 on GitHub">View on GitHub</a><a class="back" href="#lessons">Back to list ↑</a></div>
</article>
<article class="lesson" id="lesson-6">
<h3><span class="num">06</span>Model performance evaluation</h3>
<p class="prompt">Can a model follow every peak and still overpredict soil loss?</p>
<p>Introduce errors into a known series. Compare bias, MAE, RMSE, correlation and Nash–Sutcliffe efficiency. Move a field-visit threshold and count missed sites and unnecessary visits.</p>
<details><summary>Preview the diagram</summary><a href="./images/lessons/Performance_overview.png"><img class="preview" width="1800" height="652" loading="lazy" src="./images/lessons/Performance_overview.png" alt="Compare the timing of a peak, the one-to-one line and the effect of one large error"></a></details>
<p>Use the performance table and maps to explain which errors matter most for the field team.</p>
<p class="experiment"><strong>Make a fair comparison.</strong> Match the FRN estimates in <a href="#lesson-4">Test 4</a> and the historical reconstruction in <a href="#lesson-5">Test 5</a> on common sites. Check whether a better average score also means fewer missed erosion sites.</p>
<div class="actions"><a class="run launch" href="https://impact-erosion.streamlit.app/T6_Model_Performance" aria-label="Launch interactive lesson Test 6 on Streamlit">Launch interactive lesson</a><a class="run binder" href="https://mybinder.org/v2/gh/iMPACT-erosion/iMPACT-erosion/HEAD?urlpath=notebooks/iMPACT-Test/6.Model_performance_evaluation.ipynb" aria-label="Run Test 6 on Binder">Run on Binder</a><a href="https://github.com/iMPACT-erosion/iMPACT-erosion/blob/main/iMPACT-Test/6.Model_performance_evaluation.ipynb" aria-label="View Test 6 on GitHub">View on GitHub</a><a class="back" href="#lessons">Back to list ↑</a></div>
</article>
<h2>Uncertainty and sensitivity</h2>
<article class="lesson" id="lesson-7">
<h3><span class="num">07</span>Monte Carlo simulations</h3>
<p class="prompt">How often does simulated soil loss exceed your threshold?</p>
<p>Vary all five RUSLE inputs. Compare the fraction of draws above a threshold for the orchard average and for individual cells. Change the number of draws and inspect sampling error.</p>
<details><summary>Preview the diagram</summary><a href="./images/lessons/Monte_Carlo_overview.png"><img class="preview" width="1800" height="652" loading="lazy" src="./images/lessons/Monte_Carlo_overview.png" alt="From uncertain RUSLE inputs to simulated soil losses and exceedance probabilities"></a></details>
<p>Export simulations and a risk map. Use <a href="./iMPACT-Test.html#lesson-8">Test 8</a> to investigate which uncertain inputs drive the result.</p>
<p class="experiment"><strong>Separate two sources of uncertainty.</strong> Apply shared Monte Carlo draws to eight RUSLE formulations, then add two tillage laws. Compare equation choice, parameter variation and their interaction. Can a core switch from erosion to deposition?</p>
<div class="actions"><a class="run launch" href="https://impact-erosion.streamlit.app/T7_Monte_Carlo" aria-label="Launch interactive lesson Test 7 on Streamlit">Launch interactive lesson</a><a class="run binder" href="https://mybinder.org/v2/gh/iMPACT-erosion/iMPACT-erosion/HEAD?urlpath=notebooks/iMPACT-Test/7.Monte_Carlo_simulations.ipynb" aria-label="Run Test 7 on Binder">Run on Binder</a><a href="https://github.com/iMPACT-erosion/iMPACT-erosion/blob/main/iMPACT-Test/7.Monte_Carlo_simulations.ipynb" aria-label="View Test 7 on GitHub">View on GitHub</a><a class="back" href="#lessons">Back to list ↑</a></div>
</article>
<article class="lesson" id="lesson-8">
<h3><span class="num">08</span>Global sensitivity analysis</h3>
<p class="prompt">If you had one more day in the field, what would you measure first?</p>
<p>Use the PAWN method in SAFE Toolbox for Python. Compare each input with a dummy variable, narrow the assumed range of C and check ranking stability across seeds and sample sizes.</p>
<details><summary>Preview the diagram</summary><a href="./images/lessons/PAWN_overview.png"><img class="preview" width="1800" height="652" loading="lazy" src="./images/lessons/PAWN_overview.png" alt="From conditional loss distributions to PAWN sensitivity rankings"></a></details>
<p>Save the sensitivity estimates and identify a measurement priority that survives changes in assumptions.</p>
<p class="experiment"><strong>Compare 16 formulations.</strong> Reuse the <a href="#lesson-7">paired draws</a>. Compare PAWN rankings for local net loss, threshold exceedance and outlet yield. Change one equation at a time. Does the same measurement still come first?</p>
<div class="actions"><a class="run launch" href="https://impact-erosion.streamlit.app/T8_Global_Sensitivity" aria-label="Launch interactive lesson Test 8 on Streamlit">Launch interactive lesson</a><a class="run binder" href="https://mybinder.org/v2/gh/iMPACT-erosion/iMPACT-erosion/HEAD?urlpath=notebooks/iMPACT-Test/8.Global_sensitivity_analysis.ipynb" aria-label="Run Test 8 on Binder">Run on Binder</a><a href="https://github.com/iMPACT-erosion/iMPACT-erosion/blob/main/iMPACT-Test/8.Global_sensitivity_analysis.ipynb" aria-label="View Test 8 on GitHub">View on GitHub</a><a class="back" href="#lessons">Back to list ↑</a></div>
</article>
<h2>Calibration and validation</h2>
<article class="lesson" id="lesson-9">
<h3><span class="num">09</span>Model calibration</h3>
<p class="prompt">Can you estimate the cover factor C by hand as well as an optimiser?</p>
<p>Fit C manually on western sites, minimise RMSE automatically and compare the two fits. Try simulated observations with a known answer before exploring field data. Test how P changes the fitted C.</p>
<details><summary>Preview the diagram</summary><a href="./images/lessons/Calibration_overview.png"><img class="preview" width="1800" height="652" loading="lazy" src="./images/lessons/Calibration_overview.png" alt="Calibration workflow using the Montefrío sampling locations and simulated targets"></a></details>
<p>Save your fitted values and site split for <a href="./iMPACT-Test.html#lesson-10">Test 10</a>. Keep the eastern sites out of calibration.</p>
<p class="experiment"><strong>Explore equifinality.</strong> Fit C, transport capacity and the tillage coefficient to western FRN estimates by hand and by grid search across 16 formulations. Keep several solutions with similar errors. Do they predict the same sediment yield?</p>
<div class="actions"><a class="run launch" href="https://impact-erosion.streamlit.app/T9_Calibration" aria-label="Launch interactive lesson Test 9 on Streamlit">Launch interactive lesson</a><a class="run binder" href="https://mybinder.org/v2/gh/iMPACT-erosion/iMPACT-erosion/HEAD?urlpath=notebooks/iMPACT-Test/9.Model_calibration.ipynb" aria-label="Run Test 9 on Binder">Run on Binder</a><a href="https://github.com/iMPACT-erosion/iMPACT-erosion/blob/main/iMPACT-Test/9.Model_calibration.ipynb" aria-label="View Test 9 on GitHub">View on GitHub</a><a class="back" href="#lessons">Back to list ↑</a></div>
</article>
<article class="lesson" id="lesson-10">
<h3><span class="num">10</span>Model validation and predictive uncertainty</h3>
<p class="prompt">How often does your prediction interval contain a new observation?</p>
<p>Reuse the fit from Test 9 or reproduce the practice experiment. Bootstrap western sites, check coverage and interval width in the east, then compare three spatial folds.</p>
<details open><summary>Preview the diagram</summary><a href="./images/lessons/Validation_overview.png"><img class="preview" width="1800" height="652" loading="lazy" src="./images/lessons/Validation_overview.png" alt="From a western calibration to eastern predictions and a check of interval coverage"></a></details>
<p>Export predictions and validation scores. If eastern errors influenced calibration, reserve new sites for an independent test.</p>
<p class="experiment"><strong>Open the eastern FRN data.</strong> Evaluate the 16 frozen fits. Compare the best western fit with forecasts that weight acceptable parameter sets or formulations equally. Check interval width and coverage, then separate model disagreement from prediction error.</p>
<div class="actions"><a class="run launch" href="https://impact-erosion.streamlit.app/T10_Validation" aria-label="Launch interactive lesson Test 10 on Streamlit">Launch interactive lesson</a><a class="run binder" href="https://mybinder.org/v2/gh/iMPACT-erosion/iMPACT-erosion/HEAD?urlpath=notebooks/iMPACT-Test/10.Model_validation_and_predictive_uncertainty.ipynb" aria-label="Run Test 10 on Binder">Run on Binder</a><a href="https://github.com/iMPACT-erosion/iMPACT-erosion/blob/main/iMPACT-Test/10.Model_validation_and_predictive_uncertainty.ipynb" aria-label="View Test 10 on GitHub">View on GitHub</a><a class="back" href="#lessons">Back to list ↑</a></div>
</article>
<p class="guide">Return to <a href="./iMPACT-Start.html#lesson-10">the orchard decision</a>. Would you choose the same locations after testing your assumptions? Continue with <a href="./iMPACT-Explore.html#lesson-1">a synthetic catchment</a> to isolate the effect of terrain.</p>
<p><a href="https://github.com/iMPACT-erosion/iMPACT-erosion/tree/main/iMPACT-Test">Browse iMPACT-Test on GitHub</a> · <a href="./contact.html">Report a problem</a></p>
</div>
