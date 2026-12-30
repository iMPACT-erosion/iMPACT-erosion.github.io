---
layout: page
title: iMPACT-Start
nav: true
---
<link rel="stylesheet" href="./assets/lessons.css">
<div class="impact">
<img class="brand section" src="./images/iMPACT-Start_logo.png" alt="iMPACT-Start">
<p class="kicker">11 interactive lessons</p>
<p class="intro">Where would you protect an olive orchard first? Follow rain across a landscape, estimate how much soil moves and test a conservation plan in Montefrío or Santa Cruz.</p>
<div class="guide"><p><strong>Try the whole model first.</strong> Open <a href="#lesson-10">the RUSLE challenge</a> with the supplied inputs. To build your own scenario, save results from <a href="#lesson-6">lessons 6–9</a> and select them in lesson 10.</p>
<p><strong>Start with the terrain.</strong> Follow <a href="#lesson-2">lessons 2–4</a> to fill depressions, route runoff and delineate a catchment. Then compare water erosion with <a href="#lesson-5">soil moved by tillage</a>. Bring both processes together in <a href="#lesson-11">the sediment budget</a>.</p></div>
<h2 id="lessons">Choose a lesson</h2>
<p>Choose <strong>Launch interactive lesson</strong> to experiment in Streamlit (beta) without writing code. Use Binder to run the Python notebook or GitHub to read it.</p>
<nav class="toc" aria-label="Lesson list">
<a href="#lesson-1"><span class="num">01</span>Fill climate data gaps</a>
<a href="#lesson-2"><span class="num">02</span>Fill sinks in a digital elevation model</a>
<a href="#lesson-3"><span class="num">03</span>Flow accumulation</a>
<a href="#lesson-4"><span class="num">04</span>Catchment delineation</a>
<a href="#lesson-5"><span class="num">05</span>Tillage erosion</a>
<a href="#lesson-6"><span class="num">06</span>Rainfall erosivity · R</a>
<a href="#lesson-7"><span class="num">07</span>Soil erodibility · K</a>
<a href="#lesson-8"><span class="num">08</span>Topographic factor · LS</a>
<a href="#lesson-9"><span class="num">09</span>Land cover and support practices · C and P</a>
<a href="#lesson-10"><span class="num">10</span>Soil erosion modelling with RUSLE</a>
<a href="#lesson-11"><span class="num">11</span>From gross soil loss to sediment yield</a>
</nav>
<p>Open a diagram for a preview. In Jupyter, run the cells in order, change one setting and use the self-check to test your reasoning. Save buttons create new folders under <code>results</code>. To reuse files, stay in the same session or <a href="./Install.html">work locally</a>.</p>
<h2>Weather and drainage</h2>
<article class="lesson" id="lesson-1">
<h3><span class="num">01</span>Fill climate data gaps</h3>
<p class="prompt">Was the gauge silent or was the day dry?</p>
<p>Fit monthly temperature and wet-day rainfall distributions to the Montefrío records. Change the random seed, hide known observations and check how well you recover them.</p>
<details open><summary>Preview the diagram</summary><a href="./images/lessons/Weather_gaps.png"><img class="preview" width="1150" height="437" loading="lazy" src="./images/lessons/Weather_gaps.png" alt="Shaded gaps and measured values in the Montefrío teaching record"></a></details>
<p>Save a daily series with flags for generated values. Use it in <a href="./iMPACT-Start.html#lesson-6">Start 6</a> or <a href="./iMPACT-Test.html#lesson-5">Test 5</a>.</p>
<div class="actions"><a class="run launch" href="https://impact-erosion.streamlit.app/S1_Climate_Gaps" aria-label="Launch interactive lesson Start 1 on Streamlit">Launch interactive lesson</a><a class="run binder" href="https://mybinder.org/v2/gh/iMPACT-erosion/iMPACT-erosion/HEAD?urlpath=notebooks/iMPACT-Start/1.Fill_climate_data_gaps.ipynb" aria-label="Run Start 1 on Binder">Run on Binder</a><a href="https://github.com/iMPACT-erosion/iMPACT-erosion/blob/main/iMPACT-Start/1.Fill_climate_data_gaps.ipynb" aria-label="View Start 1 on GitHub">View on GitHub</a><a class="back" href="#lessons">Back to list ↑</a></div>
</article>
<article class="lesson" id="lesson-2">
<h3><span class="num">02</span>Fill sinks in a digital elevation model</h3>
<p class="prompt">How much water could a hollow hold before it spills?</p>
<p>Change the floor of a nine-cell depression, then inspect the elevation corrections across an orchard. Estimate the fill volume and decide which depressions merit a field check.</p>
<details><summary>Preview the diagram</summary><a href="./images/lessons/Sinks_overview.png"><img class="preview" width="1150" height="448" loading="lazy" src="./images/lessons/Sinks_overview.png" alt="Montefrío elevation survey and the depth added in depressions"></a></details>
<p>Save the filled terrain and depth of fill. Open the terrain in <a href="./iMPACT-Start.html#lesson-3">Start 3</a> or <a href="./iMPACT-Start.html#lesson-4">Start 4</a>.</p>
<div class="actions"><a class="run launch" href="https://impact-erosion.streamlit.app/S2_Fill_Sinks" aria-label="Launch interactive lesson Start 2 on Streamlit">Launch interactive lesson</a><a class="run binder" href="https://mybinder.org/v2/gh/iMPACT-erosion/iMPACT-erosion/HEAD?urlpath=notebooks/iMPACT-Start/2.Fill_sinks.ipynb" aria-label="Run Start 2 on Binder">Run on Binder</a><a href="https://github.com/iMPACT-erosion/iMPACT-erosion/blob/main/iMPACT-Start/2.Fill_sinks.ipynb" aria-label="View Start 2 on GitHub">View on GitHub</a><a class="back" href="#lessons">Back to list ↑</a></div>
</article>
<article class="lesson" id="lesson-3">
<h3><span class="num">03</span>Flow accumulation</h3>
<p class="prompt">Where does runoff concentrate when it can take more than one path?</p>
<p>Compare D8 routing with a multiple-flow method. Follow one cell, check the area reaching the outlets and move the threshold that defines a potential channel.</p>
<details><summary>Preview the diagram</summary><a href="./images/lessons/Flow_overview.png"><img class="preview" width="1150" height="448" loading="lazy" src="./images/lessons/Flow_overview.png" alt="D8 and multiple-flow contributing cell counts for Montefrío on logarithmic scales"></a></details>
<p>Export both routing tables, slope, direction, accumulation grids and channel masks. <a href="./iMPACT-Start.html#lesson-4">Start 4</a> can reuse the terrain.</p>
<div class="actions"><a class="run launch" href="https://impact-erosion.streamlit.app/S3_Flow_Accumulation" aria-label="Launch interactive lesson Start 3 on Streamlit">Launch interactive lesson</a><a class="run binder" href="https://mybinder.org/v2/gh/iMPACT-erosion/iMPACT-erosion/HEAD?urlpath=notebooks/iMPACT-Start/3.Flow_accumulation.ipynb" aria-label="Run Start 3 on Binder">Run on Binder</a><a href="https://github.com/iMPACT-erosion/iMPACT-erosion/blob/main/iMPACT-Start/3.Flow_accumulation.ipynb" aria-label="View Start 3 on GitHub">View on GitHub</a><a class="back" href="#lessons">Back to list ↑</a></div>
</article>
<article class="lesson" id="lesson-4">
<h3><span class="num">04</span>Catchment delineation</h3>
<p class="prompt">How far does the drainage boundary move when you move the outlet?</p>
<p>Choose an outlet on the map by its accumulation rank. Trace its upstream neighbours, check the area against the D8 count and compare two channel networks.</p>
<details><summary>Preview the diagram</summary><a href="./images/lessons/Basin_overview.png"><img class="preview" width="1150" height="448" loading="lazy" src="./images/lessons/Basin_overview.png" alt="D8 pathways and contributing terrain for the outlet marked in red"></a></details>
<p>Export the catchment, masks and routing tables. Later lessons keep the supplied boundaries so that field locations and maps stay aligned.</p>
<div class="actions"><a class="run launch" href="https://impact-erosion.streamlit.app/S4_Catchment_Delineation" aria-label="Launch interactive lesson Start 4 on Streamlit">Launch interactive lesson</a><a class="run binder" href="https://mybinder.org/v2/gh/iMPACT-erosion/iMPACT-erosion/HEAD?urlpath=notebooks/iMPACT-Start/4.Catchment_delineation.ipynb" aria-label="Run Start 4 on Binder">Run on Binder</a><a href="https://github.com/iMPACT-erosion/iMPACT-erosion/blob/main/iMPACT-Start/4.Catchment_delineation.ipynb" aria-label="View Start 4 on GitHub">View on GitHub</a><a class="back" href="#lessons">Back to list ↑</a></div>
</article>
<h2>Soil movement by tillage</h2>
<article class="lesson" id="lesson-5">
<h3><span class="num">05</span>Tillage erosion</h3>
<p class="prompt">Can a ridge lose soil while the field loses none overall?</p>
<p>Move a transect across the map. Compare erosion on convex slopes with deposition in hollows. Change the depth, direction and number of passes to halve soil removal while retaining at least one pass.</p>
<details><summary>Preview the diagram</summary><a href="./images/lessons/Tillage_overview.png"><img class="preview" width="1595" height="464" loading="lazy" src="./images/lessons/Tillage_overview.png" alt="A convex shoulder loses soil while a concave footslope gains soil on a simulated hillslope"></a></details>
<p>Check the mass balance and export signed maps. In <a href="#lesson-11">Start 11</a>, add signed tillage rates to net water erosion. Can the same cell switch from loss to gain?</p>
<div class="actions"><a class="run launch" href="https://impact-erosion.streamlit.app/S5_Tillage_Erosion" aria-label="Launch interactive lesson Start 5 on Streamlit">Launch interactive lesson</a><a class="run binder" href="https://mybinder.org/v2/gh/iMPACT-erosion/iMPACT-erosion/HEAD?urlpath=notebooks/iMPACT-Start/5.Tillage_erosion.ipynb" aria-label="Run Start 5 on Binder">Run on Binder</a><a href="https://github.com/iMPACT-erosion/iMPACT-erosion/blob/main/iMPACT-Start/5.Tillage_erosion.ipynb" aria-label="View Start 5 on GitHub">View on GitHub</a><a class="back" href="#lessons">Back to list ↑</a></div>
</article>
<h2>Build the RUSLE factors</h2>
<article class="lesson" id="lesson-6">
<h3><span class="num">06</span>Rainfall erosivity · R</h3>
<p class="prompt">Do two storms that deliver 24 mm have the same erosive power?</p>
<p>Move the rainfall peak, calculate the wettest half-hour intensity and explore individual storms. Check annual coverage and compare event erosivity with the Modified Fournier Index.</p>
<details><summary>Preview the diagram</summary><a href="./images/lessons/Rainfall_erosivity.png"><img class="preview" width="1300" height="429" loading="lazy" src="./images/lessons/Rainfall_erosivity.png" alt="Two storms deliver 24 mm in two hours. The one with a short burst has much higher erosivity."></a></details>
<p><a href="./iMPACT-Start.html#lesson-10">Start 10</a> can average complete, usable years from the annual CSV. The monthly proxy is a separate exercise.</p>
<p class="experiment"><strong>Change the equation.</strong> Apply Brown–Foster and logarithmic rainfall energy equations to the same storms and usable years. Which events account for the difference in annual R?</p>
<div class="actions"><a class="run launch" href="https://impact-erosion.streamlit.app/S6_Rainfall_Erosivity" aria-label="Launch interactive lesson Start 6 on Streamlit">Launch interactive lesson</a><a class="run binder" href="https://mybinder.org/v2/gh/iMPACT-erosion/iMPACT-erosion/HEAD?urlpath=notebooks/iMPACT-Start/6.Rainfall_erosivity.ipynb" aria-label="Run Start 6 on Binder">Run on Binder</a><a href="https://github.com/iMPACT-erosion/iMPACT-erosion/blob/main/iMPACT-Start/6.Rainfall_erosivity.ipynb" aria-label="View Start 6 on GitHub">View on GitHub</a><a class="back" href="#lessons">Back to list ↑</a></div>
</article>
<article class="lesson" id="lesson-7">
<h3><span class="num">07</span>Soil erodibility · K</h3>
<p class="prompt">Which soil is more likely to erode under the same storm?</p>
<p>Change texture, organic matter, structure and permeability. Select two field samples and compare the terms that explain their K values. Identify missing measurements before mapping.</p>
<details><summary>Preview the diagram</summary><a href="./images/lessons/K_overview.png"><img class="preview" width="1320" height="396" loading="lazy" src="./images/lessons/K_overview.png" alt="Replacing 30 percentage points of sand with silt increases K from 0.0200 to 0.0429 and modelled loss from 4.20 to 9.01 tonnes per hectare per year."></a></details>
<p>Export a workbook of usable samples. Compare interpolation methods in <a href="./iMPACT-Test.html#lesson-2">Test 2</a> or use inverse distance weighting in <a href="./iMPACT-Start.html#lesson-10">Start 10</a>.</p>
<p class="experiment"><strong>Revisit a sample.</strong> Compare the nomograph and EPIC estimates at the same sites. Does the choice of equation change which soils you would sample again?</p>
<div class="actions"><a class="run launch" href="https://impact-erosion.streamlit.app/S7_Soil_Erodibility" aria-label="Launch interactive lesson Start 7 on Streamlit">Launch interactive lesson</a><a class="run binder" href="https://mybinder.org/v2/gh/iMPACT-erosion/iMPACT-erosion/HEAD?urlpath=notebooks/iMPACT-Start/7.Soil_erodibility.ipynb" aria-label="Run Start 7 on Binder">Run on Binder</a><a href="https://github.com/iMPACT-erosion/iMPACT-erosion/blob/main/iMPACT-Start/7.Soil_erodibility.ipynb" aria-label="View Start 7 on GitHub">View on GitHub</a><a class="back" href="#lessons">Back to list ↑</a></div>
</article>
<article class="lesson" id="lesson-8">
<h3><span class="num">08</span>Topographic factor · LS</h3>
<p class="prompt">Can a gentle slope lose more soil than a steep one?</p>
<p>Change plot length and steepness, then select two cells to compare slope, contributing area, L and S. Switch routing methods while keeping the channel mask fixed.</p>
<details><summary>Preview the diagram</summary><a href="./images/lessons/Topography_overview.png"><img class="preview" width="1265" height="408" loading="lazy" src="./images/lessons/Topography_overview.png" alt="Montefrío hillslopes. Dinf length factor, slope steepness and their product, each with its own colour scale."></a></details>
<p>Save the L, S and LS grids. Select the same LS run in <a href="./iMPACT-Start.html#lesson-9">Start 9</a> and <a href="./iMPACT-Start.html#lesson-10">Start 10</a>.</p>
<p class="experiment"><strong>Isolate steepness.</strong> Hold flow paths and slope length fixed. Compare the piecewise and quadratic steepness equations near a 9% slope and on steeper ground. Save both LS maps for <a href="#lesson-10">Start 10</a>.</p>
<div class="actions"><a class="run launch" href="https://impact-erosion.streamlit.app/S8_Topographic_Factor" aria-label="Launch interactive lesson Start 8 on Streamlit">Launch interactive lesson</a><a class="run binder" href="https://mybinder.org/v2/gh/iMPACT-erosion/iMPACT-erosion/HEAD?urlpath=notebooks/iMPACT-Start/8.Topographic_factor.ipynb" aria-label="Run Start 8 on Binder">Run on Binder</a><a href="https://github.com/iMPACT-erosion/iMPACT-erosion/blob/main/iMPACT-Start/8.Topographic_factor.ipynb" aria-label="View Start 8 on GitHub">View on GitHub</a><a class="back" href="#lessons">Back to list ↑</a></div>
</article>
<article class="lesson" id="lesson-9">
<h3><span class="num">09</span>Land cover and support practices · C and P</h3>
<p class="prompt">When would you protect the orchard if you had only four months of extra cover?</p>
<p>Use the Montefrío teaching record to weight monthly cover by rainfall erosivity. Compare cover alone, a support practice alone and both together. Map the soil loss each plan could avoid.</p>
<details><summary>Preview the diagram</summary><a href="./images/lessons/Management_overview.png"><img class="preview" width="1375" height="475" loading="lazy" src="./images/lessons/Management_overview.png" alt="Four months of cover coincide with 5.8 percent of erosivity from May to August and 48.4 percent from November to February in the Montefrío example."></a></details>
<p>Save a calendar, summary and maps. Reuse C and P in <a href="./iMPACT-Start.html#lesson-10">Start 10</a> with the same R, K and LS to reproduce the managed scenario.</p>
<div class="actions"><a class="run launch" href="https://impact-erosion.streamlit.app/S9_Cover_and_Practices" aria-label="Launch interactive lesson Start 9 on Streamlit">Launch interactive lesson</a><a class="run binder" href="https://mybinder.org/v2/gh/iMPACT-erosion/iMPACT-erosion/HEAD?urlpath=notebooks/iMPACT-Start/9.Land_Cover_and_Practices_factors.ipynb" aria-label="Run Start 9 on Binder">Run on Binder</a><a href="https://github.com/iMPACT-erosion/iMPACT-erosion/blob/main/iMPACT-Start/9.Land_Cover_and_Practices_factors.ipynb" aria-label="View Start 9 on GitHub">View on GitHub</a><a class="back" href="#lessons">Back to list ↑</a></div>
</article>
<h2>Make a conservation decision</h2>
<article class="lesson" id="lesson-10">
<h3><span class="num">10</span>Soil erosion modelling with RUSLE</h3>
<p class="prompt">Can you reduce loss by 20% while treating only 20% of the orchard?</p>
<p>Combine R, K, LS, C and P. Check one cell by hand and compare scenarios over their common area. Try random placement, highest K, highest LS or highest predicted loss first.</p>
<details open><summary>Preview the diagram</summary><a href="./images/lessons/RUSLE_overview.png"><img class="preview" width="1800" height="652" loading="lazy" src="./images/lessons/RUSLE_overview.png" alt="Montefrío example showing soil erodibility, topography and annual sheet and rill erosion estimated with RUSLE"></a></details>
<p>Export your input maps, treatment area and avoided loss. Explore how the decision changes under uncertainty in <a href="./iMPACT-Test.html#lesson-7">Test 7</a>.</p>
<p class="experiment"><strong>Eight formulations.</strong> Combine two R equations, two K methods and two LS maps. Compare the range of predicted loss and count how often each cell receives priority. Save the ensemble and test a fixed intervention across all eight maps.</p>
<div class="actions"><a class="run launch" href="https://impact-erosion.streamlit.app/S10_RUSLE_Modelling" aria-label="Launch interactive lesson Start 10 on Streamlit">Launch interactive lesson</a><a class="run binder" href="https://mybinder.org/v2/gh/iMPACT-erosion/iMPACT-erosion/HEAD?urlpath=notebooks/iMPACT-Start/10.Soil_erosion_modelling_RUSLE.ipynb" aria-label="Run Start 10 on Binder">Run on Binder</a><a href="https://github.com/iMPACT-erosion/iMPACT-erosion/blob/main/iMPACT-Start/10.Soil_erosion_modelling_RUSLE.ipynb" aria-label="View Start 10 on GitHub">View on GitHub</a><a class="back" href="#lessons">Back to list ↑</a></div>
</article>
<h2>From the hillslope to the outlet</h2>
<article class="lesson" id="lesson-11">
<h3><span class="num">11</span>From gross soil loss to sediment yield</h3>
<p class="prompt">If the gauge records 45 tonnes, how much soil moved uphill of the gauge?</p>
<p>Trace a D8 flow path. Use the <a href="#lesson-10">RUSLE map</a> as an approximate source in an annual sediment budget. Change transport capacity and channel storage, then check that deposition and sediment export account for the supply.</p>
<details open><summary>Preview the sediment budget</summary><a href="./images/lessons/Sediment_budget.svg"><img class="preview" width="1000" height="320" loading="lazy" src="./images/lessons/Sediment_budget.svg" alt="Annual example in tonnes. Of 100 supplied, 40 settle on slopes, 15 stay in the channel and 45 reach the outlet."></a></details>
<p>Combine net water erosion with <a href="#lesson-5">tillage redistribution</a>. Compare signed rates at soil cores with estimates from fallout radionuclides (FRN). Use the outlet gauge to assess sediment yield.</p>
<p class="experiment"><strong>Try it.</strong> Set transport capacity to zero, then remove the limit. Where does sediment accumulate? Save the maps and investigate the field evidence in <a href="./iMPACT-Test.html#lesson-4">Test 4</a>.</p>
<div class="actions"><a class="run launch" href="https://impact-erosion.streamlit.app/S11_Sediment_Yield" aria-label="Launch interactive lesson Start 11 on Streamlit">Launch interactive lesson</a><a class="run binder" href="https://mybinder.org/v2/gh/iMPACT-erosion/iMPACT-erosion/HEAD?urlpath=notebooks/iMPACT-Start/11.From_gross_soil_loss_to_sediment_yield.ipynb" aria-label="Run Start 11 on Binder">Run on Binder</a><a href="https://github.com/iMPACT-erosion/iMPACT-erosion/blob/main/iMPACT-Start/11.From_gross_soil_loss_to_sediment_yield.ipynb" aria-label="View Start 11 on GitHub">View on GitHub</a><a class="back" href="#lessons">Back to list ↑</a></div>
</article>
<p class="guide">Next, <a href="./iMPACT-Test.html">test the reliability of your estimates</a> with field observations, simulations and validation.</p>
<p><a href="https://github.com/iMPACT-erosion/iMPACT-erosion/tree/main/iMPACT-Start">Browse iMPACT-Start on GitHub</a> · <a href="./contact.html">Report a problem</a></p>
</div>
