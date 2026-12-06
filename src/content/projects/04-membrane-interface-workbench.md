---
title: "Membrane & Interface Characterization Workbench (WCA × LEP × CFP)"
titleId: "Workbench Karakterisasi Membran & Antarmuka (WCA × LEP × CFP)"
order: 4
status: "completed"
summary: "Offline-first scientific web suite and modular AI agent skills unifying Water Contact Angle / Surface Free Energy (WCA & SFE), Liquid Entry Pressure (LEP), Capillary Flow Porometry (CFP), and tri-instrument correlation in a single sequential workflow."
problem: "Membrane characterization workflows—surface wettability/SFE, wetting resistance (LEP), and pore size distribution (CFP)—are typically fragmented across proprietary instrument software and manual spreadsheets, making sequential run planning (SFE → LEP → CFP) and cross-instrument validation slow."
methods: "Built a zero-dependency client-side workbench (HTML/CSS/JS + SVG) and four brand-neutral Python/Markdown AI skills (contact-angle-sfe, liquid-entry-pressure, capillary-flow-porometry, membrane-tri-correlation). Implemented six SFE models with Monte Carlo ± SD uncertainty propagation and standardized determinant (det') conditioning checks, replicate first-droplet LEP analysis with IAPWS thermal derating and reverse CFP pore-window estimation, Washburn CFP analysis with LOWESS smoothing, 2nd-derivative bubble point detection, multi-sample overlay (up to 5 curves), localStorage cohort persistence, and SVG + 300 DPI PNG export."
results: "Delivers five sequential modules: (1) 01 WCA & SFE studio feeding θ ± SD and SFE into Stage 2, (2) 02 LEP analyzer with replicate CV% and reverse d_max search-window estimation for Stage 3, (3) 03 Porometry (CFP) multi-sample overlay and curve diagnostics, (4) 04 Correlation workspace with Franken parity fit, iso-LEP wetting safety contours, and Pearson heatmap, and (5) 05 Lab Tools (setup advisor, three physics simulators, troubleshooting finder, and operator quiz), with hardware-specific notes kept modularly separated."
limitations: "Client-side models assume cylindrical pore throats (Washburn) and uniform pore-wall chemistry (Franken B factor); batch-specific experimental calibration remains necessary prior to publication."
nextSteps: "Add native raw-file parsers for instrument export formats alongside customizable polymer/solvent preset libraries."
links:
  - label: "Open Live Workbench"
    url: "https://muhammadasipi.github.io/membrane-workbench/"
  - label: "GitHub Repository"
    url: "https://github.com/muhammadasipi/membrane-workbench"
---

## Live Interactive Tool & Resources

- **Live Web App:** [https://muhammadasipi.github.io/membrane-workbench/](https://muhammadasipi.github.io/membrane-workbench/)
- **Source Code & Agent Skills:** [github.com/muhammadasipi/membrane-workbench](https://github.com/muhammadasipi/membrane-workbench)

### Key Modules
1. **Porometer 3G Analyzer:** Upload CSV/TXT wet & dry flow curves or explore built-in reference membranes (1.0 µm reference, Li-ion separator, Tech Note 49 hollow fiber, bimodal filter) to compute Bubble Point ($d_{\max}$), Mean Flow Pore (MFP), Minimum Pore (98%), Darcy permeability, and automated Section H.2 curve diagnostics.
2. **FAMAS SFE & Wetting Studio:** Calculate Solid Surface Free Energy ($\gamma_S$) across OWRK, Owens–Wendt, Wu, Kitazaki–Hata, Acid–Base (vOCG), and Zisman models with `det'` conditioning checks and Sliding Method Type-B adhesive energy, then pass $(\gamma_L, \theta)$ directly to Porometer 3G.
3. **LEP & Tri-Correlation Engine:** Fit the Franken geometric pore factor $B$ across multi-sample cohorts, inspect the $d_{\max} \times \theta$ iso-LEP wetting safety map, evaluate permeability–LEP trade-offs, and simulate water thermal derating ($20\text{–}90\,^\circ\text{C}$).
4. **Live Simulators & SOP Wizard:** Interactive Capillary Flow Porometry pressure-sweep simulator, Liquid Entry Pressure (LEP) breakthrough simulator, Wenzel roughness/sliding tilt simulator, and ISO 19403 / Porometer 3G setup checklists.
