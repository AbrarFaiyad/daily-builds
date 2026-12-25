# LumaCryst learning kit: rock-salt LiCl radial distribution function

## Executive summary

LumaCryst is a BSD-3-Clause Python package for building, visualizing and analyzing crystal and surface structures. It also provides analysis tools for molecular dynamics, including radial distribution functions and mean squared displacements. Its job is to make routine atomistic structure setup and analysis scriptable. This demo builds a rock-salt LiCl crystal, makes a 2×2×2 supercell, and computes the Li–Cl radial distribution function over 20 synthetic frames. The first peak falls at 2.575 Å, close to a/2 = 2.565 Å. It uses LumaCryst 0.1.0 from PyPI, so the 0.1.1 features in the item are not exercised. This is a structure-and-RDF walkthrough, not a molten-salt simulation.

## Run it

`pip install -r requirements.txt` then open `demo.ipynb`

Requires Python 3.12 or newer. The notebook runs on CPU in a few seconds. Outputs go to `output/`: `licl_gr.png` and `licl_gr.csv`.

## Notice

This kit is AI-generated, educational, and unreviewed. It is not a validated scientific result. Check the notebook's limitations section before relying on any number it prints.
