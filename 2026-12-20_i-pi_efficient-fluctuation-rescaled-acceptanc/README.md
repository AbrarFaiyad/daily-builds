# i-PI learning kit: path-integral MD on a quantum harmonic oscillator

## Executive summary

i-PI is an open-source engine for path-integral molecular dynamics (PIMD) and related sampling. Nuclear dynamics run in an i-PI server, while a separate driver (a force engine) returns energies and forces over a socket, so any potential, including machine-learning interatomic potentials, can plug in. This notebook runs a tiny CPU case: a quantum harmonic oscillator with a known exact answer. It starts i-PI and its built-in harmonic driver, then checks that the position variance approaches the exact quantum value as the number of ring-polymer beads grows. The released package does not include the replica-exchange acceptance criterion from the source preprint, so that claim is not tested here.

## Run it

`pip install -r requirements.txt` then open `demo.ipynb`

(Run the install in a virtual environment. The notebook runs top to bottom on CPU in a few minutes.)

## Notice

This kit is AI-generated, educational, and unreviewed. Verify results before relying on them.
