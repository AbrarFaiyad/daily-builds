# SKMD learning kit: Stein-repulsion active learning on the Müller–Brown potential

## Executive summary

SKMD (Stein Kernelized Molecular Dynamics) is an active-learning method for interatomic potentials. Its sampler adds a Stein-kernel term that pulls walkers toward high-probability regions and repels them from configurations already labeled. The paper reports more accurate potentials in fewer iterations than the tested baselines at the same labeling budget. The skmd-examples repository holds the experiments; skmd-lammps provides `fix skmd` for LAMMPS. This CPU-only demo re-implements the core idea in numpy on the 2D Müller–Brown potential. It compares plain Langevin sampling with a Stein-biased sampler at equal budget and tracks surrogate test error. It is a toy study, not a reproduction of the paper.

## Run it

Run it: `pip install -r requirements.txt` then open `demo.ipynb`

Use Python 3.12 or newer, in a fresh virtual environment. The notebook runs top to bottom on CPU in a few seconds.

## Notice

This kit is AI-generated, educational, and unreviewed. It is a learning aid, not a reproduction of the paper's results, and its numbers come from one seed on a toy potential. Check anything important against the source paper and repositories before relying on it.
