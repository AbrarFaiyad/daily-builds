# MatCalc learning kit: calculator-independent equation of state for fcc Pt

## Executive summary

MatCalc is a BSD-3-Clause Python package that runs materials property workflows, such as equation-of-state fits, on top of any ASE calculator, so one workflow can compare interatomic potentials. Its preprint (Liu et al., arXiv:2611.40407) adds MatCalc-Bench, which compares 10 foundation potentials across 17 properties. This demo builds bulk fcc Pt, runs the same MatCalc `EOSCalc` workflow with two cheap ASE calculators (EMT and Lennard-Jones), and compares their fitted lattice constants and bulk moduli. It demonstrates the workflow only; it does not validate any potential for Pt, electrolyte interfaces, molten salts, or MoS2.

Run it: `pip install -r requirements.txt` then open `demo.ipynb`

This kit is AI-generated, educational, and unreviewed.
