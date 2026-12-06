---
title: "Membrane & Interface Characterization Workbench (Porometer 3G × FAMAS × LEP)"
titleId: "Workbench Karakterisasi Membran & Antarmuka (Porometer 3G × FAMAS × LEP)"
order: 4
status: "completed"
summary: "Offline-first scientific web suite and AI agent skills unifying Quantachrome Porometer 3G capillary flow porometry, Kyowa FAMAS contact angle / surface free energy analysis, and Franken Liquid Entry Pressure (LEP) tri-correlation."
problem: "Membrane characterization workflows (pore size distribution, surface wettability/SFE, and liquid entry pressure) are typically fragmented across legacy Windows instrument software, manual spreadsheets, and disconnected equations, making cross-instrument validation and error diagnosis slow."
methods: "Built a zero-dependency client-side workbench (HTML/CSS/JS + SVG) and three modular Python/Markdown AI skills implementing the Washburn equation with LOWESS smoothing and 2nd-derivative bubble point detection, six FAMAS SFE models (OWRK, Owens–Wendt, Wu, Kitazaki–Hata, Acid–Base, Zisman) with standardized determinant (det') and non-negative least squares optimization, and Franken LEP tri-correlation with IAPWS water thermal derating."
results: "Delivers 5 integrated modules: (1) Porometer 3G curve analyzer with Section H.2 diagnostics, (2) FAMAS SFE & wetting studio with direct (γ, θ) bridge to Washburn pore sizing, (3) LEP parity, iso-LEP design map, and Pearson correlation matrix, (4) Pre-Run SOP & hardware setup wizard, and (5) real-time CFP and LEP breakthrough simulators."
limitations: "Client-side calculations assume cylindrical throat geometry (Washburn) and uniform pore-wall chemistry (Franken B factor); experimental validation on specific membrane batches remains required before publishing."
nextSteps: "Add native binary parser support for 3GWin (*.por, *.prm) and FAMAS raw export files from lab instruments."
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
