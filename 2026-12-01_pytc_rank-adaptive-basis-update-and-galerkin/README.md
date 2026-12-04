# PyTC learning kit: rank-adaptive low-rank CCSD (BUG solvers)

## Executive summary

PyTC (PyPI `pytc-qc`, imported as `pytc`, MIT license) is a Python toolkit for transcorrelated and adaptive low-rank electronic-structure methods, built on PySCF and JAX. Its basis-update and Galerkin (BUG) solvers keep the coupled-cluster doubles amplitudes in a low-rank pair basis and set the rank with a truncation threshold. The problem they target is the storage cost of correlated calculations, which limits how much high-quality reference data can be generated for training and testing interatomic potentials. This demo runs a small density-fitted water dimer on a CPU. It compares BUG-CCSD with PySCF DF-CCSD at two thresholds, and it truncates the exact PySCF amplitudes with an SVD to show how rank trades against energy error.

Run it: `pip install -r requirements.txt` then open `demo.ipynb`

> **Notice:** This kit is AI-generated, educational, and unreviewed. It was built to be
> run and learned from, not as a validated scientific result. Check the numbers yourself
> before relying on them.
