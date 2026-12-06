---
layout: project
title: Torque Wrench Design and Structural Optimization
description: Analytical design optimization and finite element assessment of a 600 in-lbf torque wrench.
technologies: [MATLAB, Autodesk Fusion, ANSYS Mechanical, Granta EduPack]
image: /assets/images/design_dimensions_cad.png
imagealt: Dimensioned CAD model of the optimized torque wrench
---

<style>
/* Scoped to this project only; no changes to the site-wide stylesheet. */
main.container:has(.tw-report) { max-width: 1000px; width: 100%; padding: 0 24px; }
main.container:has(.tw-report) > h1 { font-size: clamp(1.8rem, 4vw, 2.6rem); line-height: 1.2; margin-bottom: 1.5rem; }
main.container:has(.tw-report) > p > img.project-image { float: none; display: block; width: 100%; max-width: 680px; height: auto; margin: 0 auto 1.75rem; object-fit: contain; }
.tw-report { clear: both; min-width: 0; font-size: 1rem; line-height: 1.7; overflow-wrap: break-word; }
.tw-report h2 { font-size: 1.65rem; margin: 2.5rem 0 1rem; padding-bottom: .5rem; border-bottom: 1px solid rgba(128,128,128,.35); }
.tw-report h3 { font-size: 1.3rem; margin: 1.8rem 0 .8rem; }
.tw-report h4 { font-size: 1.08rem; line-height: 1.5; margin: 1.5rem 0 .65rem; }
.tw-report p { margin: 0 0 1rem; }
.tw-report figure { width: 100%; max-width: 820px; margin: 1.5rem auto 2rem; text-align: center; }
.tw-report figure img { display: block; width: 100%; max-width: 100%; height: auto; max-height: none; object-fit: contain; float: none; margin: 0 auto; border-radius: 5px; }
.tw-report figure.tw-convergence { max-width: 620px; }
.tw-report figcaption { font-size: .88rem; line-height: 1.5; margin: .65rem auto 0; opacity: .85; }
.tw-report .tw-table { width: 100%; overflow-x: auto; margin: 1rem 0 1.5rem; -webkit-overflow-scrolling: touch; }
.tw-report table { width: 100%; border-collapse: collapse; font-size: .92rem; line-height: 1.45; margin: 0; }
.tw-report th, .tw-report td { border: 1px solid rgba(128,128,128,.35); padding: .65rem .75rem; vertical-align: middle; text-align: left; }
.tw-report th { background: rgba(128,128,128,.14); font-weight: 700; }
.tw-report td:not(:first-child) { font-variant-numeric: tabular-nums; }
.tw-report tbody tr:nth-child(even) { background: rgba(128,128,128,.045); }
.tw-report .tw-wide table { min-width: 680px; }
@media (max-width: 600px) {
 main.container:has(.tw-report) { padding: 0 16px; }
 .tw-report h2 { font-size: 1.4rem; }
 .tw-report h3 { font-size: 1.18rem; }
 .tw-report th, .tw-report td { padding: .5rem; }
}
</style>

<div class="tw-report">
<p>This MAE 3270 Mechanics of Materials project investigates the design of a non-ratcheting, 3/8-inch-drive torque wrench rated for 600 in-lbf. The objective is to maximize sensitivity while attaining at least 1 in of deflection, a static safety factor of 2, a fracture safety factor of 2 for a 0.04-in crack, and a fatigue stress safety factor of 1.5 for 100,000 fully reversed loading cycles.</p>
<h2>1. The Baseline Design</h2>
<h3>1.1. Results</h3>
<h4>1. Hand calculations</h4>
<p>The baseline M42 steel handle was modeled as a rectangular cantilever beam with L = 16 in, h = 0.45 in, and b = 0.50 in. A lateral force of 37.5 lbf produces the rated torque. The nominal bending stress and load-point deflection were calculated using σ = 6T/(bh²) and δ = 4TL²/(Ebh³), respectively.</p>
<div class="tw-table">
  <table>
  <thead>
    <tr><th scope="col">Parameter</th><th scope="col">Analytical result</th></tr>
  </thead>
  <tbody>
    <tr><td>Maximum normal stress (nominal beam model)</td><td>35.556 ksi</td></tr>
    <tr><td>Load-point deflection</td><td>0.4214 in</td></tr>
    <tr><td>Static safety factor</td><td>10.406</td></tr>
    <tr><td>Fracture safety factor</td><td>0.996</td></tr>
    <tr><td>Fatigue safety factor</td><td>4.219</td></tr>
    <tr><td>Sensitivity</td><td>0.0007023 in/(in-lbf)</td></tr>
  </tbody>
  </table>
</div>

<p>The baseline fails the deflection and fracture requirements. The fracture calculation uses a finite-width single-edge-crack correction factor of 1.1951, rather than the constant factor of 1.12 used in the assignment's example.</p>
<h4>2. FEM results</h4>
<div class="tw-table">
  <table>
  <thead>
    <tr><th scope="col">Parameter</th><th scope="col">FEM result</th></tr>
  </thead>
  <tbody>
    <tr><td>Maximum normal stress anywhere</td><td>Approximately 128 ksi</td></tr>
    <tr><td>Load-point deformation</td><td>0.46732 in</td></tr>
  </tbody>
  </table>
</div>

<figure class="tw-figure">
  <a href="{{ '/assets/images/baseline_max_normal.png' | relative_url }}"><img src="{{ '/assets/images/baseline_max_normal.png' | relative_url }}" alt="Baseline global normal stress" loading="lazy"></a>
  <figcaption>Figure 1. Baseline normal stress contour under rated loading.</figcaption>
</figure>

<figure class="tw-figure">
  <a href="{{ '/assets/images/baseline_max_deformation.png' | relative_url }}"><img src="{{ '/assets/images/baseline_max_deformation.png' | relative_url }}" alt="Baseline total deformation" loading="lazy"></a>
  <figcaption>Figure 2. Baseline total deformation.</figcaption>
</figure>

<h3>1.2. Questions</h3>
<h4>1. How do the FEM and hand-calculated maximum normal stresses compare? If they differ significantly, why?</h4>
<p>The maximum FEM normal stress of approximately 128 ksi is substantially higher than the analytical value of 35.556 ksi. The analytical beam model predicts nominal bending stress and does not resolve stress concentrations at the drive–handle intersection. The sharp reentrant corners in the baseline may introduce stress singularities, making the peak stress mesh-dependent.</p>
<p>As an additional comparison, I sampled the longitudinal normal stress along the outer surface of the handle. The maximum path stress was 33.928 ksi, approximately 4.6% below the analytical prediction. This agreement supports the beam model for nominal handle stresses, but does not establish the accuracy of the global peak. A fillet was therefore introduced in the improved design.</p>
<figure class="tw-figure">
  <a href="{{ '/assets/images/baseline_max_alongpath.png' | relative_url }}"><img src="{{ '/assets/images/baseline_max_alongpath.png' | relative_url }}" alt="Baseline stress path" loading="lazy"></a>
  <figcaption>Figure 3. Additional path-based stress assessment along the baseline handle.</figcaption>
</figure>

<h4>2. How do the FEM and hand-calculated displacements compare? If they differ, why?</h4>
<p>The FEM load-point deformation of 0.46732 in is 10.9% greater than the analytical prediction of 0.4214 in. Overall deformation is governed primarily by the global bending stiffness of the handle and is less sensitive to local stress concentrations. Additional compliance from drive torsion, transverse shear, and local deformation at the drive–handle transition may explain the difference. The FEM result is total deformation rather than an independently verified directional indicator displacement.</p>
<h2>2. Your Design</h2>
<h3>2.1. Results</h3>
<h4>1. CAD model and key dimensions</h4>
<figure class="tw-figure">
  <a href="{{ '/assets/images/design_dimensions_cad.png' | relative_url }}"><img src="{{ '/assets/images/design_dimensions_cad.png' | relative_url }}" alt="Dimensioned CAD model" loading="lazy"></a>
  <figcaption>Figure 4. Optimized handle geometry with a 0.025-in drive-root fillet.</figcaption>
</figure>

<div class="tw-table">
  <table>
  <thead>
    <tr><th scope="col">Dimension</th><th scope="col">Value (in)</th></tr>
  </thead>
  <tbody>
    <tr><td>Drive axis to load point, L</td><td>24</td></tr>
    <tr><td>Handle width, h</td><td>0.435</td></tr>
    <tr><td>Handle thickness, b</td><td>0.990</td></tr>
    <tr><td>Nominal square drive width</td><td>0.375</td></tr>
    <tr><td>Drive-root fillet radius</td><td>0.025</td></tr>
  </tbody>
  </table>
</div>

<p>A discrete MATLAB grid search evaluated 1,084,482 combinations of handle length, width, and thickness for a specified material. Each candidate was screened against the four analytical design requirements and ranked by maximum deflection, minimum weight, minimum raw material cost, and maximum deflection-to-weight ratio. The maximum-deflection configuration was selected to maximize sensitivity. The fillet was added to reduce the stress concentration at the drive–handle junction.</p>
<h4>2. Material selection and relevant mechanical properties</h4>
<p>Aluminum 6061-T6 was selected based on its strength-to-weight ratio, machinability, corrosion resistance, and recyclability. Its relatively low Young's modulus compared with steel also favors elastic deflection. The material was selected using engineering judgment rather than a multi-material optimization.</p>
<div class="tw-table">
  <table>
  <thead>
    <tr><th scope="col">Property</th><th scope="col">Value</th></tr>
  </thead>
  <tbody>
    <tr><td>Young&#x27;s modulus</td><td>9.76 × 10⁶ psi</td></tr>
    <tr><td>Poisson&#x27;s ratio</td><td>0.33</td></tr>
    <tr><td>Yield strength</td><td>40,600 psi</td></tr>
    <tr><td>Fracture toughness</td><td>27,300 psi√in</td></tr>
    <tr><td>Fatigue strength at 10⁵ cycles, R = −1</td><td>28,900 psi</td></tr>
    <tr><td>Density</td><td>0.0965 lb/in³</td></tr>
    <tr><td>Raw material price</td><td>$1.29/lb</td></tr>
  </tbody>
  </table>
</div>

<p>The lower bounds of the Granta fracture toughness and fatigue strength ranges were used as conservative inputs.</p>
<h4>3. FEM loads and boundary conditions</h4>
<figure class="tw-figure">
  <a href="{{ '/assets/images/design_bc_setup.png' | relative_url }}"><img src="{{ '/assets/images/design_bc_setup.png' | relative_url }}" alt="FEA boundary conditions" loading="lazy"></a>
  <figcaption>Figure 5. Fixed support on the upper drive faces and lateral loading at the handle.</figcaption>
</figure>

<p>The upper 0.4 in of the drive's lateral faces were fixed, excluding the top face. A 25-lbf force was applied in the model's global x-direction at a distance of 24 in from the drive axis, generating the required torque of 600 in-lbf.</p>
<p>The initial mesh used a global element size of 0.20 in, a drive element size of 0.05 in, and a fillet element size of 0.01 in. It contained 55,621 nodes and 37,059 elements.</p>
<figure class="tw-figure">
  <a href="{{ '/assets/images/design_mesh_new.png' | relative_url }}"><img src="{{ '/assets/images/design_mesh_new.png' | relative_url }}" alt="Locally refined mesh" loading="lazy"></a>
  <figcaption>Figure 6. Local mesh refinement near the drive and fillet.</figcaption>
</figure>

<h4>4. FEM normal stress contour</h4>
<figure class="tw-figure">
  <a href="{{ '/assets/images/design_normal_stress.png' | relative_url }}"><img src="{{ '/assets/images/design_normal_stress.png' | relative_url }}" alt="Optimized normal stress contour" loading="lazy"></a>
  <figcaption>Figure 7. Global normal stress contour of the improved design, showing elevated stress near the drive.</figcaption>
</figure>

<h4>5. FEM results and design assessment</h4>
<div class="tw-table">
  <table>
  <thead>
    <tr><th scope="col">Parameter</th><th scope="col">Analytical</th><th scope="col">FEM</th></tr>
  </thead>
  <tbody>
    <tr><td>Maximum normal stress (nominal analytical / global FEM)</td><td>19.217 ksi</td><td>139.7 ksi</td></tr>
    <tr><td>Load-point deformation</td><td>1.7381 in</td><td>2.0049 in</td></tr>
    <tr><td>Sensitivity (in/(in-lbf))</td><td>0.002897</td><td>0.003342</td></tr>
  </tbody>
  </table>
</div>

<figure class="tw-figure">
  <a href="{{ '/assets/images/design_total_deform.png' | relative_url }}"><img src="{{ '/assets/images/design_total_deform.png' | relative_url }}" alt="Optimized deformation" loading="lazy"></a>
  <figcaption>Figure 8. Total deformation of the improved wrench under rated loading.</figcaption>
</figure>

<p>The FEM deformation exceeds the minimum requirement by approximately 100.5% and is 15.4% above the analytical prediction. The estimated FEM sensitivity is approximately 329% higher than the baseline, using total load-point deformation as a proxy for indicator displacement.</p>
<p><strong>Additional analysis: stress along the handle.</strong> The maximum path-based FEM normal stress was 18.491 ksi, 3.8% below the nominal analytical stress of 19.217 ksi. The agreement supports the analytical handle-sizing model despite substantial local stresses near the drive.</p>
<figure class="tw-figure">
  <a href="{{ '/assets/images/design_normal_along_line.png' | relative_url }}"><img src="{{ '/assets/images/design_normal_along_line.png' | relative_url }}" alt="Optimized stress path" loading="lazy"></a>
  <figcaption>Figure 9. Longitudinal normal stress sampled along the improved handle.</figcaption>
</figure>

<p><strong>Additional analysis: mesh convergence.</strong> The peak normal stress changed by only 0.26% between the two reported meshes. This suggests low sensitivity to this refinement, but does not by itself establish complete convergence or physical validity of the peak stress.</p>
<div class="tw-table tw-wide">
  <table>
  <thead>
    <tr><th scope="col">Mesh</th><th scope="col">Nodes</th><th scope="col">Elements</th><th scope="col">Peak stress (ksi)</th></tr>
  </thead>
  <tbody>
    <tr><td>Initial</td><td>55,621</td><td>37,059</td><td>139.33</td></tr>
    <tr><td>Refined</td><td>126,111</td><td>87,826</td><td>139.70</td></tr>
  </tbody>
  </table>
</div>

<figure class="tw-convergence">
  <a href="{{ '/assets/images/convergence_normal.png' | relative_url }}"><img src="{{ '/assets/images/convergence_normal.png' | relative_url }}" alt="Stress convergence history" loading="lazy"></a>
  <figcaption>Figure 10. Normal stress convergence history.</figcaption>
</figure>

<p><strong>Requirement assessment.</strong></p>
<div class="tw-table">
  <table>
  <thead>
    <tr><th scope="col">Criterion</th><th scope="col">Required</th><th scope="col">Nominal analytical result</th></tr>
  </thead>
  <tbody>
    <tr><td>Deflection</td><td>≥ 1 in</td><td>1.7381 in</td></tr>
    <tr><td>Static safety factor</td><td>≥ 2</td><td>2.113</td></tr>
    <tr><td>Fracture safety factor</td><td>≥ 2</td><td>3.343</td></tr>
    <tr><td>Fatigue safety factor</td><td>≥ 1.5</td><td>1.5039</td></tr>
  </tbody>
  </table>
</div>

<p>The nominal static safety factor was recalculated using the reported yield strength of 40.6 ksi; the original optimization table used approximately 49.9 ksi. The complete search was not rerun. All four nominal requirements are met for the selected geometry. However, the FEM global normal stress of 139.7 ksi greatly exceeds the material yield strength. The complete wrench has not been demonstrated to satisfy the local safety requirements. Further assessment of von Mises stress, support conditions, local fatigue and fracture, and possible redesign of the drive is necessary. The elastic peak should not be interpreted as a verified physical stress after yielding.</p>
<h4>6. Weight, cost, and environmental considerations</h4>
<div class="tw-table">
  <table>
  <thead>
    <tr><th scope="col">Factor</th><th scope="col">Selected design</th></tr>
  </thead>
  <tbody>
    <tr><td>Estimated handle weight</td><td>0.9974 lb</td></tr>
    <tr><td>Estimated raw material cost</td><td>$1.29</td></tr>
    <tr><td>Recyclability</td><td>Recyclable</td></tr>
    <tr><td>Machinability</td><td>Good</td></tr>
    <tr><td>Corrosion resistance</td><td>Good qualitative resistance</td></tr>
  </tbody>
  </table>
</div>

<p>These weight and cost estimates cover the simplified rectangular handle and exclude the drive, indicator, manufacturing, assembly, and finishing costs. The minimum-weight and minimum-cost candidates were identical because the material price per pound was held constant.</p>
<h3>2.2. Reflection</h3>
<h4>1. What other environmental, economic, safety, or aesthetic factors would you consider in a design that you were going to manufacture and sell?</h4>
<p>I would consider material extraction, manufacturing energy consumption, waste, and the product's life cycle. Economic considerations would include machining time, tooling, labor, assembly, quality control, and market competitiveness. Safety considerations would include accidental overloading, drive wear, fatigue, stress concentrations, and calibration accuracy. Ergonomics, grip comfort, weight distribution, surface finish, and indicator readability would also influence the final design.</p>
<h4>2. What additional information, knowledge, and skills would you need to acquire to fully design, cost, and manufacture such a torque wrench?</h4>
<p>Although I optimized geometry for a specific material, I did not perform a multi-material search. My selection of Aluminum 6061-T6 was based on engineering judgment. Given additional time, I would optimize material and geometry simultaneously to maximize the deflection-to-cost ratio while meeting safety requirements. I would also develop further knowledge of machining tolerances, tooling, production cost estimation, torque wrench calibration, industry standards, and experimental testing.</p>
<h4>3. Beyond Google searching and AI queries, and if your job depended on it, how would you acquire the requisite knowledge and skills, and where might you find the needed information?</h4>
<p>I would consult experienced engineers, machinists, and manufacturers, as well as technical handbooks, peer-reviewed literature, industry standards, and supplier datasheets. Professional training in manufacturing and quality control would complement this knowledge. Prototype manufacturing and experimental testing would help validate the analytical and numerical predictions.</p>
<h4>4. Why is lifelong learning essential for engineers, and how do you envision approaching continuous learning throughout your career?</h4>
<p>Engineering principles must be applied to evolving technologies, materials, manufacturing processes, and societal needs. This project demonstrated that classroom knowledge alone is not sufficient to develop a commercially viable product. Throughout my career, I intend to learn through technical literature, professional development, collaboration with experienced engineers, interdisciplinary research, and hands-on experimentation. I view my undergraduate education as the foundation of my engineering knowledge rather than its completion.</p>
<h2>Appendix: Parametric design comparison</h2>
<p>The following supplementary results document the MATLAB search used to select the CAD geometry. The search bounds were L = 10–24 in (0.25-in steps), h = 0.375–1 in (0.005-in steps), and b = 0.25–1 in (0.005-in steps).</p>
<div class="tw-table tw-wide">
  <table>
  <thead>
    <tr><th scope="col">Objective</th><th scope="col">L (in)</th><th scope="col">h (in)</th><th scope="col">b (in)</th><th scope="col">Deflection (in)</th><th scope="col">Weight (lb)</th><th scope="col">Cost (USD)</th></tr>
  </thead>
  <tbody>
    <tr><td>Maximum sensitivity</td><td>24</td><td>0.435</td><td>0.990</td><td>1.7381</td><td>0.9974</td><td>1.2866</td></tr>
    <tr><td>Minimum weight/cost</td><td>24</td><td>0.750</td><td>0.335</td><td>1.0022</td><td>0.5819</td><td>0.7506</td></tr>
    <tr><td>Maximum deflection/weight</td><td>24</td><td>0.515</td><td>0.705</td><td>1.4709</td><td>0.8409</td><td>1.0847</td></tr>
  </tbody>
  </table>
</div>

<div class="tw-table tw-wide">
  <table>
  <thead>
    <tr><th scope="col">Parameter</th><th scope="col">Max. sensitivity</th><th scope="col">Min. weight/cost</th><th scope="col">Max. deflection/weight</th></tr>
  </thead>
  <tbody>
    <tr><td>Nominal stress (ksi)</td><td>19.217</td><td>19.104</td><td>19.253</td></tr>
    <tr><td>Stress intensity (ksi√in)</td><td>8.1662</td><td>7.8465</td><td>8.0707</td></tr>
    <tr><td>Static safety factor (recalculated)</td><td>2.113</td><td>2.125</td><td>2.109</td></tr>
    <tr><td>Fracture safety factor</td><td>3.3430</td><td>3.4793</td><td>3.3826</td></tr>
    <tr><td>Fatigue safety factor</td><td>1.5039</td><td>1.5127</td><td>1.5011</td></tr>
    <tr><td>Sensitivity (in/(in-lbf))</td><td>0.002897</td><td>0.001670</td><td>0.002451</td></tr>
  </tbody>
  </table>
</div>

<p>The model uses I = bh³/12, σ = 6T/(bh²), δ = 4TL²/(Ebh³), and sensitivity = δ/T. For fracture, K = Yσ√(πa), where Y = 0.265(1 − α)⁴ + (0.857 + 0.265α)/(1 − α)³ᐟ² and α = a/h. The finite-width uniform-tension edge-crack expression is used as an approximation for nominal bending stress, not an exact bending solution. Weight is estimated as ρLbh. The search identifies the best candidates within the prescribed grid for a single material, not across all possible materials and shapes.</p>

</div>
