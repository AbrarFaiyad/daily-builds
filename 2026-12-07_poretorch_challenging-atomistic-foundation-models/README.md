# Learning kit: PoreTorch geometric pore-size distributions

## Executive summary

PoreTorch computes geometric pore-size distributions (PSDs) from atomistic structures. At each grid point it finds the radius of the largest empty sphere, then bins the void volume by pore diameter, and it reports porosity. It runs on a GPU or the CPU and reads ASE `Atoms` or any structure file ASE can read. This demo builds a small seeded synthetic amorphous-carbon box in code, computes its covering-method PSD and porosity, checks grid-spacing sensitivity, and saves one plot and one CSV. The structure is random and unphysical in detail. The demo does not reproduce the paper's MACE-MH-1 benchmarks.

## Run it

Run it: `pip install -r requirements.txt` then open `demo.ipynb`

Use a fresh virtual environment with Python 3.12. The notebook runs on the CPU in about a minute. Re-run it with `papermill demo.ipynb demo.ipynb -k python3`.

PoreTorch is not published on PyPI, so `requirements.txt` installs it from a pinned git commit (`2ed8130`). This is the one requirement that does not use `name==x.y.z`.

## Notice

This kit is AI-generated, educational, and unreviewed. It is a learning example, not validated research software. The source paper is arXiv:2610.26701; the package is MIT-licensed (see the package repository).
