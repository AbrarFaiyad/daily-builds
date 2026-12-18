# FlashCart learning kit

## Executive summary

FlashCart (v0.1.0, Apache-2.0) is an open-source package for equivariant machine-learning interatomic potentials. It evaluates Cartesian tensor products with generated kernels, aiming for fast energy and force predictions. The paper's authors report that a 5.6-million-parameter model beats a 189-million-parameter transformer on SPICE-MACE-OFF while running about 10× faster. This demo trains a tiny FlashCart model on 40 synthetic LiCl-like configurations labelled by an analytic Morse potential, not DFT. It then reports held-out errors, runs a short molecular-dynamics trajectory with ASE, and computes the Li–Cl radial distribution function. It runs on a CPU in a few minutes. It does not test molten-salt accuracy.

**Run it:** `pip install -r requirements.txt` then open `demo.ipynb`

> **Notice:** This kit is AI-generated, educational, and unreviewed. It is not a validated scientific result, and it has not been checked by the package authors or by a domain expert.
