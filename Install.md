---
layout: page
title: Install
nav: true
---
<link rel="stylesheet" href="./assets/lessons.css">
<div class="impact">
<h2>Run iMPACT-erosion in your browser</h2>
<p>Choose a notebook in <a href="./iMPACT-Start.html">Start</a>, <a href="./iMPACT-Test.html">Test</a> or <a href="./iMPACT-Explore.html">Explore</a> and select <strong>Run on Binder</strong>. The first launch may take a few minutes. Use <strong>View on GitHub</strong> to read the notebook without running code.</p>
<div class="guide"><p><strong>Keep your work.</strong> Binder sessions are temporary. Download the files you want to keep before leaving. To reuse an export in the same session, open the next notebook from Jupyter’s file browser. A new Binder launch can start a separate workspace.</p></div>
<h2>Install the project locally</h2>
<p>Use a terminal with Conda and Git available. If you already have the project, open its root folder and start with the environment step. Keep <code>Case_studies</code>, <code>iMPACTools</code> and the notebook folders together.</p>
<h3>1. Get the project</h3>
<pre><code>git clone https://github.com/iMPACT-erosion/iMPACT-erosion.git
cd iMPACT-erosion</code></pre>
<p>Alternatively, <a href="https://github.com/iMPACT-erosion/iMPACT-erosion/archive/refs/heads/main.zip">download the project ZIP</a>, extract it and open the directory containing <code>environment.yml</code>.</p>
<h3>2. Create the environment</h3>
<pre><code>conda env create -f environment.yml</code></pre>
<p>The <a href="https://github.com/iMPACT-erosion/iMPACT-erosion/blob/main/environment.yml">project environment</a> includes Python 3.10, JupyterLab, interactive widgets, tools for GeoTIFF and Excel files, and SAFEpython for global sensitivity analysis.</p>
<h3>3. Start JupyterLab</h3>
<pre><code>conda activate iMPACT-erosion
jupyter lab</code></pre>
<p>Repeat this last step when you return. In JupyterLab, open <code>iMPACT-Start</code>, <code>iMPACT-Test</code> or <code>iMPACT-Explore</code>. Run cells from the top with <kbd>Shift</kbd> + <kbd>Enter</kbd>. To check the installation, open <a href="./iMPACT-Start.html#lesson-2">Fill sinks</a> and move the pit floor slider. Both the diagram and the added depth should respond.</p>
<h2>Reuse your results</h2>
<p><strong>First run.</strong> Start with the supplied examples. For a shorter session, skip the optional 16-formulation experiments. To try the full analysis, start with 400 draws in <a href="./iMPACT-Explore.html#lesson-9">Explore 9</a> and increase the sample to check stability.</p>
<p>Export buttons create separate run folders inside <code>iMPACT-Start/results</code>, <code>iMPACT-Test/results</code> or <code>iMPACT-Explore/results</code>. In the next notebook, choose the same orchard and rerun the selector cell to discover the new run. Rerun the cells below it after changing a selection.</p>
<p>For example, save a management plan in <a href="./iMPACT-Start.html#lesson-9">Start 9</a>, then choose that run under <strong>C and P</strong> in <a href="./iMPACT-Start.html#lesson-10">Start 10</a>. Keep the same rainfall, soil and terrain inputs to reproduce the managed map.</p>
<p><strong>Compare field predictions.</strong> Save a signed sediment budget in <a href="./iMPACT-Start.html#lesson-11">Start 11</a> for <a href="./iMPACT-Test.html#lesson-4">Test 4</a>. To test equifinality, save the western FRN calibration in <a href="./iMPACT-Test.html#lesson-9">Test 9</a> before viewing eastern observations in <a href="./iMPACT-Test.html#lesson-10">Test 10</a>.</p>
<p>For the final decision exercise, keep the costs from <a href="./iMPACT-Explore.html#lesson-8">Explore 8</a> and use that run in <a href="./iMPACT-Explore.html#lesson-9">Explore 9</a>. Save the paired simulations and select them in <a href="./iMPACT-Explore.html#lesson-10">Explore 10</a>. Keep both folders intact, including their <code>processes</code> subfolders and any original <a href="./iMPACT-Start.html#lesson-10">Start 10 ensemble</a>. Explore 10 checks the saved costs and can replay all nine inputs on the same treatment maps.</p>
<p>If a control is missing, restart the kernel in the project environment and rerun the cells in order. If the problem persists, <a href="./contact.html">report it</a> with the notebook name, site and error message.</p>
</div>
