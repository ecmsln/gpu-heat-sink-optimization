
# Extended-Surface Cooling of a GPU
## Parametric Heat Sink Design & Thermal Optimization

![CAD](https://img.shields.io/badge/CAD-Autodesk%20Inventor-0696D7)
![CAE](https://img.shields.io/badge/CAE-ANSYS%20Discovery-FFB71B)
![Engineering](https://img.shields.io/badge/Engineering-Mechanical-34495E)
![Analysis](https://img.shields.io/badge/Analysis-Thermal%20%26%20CFD-00796B)
![Status](https://img.shields.io/badge/Status-Completed-success)
![Year](https://img.shields.io/badge/Year-2026-blue)

## 1. Project Overview

This project presents a comprehensive engineering investigation into the design and thermal performance of extended-surface heat sinks for GPU cooling applications.

The study combines parametric CAD modeling, analytical heat transfer calculations, Design of Experiments (DOE), material selection, numerical thermal simulations, and conjugate heat transfer (CHT) analysis.

The primary objective was to identify a thermally feasible heat sink configuration while balancing cooling performance, material consumption, weight, and estimated material cost.

The project was completed as part of the undergraduate Mechanical Engineering program at TOBB University of Economics and Technology.

---

## 2. Engineering Objectives

- Develop and evaluate multiple heat sink geometries.
- Investigate the influence of fin geometry, population, height, spacing, and arrangement.
- Compare alternative engineering materials.
- Maintain the maximum temperature below the prescribed thermal limit.
- Balance thermal performance against material consumption and weight.
- Evaluate the selected configuration under forced airflow.
- Investigate numerical resolution and fidelity sensitivity.
- Document the complete engineering workflow and simulation results.

---

## 3. Design Specifications

| Parameter | Value |
|---|---:|
| Base length | 120 mm |
| Base width | 100 mm |
| Base thickness | 5 mm |
| Applied heat flux | 1500 W/m² |
| Total heat input | 18 W |
| Ambient temperature | 25°C |
| Maximum allowable base temperature | 80°C |
| Stage 1 convection coefficient | 10 W/(m²·K) |
| Stage 2 inlet air velocity | 3 m/s |

---

## 4. Engineering Workflow

```mermaid
flowchart TD
    A[Engineering Problem Definition] --> B[Analytical Heat Transfer Calculations]
    B --> C[Parametric CAD Modeling]
    C --> D[Design of Experiments]
    D --> E[Stage 1 Thermal Simulations]
    E --> F[Material and Geometry Comparison]
    F --> G[Thermal and Mass Trade-Off]
    G --> H[Final D12 Design Selection]
    H --> I[Geometry Refinement and Fillets]
    I --> J[Stage 2 Conjugate Heat Transfer]
    J --> K[Numerical Fidelity Study]
    K --> L[Results and Engineering Evaluation]
```

---

## 5. Design of Experiments (DOE)

A systematic parametric investigation was conducted to evaluate the effects of geometric and material variations on thermal performance.

The investigated design families included:

| Design Family | Investigated Parameters |
|---|---|
| Unfinned reference | Baseline thermal performance |
| Square pin fins | Fin population and arrangement |
| Inline configurations | Geometric arrangement |
| Staggered configurations | Alternative fin arrangement |
| Tapered fins | Fin profile |
| Continuous plate fins | Fin population |
| Segmented plate fins | Geometry segmentation |
| Dense plate-fin configurations | D8, D12 and D16 |
| Spacing variations | Close, equal and wide spacing |
| Height variations | Fin height |
| Material variations | Aluminum, copper and brass |
| Final geometry refinement | Root and upper-edge fillets |

The repository includes the investigated design alternatives and associated simulation files, allowing the engineering decision-making process to be examined beyond the final selected configuration.

---

## 6. Stage 1 — Prescribed-Convection Thermal Analysis

Stage 1 consisted of steady-state thermal simulations using a prescribed convection coefficient.

The heat sink was modeled as a solid domain without an explicitly resolved surrounding fluid volume.

### Boundary Conditions

- Applied heat input: 18 W
- Uniform heat flux: 1500 W/m²
- Convection coefficient: 10 W/(m²·K)
- Ambient temperature: 25°C

### Selected Geometry Comparison

| Configuration | Maximum Temperature |
|---|---:|
| Unfinned reference | ~153.0°C |
| D8 | ~51.1°C |
| D12 | ~43.7°C |
| D16 | ~39.6°C |
| Final filleted D12 | ~43.3°C |

The results demonstrated the importance of extended surface area and conductive heat spreading.

Although increasing fin population generally improved thermal performance, the additional temperature reduction diminished as more material was introduced.

The D12 configuration was selected as a practical thermal–mass compromise rather than solely minimizing maximum temperature.

---

## 7. Material Selection

Three engineering materials were considered during the design investigation.

| Material | Thermal Conductivity | Density |
|---|---:|---:|
| Aluminum 6061-T6 | 167 W/(m·K) | 2713 kg/m³ |
| Copper C10100 | 391 W/(m·K) | 8940 kg/m³ |
| Brass | 120 W/(m·K) | 8440 kg/m³ |

Copper provided improved thermal conductivity but introduced substantial weight and material cost penalties.

Aluminum 6061-T6 was selected due to its favorable balance of thermal performance, density, and estimated material cost.

---

## 8. Final Heat Sink Design

The selected configuration consists of twelve continuous plate fins manufactured conceptually from Aluminum 6061-T6.

| Design Parameter | Specification |
|---|---:|
| Material | Aluminum 6061-T6 |
| Base dimensions | 120 × 100 × 5 mm |
| Number of fins | 12 |
| Fin height | 30 mm |
| Fin thickness | 1 mm |
| Fin root fillet | R1 mm |
| Upper-edge fillet | R0.5 mm |

The final geometry was retained for the subsequent forced-air evaluation.

---

## 9. Stage 2 — Conjugate Heat Transfer Analysis

Stage 2 introduced an explicitly modeled air domain to investigate the thermal performance of the selected D12 configuration under forced convection.

Unlike Stage 1, the thermal interaction between the solid heat sink and surrounding airflow was resolved through a coupled solid–fluid model.

### Operating Conditions

- Cooling fluid: Air
- Inlet velocity: 3 m/s
- Inlet temperature: 25°C
- Applied heat input: 18 W
- Outlet condition: Pressure outlet

### Investigated Outputs

- Solid temperature distribution
- Air temperature distribution
- Velocity distribution
- Total pressure distribution
- Thermal resistance
- Numerical fidelity sensitivity

---

## 10. Final Numerical Results

| Performance Indicator | Stage 1 | Stage 2 |
|---|---:|---:|
| Heat input | 18 W | 18 W |
| Reference temperature | 25°C | 25°C |
| Maximum reported temperature | 43.3°C | 31.1°C |
| Nominal thermal resistance | 1.02 K/W | 0.34 K/W |
| Inlet air velocity | N/A | 3.0 m/s |
| Maximum computed air velocity | N/A | 5.49 m/s |

### Key Findings

- The selected Stage 1 configuration satisfied the prescribed 80°C thermal limit with substantial margin.
- Introducing forced airflow reduced the predicted maximum temperature by approximately 12.2°C.
- The nominal thermal resistance decreased by approximately 66.7%.
- Aluminum 6061-T6 provided a favorable thermal–mass–cost compromise among the investigated candidates.

These results represent numerical predictions under the specified modeling assumptions and boundary conditions.

---

## 11. Numerical Fidelity and Verification

Numerical sensitivity was investigated through multiple resolution and local fidelity settings.

### Stage 1

Resolution sensitivity was examined using a representative square-pin inline configuration.

### Stage 2

The selected D12 configuration was investigated at multiple fidelity settings, including a highest feasible local fidelity of 0.3 mm.

A representative tetrahedral mesh was also generated in Autodesk Inventor for visualization purposes:

- Nodes: approximately 180,534
- Elements: approximately 105,134

The Inventor mesh was generated for illustrative purposes and was not used as the computational mesh for the ANSYS Discovery simulations.

---

## 12. Limitations and Future Work

The numerical results should be interpreted within the limitations of the adopted simulation methodology.

- Full numerical grid independence was not established.
- Stage 2 results remained sensitive to fidelity settings.
- Refined inlet-to-outlet pressure drop was not verified.
- A complete CHT energy balance was not documented.
- Stage 1 used prescribed convection and therefore did not explicitly resolve flow interactions between fins.
- Experimental validation was outside the scope of this study.

Future work could include systematic mesh refinement, experimental thermal validation, refined pressure-loss analysis, and multi-objective thermal–hydraulic optimization.

---

## 13. Repository Structure

```text
GPU-Heat-Sink-Optimization/
│
├── 01_Project_Documentation/
├── 02_CAD_Models/
├── 03_Engineering_Calculations/
├── 04_ANSYS_Stage1/
├── 05_ANSYS_Stage2/
├── 06_Mesh_and_Fidelity_Study/
├── 07_Result_Images/
├── 08_Results_and_Comparisons/
│
└── README.md
```

| Directory | Description |
|---|---|
| Project Documentation | Final technical report and presentation |
| CAD Models | Parametric geometries and design alternatives |
| Engineering Calculations | Analytical calculations and design parameters |
| ANSYS Stage 1 | Prescribed-convection simulations and DOE studies |
| ANSYS Stage 2 | Forced-air CHT simulations |
| Mesh and Fidelity Study | Numerical sensitivity and mesh visualization |
| Result Images | Thermal and fluid-flow visualizations |
| Results and Comparisons | Engineering comparison tables and graphs |

---

## 14. Software & Engineering Tools

- Autodesk Inventor
- ANSYS Discovery Enterprise 2026 R1
- Microsoft Excel
- Microsoft Word
- Microsoft PowerPoint

### Engineering Competencies

- Mechanical Design
- Parametric CAD Modeling
- Design of Experiments (DOE)
- Heat Transfer
- Thermal Engineering
- Computational Fluid Dynamics (CFD)
- Conjugate Heat Transfer (CHT)
- Fin Efficiency and Effectiveness
- Material Selection
- Engineering Design Optimization
- Numerical Sensitivity Analysis
- Technical Documentation

---

## 15. Project Documentation

Detailed engineering methodology, theoretical background, numerical results, references, and technical discussion are provided in the project documentation directory.

- [Final Technical Report](01_Project_Documentation/Final_Technical_Report.pdf)
- [Project Presentation](01_Project_Documentation/Final_Presentation.pdf)

---

## 16. Author

**İdil Ecem Aslan**

Mechanical Engineering

TOBB University of Economics and Technology

Engineering Group: Prandtl

Academic Term: Fall 2026

---

*This repository documents an academic engineering design and numerical simulation project. The results are intended for educational and engineering portfolio purposes and do not constitute experimentally validated product performance.*
