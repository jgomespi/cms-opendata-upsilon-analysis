# CMS Open Data Upsilon(1S) Dimuon Analysis

Educational high-energy physics analysis of the Υ(1S) → μ⁺μ⁻ resonance using CMS Open Data.

This project was developed as part of the final work for the graduate course "Técnicas de Análise de Dados para Física de Altas Energias", at Universidade do Estado do Rio de Janeiro (UERJ).

The analysis uses public CMS Open Data from proton-proton collisions collected during Run I at √s = 7 TeV. The workflow includes dimuon invariant-mass reconstruction, signal extraction with ROOT/RooFit, acceptance estimation with Pythia8, muon reconstruction-efficiency studies using the Tag-and-Probe method, and Bayesian/frequentist upper-limit calculations with RooStats.

## Repository structure

    generation/
      gen.C                  # Pythia8 bottomonium generation for acceptance studies
      run_generation.sh      # compilation script

    analysis/
      make_mass_tree.C                # produces the ROOT tree used in the statistical analysis
      fit_gaussian_chebychev.C        # signal-plus-background fit with Gaussian signal model
      fit_breitwigner_chebychev.C     # alternative fit model for systematic checks
      upsilon_roostats_limits.ipynb   # RooStats-based upper-limit study

    docs/
      README.md

    results/
      figures/

## Physics workflow

1. Generate Υ(1S) → μ⁺μ⁻ events with Pythia8.
2. Estimate the detector acceptance for muons with pT > 3.5 GeV and |η| < 2.1.
3. Reconstruct the dimuon invariant-mass spectrum from CMS Open Data.
4. Fit the Υ(1S) mass peak using signal-plus-background models.
5. Compare alternative fit models to estimate systematic effects.
6. Compute Bayesian and frequentist upper limits using RooStats.

## Technical stack

- C++
- ROOT
- RooFit
- RooStats
- Pythia8
- Jupyter Notebook
- CMS Open Data

## Scope

This is an educational project based on public CMS Open Data. It is preserved as a portfolio example of scientific computing, particle-physics data analysis, Monte Carlo generation, statistical modeling, and reproducible project organization.

This is not an official CMS result.

## Data policy

No private CMS data, CMS-internal documentation, collaboration-restricted material, private calibration payloads, or unpublished CMS analysis content are included in this repository.

Large ROOT outputs and generated binaries are intentionally not versioned.
