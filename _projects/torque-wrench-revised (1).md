---
layout: project
title: Torque Wrench Design and Structural Optimization
description: Analytical design optimization and finite element assessment of a 600 in-lbf torque wrench.
technologies: [MATLAB, Autodesk Fusion, ANSYS Mechanical, Granta EduPack]
image: /assets/images/design_dimensions_cad.png
---

This MAE 3270 Mechanics of Materials project investigates the design of a non-ratcheting, 3/8-inch-drive torque wrench rated for 600 in-lbf. The objective is to maximize sensitivity while attaining at least 1 in of deflection, a static safety factor of 2, a fracture safety factor of 2 for a 0.04-in crack, and a fatigue stress safety factor of 1.5 for 100,000 fully reversed loading cycles.

## 1. The Baseline Design

### 1.1. Results

#### 1. Hand calculations

The baseline M42 steel handle was modeled as a rectangular cantilever beam with L = 16 in, h = 0.45 in, and b = 0.50 in. A lateral force of 37.5 lbf produces the rated torque. The nominal bending stress and load-point deflection were calculated using σ = 6T/(bh²) and δ = 4TL²/(Ebh³), respectively.

| Parameter | Analytical result |
|---|---:|
| Maximum normal stress (nominal beam model) | 35.556 ksi |
| Load-point deflection | 0.4214 in |
| Static safety factor | 10.406 |
| Fracture safety factor | 0.996 |
| Fatigue safety factor | 4.219 |
| Sensitivity | 0.0007023 in/(in-lbf) |

The baseline fails the deflection and fracture requirements. The fracture calculation uses a finite-width single-edge-crack correction factor of 1.1951, rather than the constant factor of 1.12 used in the assignment's example.

#### 2. FEM results

| Parameter | FEM result |
|---|---:|
| Maximum normal stress anywhere | Approximately 128 ksi |
| Load-point deformation | 0.46732 in |

![Baseline global normal stress]({{ '/assets/images/baseline_max_normal.png' | relative_url }})
*Figure 1. Baseline normal stress contour under rated loading.*

![Baseline total deformation]({{ '/assets/images/baseline_max_deformation.png' | relative_url }})
*Figure 2. Baseline total deformation.*

### 1.2. Questions

#### 1. How do the FEM and hand-calculated maximum normal stresses compare? If they differ significantly, why?

The maximum FEM normal stress of approximately 128 ksi is substantially higher than the analytical value of 35.556 ksi. The analytical beam model predicts nominal bending stress and does not resolve stress concentrations at the drive–handle intersection. The sharp reentrant corners in the baseline may introduce stress singularities, making the peak stress mesh-dependent.

As an additional comparison, I sampled the longitudinal normal stress along the outer surface of the handle. The maximum path stress was 33.928 ksi, approximately 4.6% below the analytical prediction. This agreement supports the beam model for nominal handle stresses, but does not establish the accuracy of the global peak. A fillet was therefore introduced in the improved design.

![Baseline stress path]({{ '/assets/images/baseline_max_alongpath.png' | relative_url }})
*Figure 3. Additional path-based stress assessment along the baseline handle.*

#### 2. How do the FEM and hand-calculated displacements compare? If they differ, why?

The FEM load-point deformation of 0.46732 in is 10.9% greater than the analytical prediction of 0.4214 in. Overall deformation is governed primarily by the global bending stiffness of the handle and is less sensitive to local stress concentrations. Additional compliance from drive torsion, transverse shear, and local deformation at the drive–handle transition may explain the difference. The FEM result is total deformation rather than an independently verified directional indicator displacement.

## 2. Your Design

### 2.1. Results

#### 1. CAD model and key dimensions

![Dimensioned CAD model]({{ '/assets/images/design_dimensions_cad.png' | relative_url }})
*Figure 4. Optimized handle geometry with a 0.025-in drive-root fillet.*

| Dimension | Value (in) |
|---|---:|
| Drive axis to load point, L | 24 |
| Handle width, h | 0.435 |
| Handle thickness, b | 0.990 |
| Nominal square drive width | 0.375 |
| Drive-root fillet radius | 0.025 |

A discrete MATLAB grid search evaluated 1,084,482 combinations of handle length, width, and thickness for a specified material. Each candidate was screened against the four analytical design requirements and ranked by maximum deflection, minimum weight, minimum raw material cost, and maximum deflection-to-weight ratio. The maximum-deflection configuration was selected to maximize sensitivity. The fillet was added to reduce the stress concentration at the drive–handle junction.

#### 2. Material selection and relevant mechanical properties

Aluminum 6061-T6 was selected based on its strength-to-weight ratio, machinability, corrosion resistance, and recyclability. Its relatively low Young's modulus compared with steel also favors elastic deflection. The material was selected using engineering judgment rather than a multi-material optimization.

| Property | Value |
|---|---:|
| Young's modulus | 9.76 × 10⁶ psi |
| Poisson's ratio | 0.33 |
| Yield strength | 40,600 psi |
| Fracture toughness | 27,300 psi√in |
| Fatigue strength at 10⁵ cycles, R = −1 | 28,900 psi |
| Density | 0.0965 lb/in³ |
| Raw material price | $1.29/lb |

The lower bounds of the Granta fracture toughness and fatigue strength ranges were used as conservative inputs.

#### 3. FEM loads and boundary conditions

![FEA boundary conditions]({{ '/assets/images/design_bc_setup.png' | relative_url }})
*Figure 5. Fixed support on the upper drive faces and lateral loading at the handle.*

The upper 0.4 in of the drive's lateral faces were fixed, excluding the top face. A 25-lbf force was applied in the model's global x-direction at a distance of 24 in from the drive axis, generating the required torque of 600 in-lbf.

The initial mesh used a global element size of 0.20 in, a drive element size of 0.05 in, and a fillet element size of 0.01 in. It contained 55,621 nodes and 37,059 elements.

![Locally refined mesh]({{ '/assets/images/design_mesh_new.png' | relative_url }})
*Figure 6. Local mesh refinement near the drive and fillet.*

#### 4. FEM normal stress contour

![Optimized normal stress contour]({{ '/assets/images/design_normal_stress.png' | relative_url }})
*Figure 7. Global normal stress contour of the improved design, showing elevated stress near the drive.*

#### 5. FEM results and design assessment

| Parameter | Analytical | FEM |
|---|---:|---:|
| Maximum normal stress (nominal analytical / global FEM) | 19.217 ksi | 139.7 ksi |
| Load-point deformation | 1.7381 in | 2.0049 in |
| Sensitivity (in/(in-lbf)) | 0.002897 | 0.003342 |

![Optimized deformation]({{ '/assets/images/design_total_deform.png' | relative_url }})
*Figure 8. Total deformation of the improved wrench under rated loading.*

The FEM deformation exceeds the minimum requirement by approximately 100.5% and is 15.4% above the analytical prediction. The estimated FEM sensitivity is approximately 329% higher than the baseline, using total load-point deformation as a proxy for indicator displacement.

**Additional analysis: stress along the handle.** The maximum path-based FEM normal stress was 18.491 ksi, 3.8% below the nominal analytical stress of 19.217 ksi. The agreement supports the analytical handle-sizing model despite substantial local stresses near the drive.

![Optimized stress path]({{ '/assets/images/design_normal_along_line.png' | relative_url }})
*Figure 9. Longitudinal normal stress sampled along the improved handle.*

**Additional analysis: mesh convergence.** The peak normal stress changed by only 0.26% between the two reported meshes. This suggests low sensitivity to this refinement, but does not by itself establish complete convergence or physical validity of the peak stress.

| Mesh | Nodes | Elements | Peak stress (ksi) |
|---|---:|---:|---:|
| Initial | 55,621 | 37,059 | 139.33 |
| Refined | 126,111 | 87,826 | 139.70 |

![Stress convergence history]({{ '/assets/images/convergence_normal.png' | relative_url }})
*Figure 10. Normal stress convergence history.*

**Requirement assessment.**

| Criterion | Required | Nominal analytical result |
|---|---:|---:|
| Deflection | ≥ 1 in | 1.7381 in |
| Static safety factor | ≥ 2 | 2.113 |
| Fracture safety factor | ≥ 2 | 3.343 |
| Fatigue safety factor | ≥ 1.5 | 1.5039 |

The nominal static safety factor was recalculated using the reported yield strength of 40.6 ksi; the original optimization table used approximately 49.9 ksi. The complete search was not rerun. All four nominal requirements are met for the selected geometry. However, the FEM global normal stress of 139.7 ksi greatly exceeds the material yield strength. The complete wrench has not been demonstrated to satisfy the local safety requirements. Further assessment of von Mises stress, support conditions, local fatigue and fracture, and possible redesign of the drive is necessary. The elastic peak should not be interpreted as a verified physical stress after yielding.

#### 6. Weight, cost, and environmental considerations

| Factor | Selected design |
|---|---|
| Estimated handle weight | 0.9974 lb |
| Estimated raw material cost | $1.29 |
| Recyclability | Recyclable |
| Machinability | Good |
| Corrosion resistance | Good qualitative resistance |

These weight and cost estimates cover the simplified rectangular handle and exclude the drive, indicator, manufacturing, assembly, and finishing costs. The minimum-weight and minimum-cost candidates were identical because the material price per pound was held constant.

### 2.2. Reflection

#### 1. What other environmental, economic, safety, or aesthetic factors would you consider in a design that you were going to manufacture and sell?

I would consider material extraction, manufacturing energy consumption, waste, and the product's life cycle. Economic considerations would include machining time, tooling, labor, assembly, quality control, and market competitiveness. Safety considerations would include accidental overloading, drive wear, fatigue, stress concentrations, and calibration accuracy. Ergonomics, grip comfort, weight distribution, surface finish, and indicator readability would also influence the final design.

#### 2. What additional information, knowledge, and skills would you need to acquire to fully design, cost, and manufacture such a torque wrench?

Although I optimized geometry for a specific material, I did not perform a multi-material search. My selection of Aluminum 6061-T6 was based on engineering judgment. Given additional time, I would optimize material and geometry simultaneously to maximize the deflection-to-cost ratio while meeting safety requirements. I would also develop further knowledge of machining tolerances, tooling, production cost estimation, torque wrench calibration, industry standards, and experimental testing.

#### 3. Beyond Google searching and AI queries, and if your job depended on it, how would you acquire the requisite knowledge and skills, and where might you find the needed information?

I would consult experienced engineers, machinists, and manufacturers, as well as technical handbooks, peer-reviewed literature, industry standards, and supplier datasheets. Professional training in manufacturing and quality control would complement this knowledge. Prototype manufacturing and experimental testing would help validate the analytical and numerical predictions.

#### 4. Why is lifelong learning essential for engineers, and how do you envision approaching continuous learning throughout your career?

Engineering principles must be applied to evolving technologies, materials, manufacturing processes, and societal needs. This project demonstrated that classroom knowledge alone is not sufficient to develop a commercially viable product. Throughout my career, I intend to learn through technical literature, professional development, collaboration with experienced engineers, interdisciplinary research, and hands-on experimentation. I view my undergraduate education as the foundation of my engineering knowledge rather than its completion.

## Appendix: Parametric design comparison

The following supplementary results document the MATLAB search used to select the CAD geometry. The search bounds were L = 10–24 in (0.25-in steps), h = 0.375–1 in (0.005-in steps), and b = 0.25–1 in (0.005-in steps).

| Objective | L (in) | h (in) | b (in) | Deflection (in) | Weight (lb) | Cost (USD) |
|---|---:|---:|---:|---:|---:|---:|
| Maximum sensitivity | 24 | 0.435 | 0.990 | 1.7381 | 0.9974 | 1.2866 |
| Minimum weight/cost | 24 | 0.750 | 0.335 | 1.0022 | 0.5819 | 0.7506 |
| Maximum deflection/weight | 24 | 0.515 | 0.705 | 1.4709 | 0.8409 | 1.0847 |

| Parameter | Max. sensitivity | Min. weight/cost | Max. deflection/weight |
|---|---:|---:|---:|
| Nominal stress (ksi) | 19.217 | 19.104 | 19.253 |
| Stress intensity (ksi√in) | 8.1662 | 7.8465 | 8.0707 |
| Static safety factor (recalculated) | 2.113 | 2.125 | 2.109 |
| Fracture safety factor | 3.3430 | 3.4793 | 3.3826 |
| Fatigue safety factor | 1.5039 | 1.5127 | 1.5011 |
| Sensitivity (in/(in-lbf)) | 0.002897 | 0.001670 | 0.002451 |

The model uses I = bh³/12, σ = 6T/(bh²), δ = 4TL²/(Ebh³), and sensitivity = δ/T. For fracture, K = Yσ√(πa), where Y = 0.265(1 − α)⁴ + (0.857 + 0.265α)/(1 − α)³ᐟ² and α = a/h. The finite-width uniform-tension edge-crack expression is used as an approximation for nominal bending stress, not an exact bending solution. Weight is estimated as ρLbh. The search identifies the best candidates within the prescribed grid for a single material, not across all possible materials and shapes.
