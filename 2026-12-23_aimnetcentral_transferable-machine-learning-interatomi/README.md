# Learning kit: AIMNet2 (aimnetcentral) with a tiny Cl–Cl demo

AIMNet2 is the neural-network potential family in the `aimnet` package (MIT). It maps atomic positions and element types to a total energy, and forces come from automatic differentiation of that energy. The source paper uses this family for a Pd catalysis potential, but that pretrained model is not downloaded here. This demo builds a deliberately tiny AIMNet2 with the package's own classes, trains it on energies and forces from a synthetic Cl–Cl Morse curve, evaluates it on held-out distances with `AIMNet2Calculator`, and recovers the bond minimum. It runs on a CPU in under a minute and saves one plot and one CSV.

Run it: `pip install -r requirements.txt` then open `demo.ipynb`

> **Notice:** This kit is AI-generated, educational, and unreviewed. It was built and run on CPU only, and it uses synthetic data. It is not a validated model or a result about the source paper.
