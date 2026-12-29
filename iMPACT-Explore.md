---
layout: page
title: iMPACT-Explore
nav: true
---
<link rel="stylesheet" href="./assets/lessons.css">
<div class="impact">
<img class="brand section" src="./images/iMPACT-Explore_logo.png" alt="iMPACT-Explore">
<p class="kicker">1 notebook available · 9 planned</p>
<p class="intro">What would happen if the land became steeper, storms intensified or farmers changed their management? Start with a valley you can reshape. The next experiments will take these questions to the olive orchards.</p>
<div class="guide"><p><strong>Start here.</strong> The first notebook runs without a field dataset. For background, revisit <a href="./iMPACT-Start.html#lesson-4">catchment delineation</a> and <a href="./iMPACT-Start.html#lesson-8">the topographic factor</a>. For a real orchard, try <a href="./iMPACT-Start.html#lesson-10">the RUSLE challenge</a>.</p></div>
<article class="lesson" id="lesson-1">
<p class="kicker">Available now</p>
<h2>01 · Building a synthetic catchment</h2>
<p class="prompt">Can two landscapes drain the same area and still have different erosion risks?</p>
<p>Generate a valley, move a gauge upstream and follow the largest tributary. Double the relief, compare LS on the same hillslopes and calculate the cover factor needed to restore mean soil loss.</p>
<a href="./images/lessons/Synthetic_catchment.png"><img class="preview" src="./images/lessons/Synthetic_catchment.png" alt="Synthetic valley, D8 pathways and the 62.91 hectares upstream of the red gauge."></a>
<p><strong>Try it.</strong> Keep seed 12 and move the red point until the area is as close as possible to 50 hectares. Where does a single step take you past a tributary?</p>
<p>Inspect the terrain in 3D and export six GeoTIFFs, the river profile and your settings. The map uses a local grid in metres. It represents a fictional landscape.</p>
<div class="actions"><a class="run" href="https://mybinder.org/v2/gh/iMPACT-erosion/iMPACT-erosion/HEAD?urlpath=notebooks/iMPACT-Explore/1.Building_a_synthetic_catchment.ipynb">Run on Binder</a><a href="https://github.com/iMPACT-erosion/iMPACT-erosion/blob/main/iMPACT-Explore/1.Building_a_synthetic_catchment.ipynb">View on GitHub</a><a href="./Install.html">Run locally</a></div>
</article>
<h2 id="roadmap">Planned experiments</h2>
<p>Lessons 2–10 are proposals. Expand a topic to see what you will investigate and which earlier lessons can help.</p>
<h3>Baseline and climate</h3>
<details class="guide" id="lesson-2"><summary>02 · A baseline for scenario comparisons</summary>
<p class="prompt">What should stay fixed when you compare futures?</p><p>Rebuild a reference run for Montefrío or Santa Cruz. Check factor sources, units, spatial coverage and the difference between annual rates and total mass.</p><p>Builds on Start 10 · Test 6.</p></details>
<details class="guide" id="lesson-3"><summary>03 · Rainfall scenarios and storm intensity</summary>
<p class="prompt">What if annual rainfall stays the same but storms become more intense?</p><p>Redistribute rainfall within and between storms. Compare event erosivity, annual R and the information lost when only monthly totals remain.</p><p>Builds on Start 6 · Test 5.</p></details>
<details class="guide" id="lesson-4"><summary>04 · Bias correction of rainfall scenarios</summary>
<p class="prompt">Does correcting mean rainfall also correct extreme events?</p><p>Fit a correction on a reference period, hold out other years and evaluate wet-day frequency, upper quantiles and erosivity separately.</p><p>Builds on Explore 3 · Test 6.</p></details>
<details class="guide" id="lesson-5"><summary>05 · Changing climate and soil loss</summary>
<p class="prompt">Which changes in rainfall matter most for the orchard?</p><p>Apply alternative erosivity scenarios to the same hillslopes. Compare seasonal exposure, annual losses and threshold exceedance across scenarios.</p><p>Builds on Explore 2–4 · Test 7.</p></details>
<h3>Land use and conservation</h3>
<details class="guide" id="lesson-6"><summary>06 · Land use and cover transitions</summary>
<p class="prompt">What happens if ground cover changes in only part of the catchment?</p><p>Assign alternative management calendars to selected areas. Compare the effects of timing, location and extent on the C factor and soil loss.</p><p>Builds on Start 9 · Explore 2.</p></details>
<details class="guide" id="lesson-7"><summary>07 · Combined climate and land use impacts</summary>
<p class="prompt">Can better cover offset a shift in rainfall erosivity?</p><p>Cross climate and management scenarios. Separate their individual and combined effects on a common footprint and locate new hotspots.</p><p>Builds on Explore 5 and 6.</p></details>
<details class="guide" id="lesson-8"><summary>08 · Comparing mitigation strategies</summary>
<p class="prompt">How much soil could you protect with a fixed budget?</p><p>Compare cover, support practices and targeted interventions. Track avoided loss, treated area and cost under explicit assumptions.</p><p>Builds on Start 10 · Explore 7.</p></details>
<h3>Sensitivity and decisions</h3>
<details class="guide" id="lesson-9"><summary>09 · Sensitivity across seasons and scenarios</summary>
<p class="prompt">Does the most influential factor change through time?</p><p>Extend the PAWN analysis in SAFE Toolbox across seasons and management scenarios. Check whether rankings survive changes in sample size and input ranges.</p><p>Builds on Test 8 · Explore 7.</p></details>
<details class="guide" id="lesson-10"><summary>10 · Robust decisions under uncertainty</summary>
<p class="prompt">Which intervention would you choose before knowing the future?</p><p>Compare strategies across plausible futures. Examine target attainment, worst outcomes and regret, then defend a recommendation and identify a monitoring priority.</p><p>Builds on Test 10 · Explore 8 and 9.</p></details>
<p>Ready to investigate uncertainty now? Try <a href="./iMPACT-Test.html#lesson-8">global sensitivity analysis</a> or <a href="./iMPACT-Test.html#lesson-10">validation and predictive uncertainty</a>.</p>
<p><a href="./contact.html">Suggest a scenario or report a problem</a></p>
</div>
