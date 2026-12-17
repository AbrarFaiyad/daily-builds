# Symmetrix-XL v0.3.0: learning kit

## Executive summary

Symmetrix-XL (v0.3.0) is a Python frontend and native CPU/OpenMP backend for MACE-family equivariant interatomic potentials, exposed as an ASE calculator. It converts a MACE model into a compact Symmetrix JSON file and evaluates energies and forces with a specialised engine. This demo builds a small random-weight MACE model, converts it, and checks on a 64-atom LiCl rocksalt cell that Symmetrix-XL reproduces the reference MACE energies and forces. It then times warm evaluations on this CPU. The weights are random, so the demo tests agreement and speed, not physical accuracy.

## Run it

Run it: `pip install -r requirements.txt` then open `demo.ipynb`

The notebook runs on CPU only and takes under a minute once the packages are installed. Files: `demo.ipynb` (the walkthrough and results), `requirements.txt` (exact pins), `output/` (a force parity plot and a timing table), and `BUILD_LOG.md` (what was tried and fixed during the build).

## Notice

This kit is AI-generated, educational, and unreviewed. It is not a validated benchmark, and the numbers come from one build run with random model weights.
