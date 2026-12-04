# Geodite learning kit: equivariant interatomic potentials without tensor products

Geodite (IBM Research, arXiv:2601.15492, JCTC) is an equivariant machine-learning interatomic potential (MLIP) trained on Materials Project trajectories. It predicts energies and forces from atomic positions, and it replaces costly Clebsch–Gordan tensor products with cheaper geometric operations. The authors report accuracy competitive with similar models and 3–5 times faster runs. This demo does not run Geodite, because its documented example needs CUDA and a checkpoint download. On CPU it teaches the interface and the physical checks an MLIP must pass, using an 8-atom Lennard-Jones cluster from ASE: energies and forces, a finite-difference force check, rotation invariance and equivariance, and NVE energy conservation.

Run it: `pip install -r requirements.txt` then open `demo.ipynb`

> **Notice:** This kit is AI-generated, educational, and unreviewed. Check the results and the source paper before you rely on any of it.
