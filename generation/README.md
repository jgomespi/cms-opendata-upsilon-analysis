# Event generation

This directory contains the Pythia8-based event-generation code used to estimate the Υ(1S) → μ⁺μ⁻ acceptance.

## Files

- `gen.C`: Pythia8 generation and acceptance histograms.
- `run_generation.sh`: compilation script.

## Run

    cd generation
    source run_generation.sh
    ./gen

Requirements: ROOT and Pythia8 must be installed and properly configured.
