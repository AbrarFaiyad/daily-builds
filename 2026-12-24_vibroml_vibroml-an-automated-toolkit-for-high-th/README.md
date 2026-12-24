# VibroML learning kit

## Executive summary

VibroML (arXiv:2604.27685, MIT license) is a Python toolkit that checks whether a crystal is dynamically stable. It computes vibrational frequencies with a machine-learned interatomic potential, flags imaginary ("soft") modes, and displaces the structure along unstable modes to find lower-energy, stable arrangements. The paper reports a median convex-hull distance drop from 180 to 89 meV/atom over searches of unstable Alexandria entries. This demo runs the same logic on a small bcc Cu cell with ASE's built-in EMT potential on CPU. It relaxes the cell, finds an imaginary Γ-point mode after a strong expansion, follows that mode, re-relaxes, and shows the energy drop and the cleared mode.

## Run it

Run it: `pip install -r requirements.txt` then open `demo.ipynb`

The notebook runs on CPU in a few seconds and uses only the pinned packages in `requirements.txt`. Its figure and CSV are written to `output/`.

## Notice

This kit is AI-generated, educational, and unreviewed. It is not a validated study of VibroML or of any material. Check the source paper and the package documentation before relying on any result.
