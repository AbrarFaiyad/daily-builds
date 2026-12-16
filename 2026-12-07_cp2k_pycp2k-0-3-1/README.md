# Learning pycp2k 0.3.1: Force Providers for Molecular Dynamics

## Executive summary

pycp2k 0.3.1 provides a Python interface to the CP2K electronic structure and molecular dynamics package. Its new i-PI force client separates trajectory propagation from electronic energy and force evaluation. This notebook demonstrates genuine pycp2k input generation and explores that separation using a small sodium-chloride pair, an illustrative system relevant to molten-salt research. An analytical potential replaces the unavailable native CP2K library, allowing CPU-only execution with Python wheels. The demonstration checks force consistency, integrates a trajectory, compares timestep-dependent energy conservation, and exports training-label-style data. It does not perform DFT or execute the actual i-PI socket client.

## Installation

Run it: `pip install -r requirements.txt` then open `demo.ipynb`

For wheel-only installation with Python 3.12:

`python -m pip install --only-binary=:all: -r requirements.txt`

## Notice

This kit is AI-generated, educational, and unreviewed. The analytical potential is illustrative and is not validated for molten-salt research.
