# PIMD 2.8.0: learning kit (ring-polymer path-integral MD)

PIMD (Japan Atomic Energy Agency, version 2.8.0 as listed on the package page) runs path-integral molecular dynamics. It treats atomic nuclei as ring polymers, so nuclear quantum effects such as zero-point motion appear in finite-temperature simulations. It supports classical and nuclear-quantum methods and external potentials, including MBX many-body potentials. This demo does not run PIMD. It implements the same ring-polymer idea in plain NumPy for a 1D quantum harmonic oscillator with a Langevin thermostat. It checks the bead-averaged <x²> against the exact result over several temperatures and shows how the error falls as the number of beads grows.

Run it: `pip install -r requirements.txt` then open `demo.ipynb`

The notebook runs on CPU in about 3 minutes. Command-line run from this folder: `papermill demo.ipynb demo.ipynb -k python3`.

## Notice

This kit is AI-generated, educational, and unreviewed. It is a toy re-implementation of the ring-polymer idea in NumPy, not PIMD itself. Check the results before relying on them.
