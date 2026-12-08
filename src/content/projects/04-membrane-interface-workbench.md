---
title: "Membrane Distillation Characterisation and Performance Virtual Workbench"
titleId: "Workbench Virtual Karakterisasi dan Kinerja Distilasi Membran"
order: 4
status: "completed"
summary: "Offline-first scientific web suite and modular AI agent skills unifying Water Contact Angle / Surface Free Energy (WCA & SFE), Liquid Entry Pressure (LEP), Capillary Flow Porometry (CFP), tri-instrument correlation, and interactive 3D MD simulations (WGMD, AGMD, and Photothermal MD) in a single sequential workflow."
problem: "Membrane characterization workflows—surface wettability/SFE, wetting resistance (LEP), and pore size distribution (CFP)—are typically fragmented across proprietary instrument software and manual spreadsheets, making sequential run planning (SFE → LEP → CFP) and cross-instrument validation slow."
methods: "Built a zero-dependency client-side workbench (HTML/CSS/JS + SVG) and four brand-neutral Python/Markdown AI skills (contact-angle-sfe, liquid-entry-pressure, capillary-flow-porometry, membrane-tri-correlation). Implemented six SFE models with Monte Carlo ± SD uncertainty propagation and standardized determinant (det') conditioning checks, replicate first-droplet LEP analysis with IAPWS thermal derating and reverse CFP pore-window estimation, Washburn CFP analysis with LOWESS smoothing, 2nd-derivative bubble point detection, multi-sample overlay (up to 5 curves), localStorage cohort persistence, and SVG + 300 DPI PNG export."
results: "Delivers five sequential modules: (1) 01 WCA & SFE studio feeding θ ± SD and SFE into Stage 2, (2) 02 LEP analyzer with replicate CV% and reverse d_max search-window estimation for Stage 3, (3) 03 Porometry (CFP) multi-sample overlay and curve diagnostics, (4) 04 Correlation workspace with Franken parity fit, iso-LEP wetting safety contours, and Pearson heatmap, and (5) 05 Lab Tools (setup advisor, physics simulators, interactive 3D WGMD/AGMD/Photothermal MD bench rigs with flow and dual feed/coolant pressure meters, troubleshooting finder, and operator quiz), with hardware-specific notes kept modularly separated."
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
1. **01 WCA & SFE:** Compute Water Contact Angle ($\theta \pm \text{SD}$) and Surface Free Energy ($\gamma_S = \gamma^d + \gamma^p$, $\gamma^+/\gamma^-$) across six thermodynamic models (OWRK, Owens–Wendt, Wu, Kitazaki–Hata, Acid–Base vOCG, Zisman) with Monte Carlo $\pm\text{SD}$ uncertainty propagation and `det'` conditioning checks, then pass $\theta \pm \text{SD}$ and SFE to Stage 2.
2. **02 LEP:** Analyze replicate first-droplet pressure readings (and optional pressure-vs-flux CSV logs) for Mean $\pm$ SD LEP, CV%, wetting safety factor, IAPWS water thermal derating ($20\text{–}90\,^\circ\text{C}$), and reverse-estimate the conservative CFP pore-size search window ($d_{\max,\text{est}}$).
3. **03 Porometry (CFP):** Compute Bubble Point ($d_{\max}$), Mean Flow Pore (MFP), 98% Minimum Pore, Hagen–Poiseuille number distribution, and Darcy permeability with LOWESS smoothing, 2nd-derivative bubble point detection, multi-sample overlay (up to 5 curves), curve diagnostics, and SVG + 300 DPI PNG export.
4. **04 Correlation (`WCA × LEP × CFP`):** Unify all three measurements in a persistent `localStorage` cohort workspace with Franken parity fitting ($\text{LEP} = -4 B \gamma_L \cos\theta / d_{\max}$), iso-LEP wetting safety contours, $6 \times 6$ Pearson correlation heatmap, and permeability–LEP trade-off analysis.
5. **05 Lab Tools & 3D MD Cutaways:** Interactive pre-run Setup Advisor, three live physics simulators (Wenzel/Cassie & sliding tilt, LEP breakthrough, CFP sweep), interactive 3D Water Gap (WGMD), Air Gap (AGMD), and Photothermal (PMD) benchtop rigs with adjustable flow meters, dual feed/coolant pressure gauges, and live TDS/weight DAQ, plus a troubleshooting finder and operator quiz.
