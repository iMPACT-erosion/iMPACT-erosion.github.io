---
layout: page
title: iMPACT-Explore
nav: true
---
<link rel="stylesheet" href="./assets/lessons.css">
<div class="impact">
<img class="brand section" src="./images/iMPACT-Explore_logo.png" alt="iMPACT-Explore">
<p class="kicker">10 interactive lessons</p>
<p class="intro">What would happen if the land became steeper, storms intensified or farmers changed their management? Start with a valley you can reshape. Then bring a reference scenario from the orchard or use your own synthetic terrain.</p>
<div class="guide"><p><strong>Start here.</strong> The first notebook runs without a field dataset. For background, revisit <a href="./iMPACT-Start.html#lesson-4">catchment delineation</a> and <a href="./iMPACT-Start.html#lesson-8">the topographic factor</a>. For a real orchard, try <a href="./iMPACT-Start.html#lesson-10">the RUSLE challenge</a>.</p></div>
<h2 id="lessons">Choose a lesson</h2>
<p>Choose <strong>Launch interactive lesson</strong> to experiment in Streamlit (beta) without writing code. Use Binder to run the Python notebook or GitHub to read it.</p>
<nav class="toc" aria-label="Lesson list">
<a href="#lesson-1"><span class="num">01</span>Building a synthetic catchment</a>
<a href="#lesson-2"><span class="num">02</span>A baseline for scenario comparisons</a>
<a href="#lesson-3"><span class="num">03</span>Rainfall scenarios and storm intensity</a>
<a href="#lesson-4"><span class="num">04</span>Bias correction of rainfall scenarios</a>
<a href="#lesson-5"><span class="num">05</span>Changing climate and soil loss</a>
<a href="#lesson-6"><span class="num">06</span>Land use and cover transitions</a>
<a href="#lesson-7"><span class="num">07</span>Combined climate and land use impacts</a>
<a href="#lesson-8"><span class="num">08</span>Comparing mitigation strategies</a>
<a href="#lesson-9"><span class="num">09</span>Sensitivity across seasons and scenarios</a>
<a href="#lesson-10"><span class="num">10</span>Robust decisions under uncertainty</a>
</nav>
<p>Try the supplied examples first. For the optional orchard experiments, compare a reference and calibrated model in lessons 2, 5 and 6. Lessons 7–10 combine eight water erosion formulations with two tillage laws. Keep the <a href="./Install.html">original run folders</a> together to replay a decision.</p>
<article class="lesson" id="lesson-1">
<h3><span class="num">01</span>Building a synthetic catchment</h3>
<p class="prompt">Can two landscapes drain the same area and still have different erosion risks?</p>
<p>Generate a valley, move a gauge upstream and follow the largest tributary. Double the relief, compare LS on the same hillslopes and calculate the cover factor needed to restore mean soil loss.</p>
<a href="./images/lessons/Synthetic_catchment.png"><img class="preview" src="./images/lessons/Synthetic_catchment.png" alt="Synthetic valley, D8 pathways and the 62.91 hectares upstream of the red gauge."></a>
<p><strong>Try it.</strong> Keep seed 12 and move the red point until the area is as close as possible to 50 hectares. Where does a single step take you past a tributary?</p>
<p>Inspect the terrain in 3D and export six GeoTIFFs, the river profile and your settings. The map uses a local grid in metres. It represents a fictional landscape.</p>
<div class="actions"><a class="run launch" href="https://impact-erosion.streamlit.app/E1_Synthetic_Catchment" aria-label="Launch interactive lesson Explore 1 on Streamlit">Launch interactive lesson</a><a class="run binder" href="https://mybinder.org/v2/gh/iMPACT-erosion/iMPACT-erosion/HEAD?urlpath=notebooks/iMPACT-Explore/1.Building_a_synthetic_catchment.ipynb" aria-label="Run Explore 1 on Binder">Run on Binder</a><a href="https://github.com/iMPACT-erosion/iMPACT-erosion/blob/main/iMPACT-Explore/1.Building_a_synthetic_catchment.ipynb" aria-label="View Explore 1 on GitHub">View on GitHub</a><a href="./Install.html">Run locally</a><a class="back" href="#lessons">Back to list ↑</a></div>
</article>
<article class="lesson" id="lesson-2">
<h3><span class="num">02</span>A baseline for scenario comparisons</h3>
<p class="prompt">Has erosion fallen, or has the map changed?</p>
<p>Choose Montefrío, Santa Cruz, a saved <a href="./iMPACT-Start.html#lesson-10">Start 10</a> baseline or the synthetic catchment from <a href="#lesson-1">Explore 1</a>. Rebuild annual loss and check the factor sources, units and modelled area.</p>
<a href="./images/lessons/Baseline_overview.png"><img class="preview" src="./images/lessons/Baseline_overview.png" alt="The Montefrío total appears to fall when the highest-loss cells disappear. The two totals on the shared area are identical."></a>
<p><strong>Try it.</strong> Hide the highest-loss cells without changing the model. Compare annual tonnes on the same land. Then raise rainfall erosivity by 25% and find the change in cover needed to offset it.</p>
<p>Save the original K and LS grids, baseline, scenario, signed change, shared footprint and comparison tables for future experiments.</p>
<p class="experiment"><strong>Choose a model.</strong> On a supplied orchard, compare the reference with a fitted C or the best western fit from <a href="./iMPACT-Test.html#lesson-9">Test 9</a>. Keep the same cells and change no management. How much apparent change comes from switching models?</p>
<div class="actions"><a class="run launch" href="https://impact-erosion.streamlit.app/E2_Scenario_Baseline" aria-label="Launch interactive lesson Explore 2 on Streamlit">Launch interactive lesson</a><a class="run binder" href="https://mybinder.org/v2/gh/iMPACT-erosion/iMPACT-erosion/HEAD?urlpath=notebooks/iMPACT-Explore/2.A_baseline_for_scenario_comparisons.ipynb" aria-label="Run Explore 2 on Binder">Run on Binder</a><a href="https://github.com/iMPACT-erosion/iMPACT-erosion/blob/main/iMPACT-Explore/2.A_baseline_for_scenario_comparisons.ipynb" aria-label="View Explore 2 on GitHub">View on GitHub</a><a href="./Install.html">Run locally</a><a class="back" href="#lessons">Back to list ↑</a></div>
</article>
<article class="lesson" id="lesson-3">
<h3><span class="num">03</span>Rainfall scenarios and storm intensity</h3>
<p class="prompt">Can erosivity rise by 25% while every monthly rainfall total stays the same?</p>
<p>Reshape storms in the Montefrío teaching record from <a href="./iMPACT-Start.html#lesson-6">Start 6</a>. Move rain into the peak half hour or transfer it from smaller storms to the deepest storm each month.</p>
<a href="./images/lessons/Rainfall_scenarios.png"><img class="preview" src="./images/lessons/Rainfall_scenarios.png" alt="The same 11.3 mm of rain produces an EI30 of 32.5 or 40.4 depending on its distribution within the storm."></a>
<p><strong>Try it.</strong> Find a storm that crosses the erosivity threshold. Check all 60 monthly totals, compare the Modified Fournier Index with annual R and apply the change to your <a href="#lesson-2">Explore 2 baseline</a>.</p>
<p>Save paired ten-minute series, storm diagnostics, monthly and annual results and scenario settings.</p>
<div class="actions"><a class="run launch" href="https://impact-erosion.streamlit.app/E3_Storm_Intensity" aria-label="Launch interactive lesson Explore 3 on Streamlit">Launch interactive lesson</a><a class="run binder" href="https://mybinder.org/v2/gh/iMPACT-erosion/iMPACT-erosion/HEAD?urlpath=notebooks/iMPACT-Explore/3.Rainfall_scenarios_and_storm_intensity.ipynb" aria-label="Run Explore 3 on Binder">Run on Binder</a><a href="https://github.com/iMPACT-erosion/iMPACT-erosion/blob/main/iMPACT-Explore/3.Rainfall_scenarios_and_storm_intensity.ipynb" aria-label="View Explore 3 on GitHub">View on GitHub</a><a href="./Install.html">Run locally</a><a class="back" href="#lessons">Back to list ↑</a></div>
</article>
<article class="lesson" id="lesson-4">
<h3><span class="num">04</span>Bias correction of rainfall scenarios</h3>
<p class="prompt">Can a rainfall model get daily totals right and still miss erosive storms?</p>
<p>Bring your <a href="#lesson-3">Explore 3 scenario</a> or rebuild the example. Introduce two simulated errors, then fit mean scaling and empirical quantile mapping with Montefrío rainfall from 2020–22.</p>
<a href="./images/lessons/Bias_correction.png"><img class="preview" src="./images/lessons/Bias_correction.png" alt="Both corrections recover mean daily rainfall during training while annual erosivity remains too low."></a>
<p><strong>Try it.</strong> Spread a short burst over an hour. Test both corrections on 2023–24, inspect individual days and measure how much the estimated change in erosivity shifts.</p>
<p>Save the mapping, paired ten-minute series, validation scores and annual erosivity for the soil loss experiment.</p>
<div class="actions"><a class="run launch" href="https://impact-erosion.streamlit.app/E4_Bias_Correction" aria-label="Launch interactive lesson Explore 4 on Streamlit">Launch interactive lesson</a><a class="run binder" href="https://mybinder.org/v2/gh/iMPACT-erosion/iMPACT-erosion/HEAD?urlpath=notebooks/iMPACT-Explore/4.Bias_correction_of_rainfall_scenarios.ipynb" aria-label="Run Explore 4 on Binder">Run on Binder</a><a href="https://github.com/iMPACT-erosion/iMPACT-erosion/blob/main/iMPACT-Explore/4.Bias_correction_of_rainfall_scenarios.ipynb" aria-label="View Explore 4 on GitHub">View on GitHub</a><a href="./Install.html">Run locally</a><a class="back" href="#lessons">Back to list ↑</a></div>
</article>
<article class="lesson" id="lesson-5">
<h3><span class="num">05</span>Changing climate and soil loss</h3>
<p class="prompt">Can an orchard lose more soil when annual rainfall erosivity stays the same?</p>
<p>Combine the <a href="#lesson-2">Montefrío baseline</a> with <a href="#lesson-4">paired rainfall series</a> and a <a href="./iMPACT-Start.html#lesson-9">cover calendar</a>. Use the supplied examples or your own saved runs.</p>
<a href="./images/lessons/Climate_loss.png"><img class="preview" src="./images/lessons/Climate_loss.png" alt="Moving scenario erosivity two months later increases exposure to winter cover. Estimated gross loss falls from 1394.6 to 1280.6 tonnes per year."></a>
<p><strong>Try it.</strong> Shift the erosive season by two months, then three. Compare the hectares above a chosen loss threshold and inspect individual hillslope cells.</p>
<p>Save the paired maps, changes, threshold crossings and monthly contributions. Compare the effects of both daily rainfall corrections.</p>
<p class="experiment"><strong>Compare two predictions.</strong> Give the reference and calibrated models the same climate and cover calendar. Find a threshold where they disagree on how much land is at risk.</p>
<div class="actions"><a class="run launch" href="https://impact-erosion.streamlit.app/E5_Climate_Loss" aria-label="Launch interactive lesson Explore 5 on Streamlit">Launch interactive lesson</a><a class="run binder" href="https://mybinder.org/v2/gh/iMPACT-erosion/iMPACT-erosion/HEAD?urlpath=notebooks/iMPACT-Explore/5.Changing_climate_and_soil_loss.ipynb" aria-label="Run Explore 5 on Binder">Run on Binder</a><a href="https://github.com/iMPACT-erosion/iMPACT-erosion/blob/main/iMPACT-Explore/5.Changing_climate_and_soil_loss.ipynb" aria-label="View Explore 5 on GitHub">View on GitHub</a><a href="./Install.html">Run locally</a><a class="back" href="#lessons">Back to list ↑</a></div>
</article>
<article class="lesson" id="lesson-6">
<h3><span class="num">06</span>Land use and cover transitions</h3>
<p class="prompt">Can you cut gross soil loss by 20% if you can improve cover on only one fifth of the orchard for four months?</p>
<p>Use the supplied Montefrío example or bring a <a href="#lesson-5">seasonal calendar</a> or <a href="#lesson-2">baseline</a>. Compare a local patch with the highest-loss and lowest-loss cells under the same historical rainfall.</p>
<a href="./images/lessons/Land_transitions.png"><img class="preview" src="./images/lessons/Land_transitions.png" alt="The same 3.87 hectares of treatment reduce loss by 19% on the highest-loss cells, 1.6% on the lowest and 6.9% in a central patch."></a>
<p><strong>Try it.</strong> Move the patch, change its size and find the minimum extra cover for each four-month window. Then replace part of the orchard with pasture, annual crops or bare fallow.</p>
<p>Save your selection, C map, monthly ratios and soil loss maps for the combined climate and land use experiment.</p>
<p class="experiment"><strong>Swap the maps.</strong> Let each model choose a treatment area. Evaluate both selections under both models. How much soil loss could you avoid by changing location alone?</p>
<div class="actions"><a class="run launch" href="https://impact-erosion.streamlit.app/E6_Land_Transitions" aria-label="Launch interactive lesson Explore 6 on Streamlit">Launch interactive lesson</a><a class="run binder" href="https://mybinder.org/v2/gh/iMPACT-erosion/iMPACT-erosion/HEAD?urlpath=notebooks/iMPACT-Explore/6.Land_use_and_cover_transitions.ipynb" aria-label="Run Explore 6 on Binder">Run on Binder</a><a href="https://github.com/iMPACT-erosion/iMPACT-erosion/blob/main/iMPACT-Explore/6.Land_use_and_cover_transitions.ipynb" aria-label="View Explore 6 on GitHub">View on GitHub</a><a href="./Install.html">Run locally</a><a class="back" href="#lessons">Back to list ↑</a></div>
</article>
<article class="lesson" id="lesson-7">
<h3><span class="num">07</span>Combined climate and land use impacts</h3>
<p class="prompt">Can better cover prevent an increase in soil loss as storms change?</p>
<p>Bring a <a href="#lesson-6">land use transition</a>, a <a href="#lesson-5">climate scenario</a> or use the supplied Montefrío example. Compare four cases on the same hillslopes.</p>
<a href="./images/lessons/Combined_impacts.png"><img class="preview" src="./images/lessons/Combined_impacts.png" alt="Cover on 3.87 hectares lowers gross loss from 1897 to 1528 tonnes per year under the trial climate. The baseline is 1395."></a>
<p><strong>Try it.</strong> Shift the erosive months and find the climate setting where your plan just meets the baseline. Map new hotspots even when total loss falls.</p>
<p>Save the four maps, the interaction between climate and land use, and the monthly contributions for the mitigation comparison.</p>
<p class="experiment"><strong>Add water and tillage.</strong> Change the number of passes on the selected land. Compare net water erosion, tillage and their signed sum. Count how many of the 16 formulations predict a local benefit and inspect the outlet budget.</p>
<div class="actions"><a class="run launch" href="https://impact-erosion.streamlit.app/E7_Combined_Impacts" aria-label="Launch interactive lesson Explore 7 on Streamlit">Launch interactive lesson</a><a class="run binder" href="https://mybinder.org/v2/gh/iMPACT-erosion/iMPACT-erosion/HEAD?urlpath=notebooks/iMPACT-Explore/7.Combined_climate_and_land_use_impacts.ipynb" aria-label="Run Explore 7 on Binder">Run on Binder</a><a href="https://github.com/iMPACT-erosion/iMPACT-erosion/blob/main/iMPACT-Explore/7.Combined_climate_and_land_use_impacts.ipynb" aria-label="View Explore 7 on GitHub">View on GitHub</a><a href="./Install.html">Run locally</a><a class="back" href="#lessons">Back to list ↑</a></div>
</article>
<article class="lesson" id="lesson-8">
<h3><span class="num">08</span>Comparing mitigation strategies</h3>
<p class="prompt">How much soil loss can you prevent with €1,200 per year?</p>
<p>Use the climate-only map from <a href="#lesson-7">Explore 7</a> or rebuild the supplied example. Compare seasonal cover, contour strips and both measures together under the same annual budget.</p>
<a href="./images/lessons/Mitigation_strategies.png"><img class="preview" src="./images/lessons/Mitigation_strategies.png" alt="At the illustrative budget of 1200 euros per year the strips cover three hectares. Their avoided loss is close to the combined package."></a>
<p><strong>Try it.</strong> Move from the highest-loss cells to a central patch. Change the annual price of strips and check when your preferred strategy changes.</p>
<p>Find the minimum cost of restoring historical loss. Save the treatment masks, avoided-loss maps and annual costs for the uncertainty exercise.</p>
<p class="experiment"><strong>Keep the budget fixed.</strong> Compare the same treatment maps across 16 formulations. Switch from gross erosion to losses on net-eroding cells and then sediment at the outlet. Would the grower and the reservoir manager choose the same package?</p>
<div class="actions"><a class="run launch" href="https://impact-erosion.streamlit.app/E8_Mitigation" aria-label="Launch interactive lesson Explore 8 on Streamlit">Launch interactive lesson</a><a class="run binder" href="https://mybinder.org/v2/gh/iMPACT-erosion/iMPACT-erosion/HEAD?urlpath=notebooks/iMPACT-Explore/8.Comparing_mitigation_strategies.ipynb" aria-label="Run Explore 8 on Binder">Run on Binder</a><a href="https://github.com/iMPACT-erosion/iMPACT-erosion/blob/main/iMPACT-Explore/8.Comparing_mitigation_strategies.ipynb" aria-label="View Explore 8 on GitHub">View on GitHub</a><a href="./Install.html">Run locally</a><a class="back" href="#lessons">Back to list ↑</a></div>
</article>
<article class="lesson" id="lesson-9">
<h3><span class="num">09</span>Sensitivity across seasons and scenarios</h3>
<p class="prompt">Which measurement would help you estimate seasonal soil loss? Would you choose the same one to assess a mitigation plan?</p>
<p>Reuse <a href="#lesson-8">your treatment areas</a>, <a href="#lesson-7">trial climate</a> or the supplied example. Apply the SAFE Toolbox PAWN method from <a href="./iMPACT-Test.html#lesson-8">Test 8</a> to four plans and four seasons.</p>
<a href="./images/lessons/Seasonal_sensitivity.png"><img class="preview" src="./images/lessons/Seasonal_sensitivity.png" alt="Seasonal erosivity leads each season, while soil erodibility leads the annual PAWN comparison in this example."></a>
<p><strong>Try it.</strong> Narrow the range of K, vary the effectiveness of cover and strips and compare the rankings with a dummy input. Check three sample sizes and three seeds.</p>
<p>Save paired simulations, sensitivity scores and stability checks for the final decision exercise.</p>
<p class="experiment"><strong>Follow one package downstream.</strong> Add transport capacity and tillage depth to the seven seasonal inputs. Compare annual PAWN scores for remaining and avoided tonnes across all 16 formulations. Test whether the same factor leads at the outlet.</p>
<div class="actions"><a class="run launch" href="https://impact-erosion.streamlit.app/E9_Seasonal_Sensitivity" aria-label="Launch interactive lesson Explore 9 on Streamlit">Launch interactive lesson</a><a class="run binder" href="https://mybinder.org/v2/gh/iMPACT-erosion/iMPACT-erosion/HEAD?urlpath=notebooks/iMPACT-Explore/9.Sensitivity_across_seasons_and_scenarios.ipynb" aria-label="Run Explore 9 on Binder">Run on Binder</a><a href="https://github.com/iMPACT-erosion/iMPACT-erosion/blob/main/iMPACT-Explore/9.Sensitivity_across_seasons_and_scenarios.ipynb" aria-label="View Explore 9 on GitHub">View on GitHub</a><a href="./Install.html">Run locally</a><a class="back" href="#lessons">Back to list ↑</a></div>
</article>
<article class="lesson" id="lesson-10">
<h3><span class="num">10</span>Robust decisions under uncertainty</h3>
<p class="prompt">Which plan would you choose before knowing the weather or how well protection will work?</p>
<p>Bring the costs from <a href="#lesson-8">Explore 8</a> and paired simulations from <a href="#lesson-9">Explore 9</a>, or start with the supplied Montefrío example. Compare target attainment, mean loss, worst loss and maximum regret.</p>
<a href="./images/lessons/Robust_decisions.png"><img class="preview" src="./images/lessons/Robust_decisions.png" alt="The combined plan achieves a 20 percent reduction in 69.9 percent of the example draws and has the lowest maximum regret."></a>
<p><strong>Try it.</strong> Raise the price of contour strips and focus on high-loss futures. Which alternatives remain affordable? Find the measurement that could change your recommendation.</p>
<p>Write your advice to the grower and save it alongside the costs, decisions and paired results.</p>
<p class="experiment"><strong>Defend one contract.</strong> Compare affordable plans within each model and draw. Minimise the largest regret or maximise the lowest target success rate across formulations. Switch from hillslopes to the outlet, lower the target from 20% to 5% and inspect the draw where your choice leaves the most soil unprotected.</p>
<div class="actions"><a class="run launch" href="https://impact-erosion.streamlit.app/E10_Robust_Decisions" aria-label="Launch interactive lesson Explore 10 on Streamlit">Launch interactive lesson</a><a class="run binder" href="https://mybinder.org/v2/gh/iMPACT-erosion/iMPACT-erosion/HEAD?urlpath=notebooks/iMPACT-Explore/10.Robust_decisions_under_uncertainty.ipynb" aria-label="Run Explore 10 on Binder">Run on Binder</a><a href="https://github.com/iMPACT-erosion/iMPACT-erosion/blob/main/iMPACT-Explore/10.Robust_decisions_under_uncertainty.ipynb" aria-label="View Explore 10 on GitHub">View on GitHub</a><a href="./Install.html">Run locally</a><a class="back" href="#lessons">Back to list ↑</a></div>
</article>
<h2 id="roadmap">Explore the full sequence</h2>
<p>Start with <a href="#lesson-1">a synthetic catchment</a>, test <a href="#lesson-5">seasonal exposure</a> and compare <a href="#lesson-8">mitigation strategies</a> before defending a decision.</p>
<p><a href="./contact.html">Suggest a scenario or report a problem</a></p>
</div>
