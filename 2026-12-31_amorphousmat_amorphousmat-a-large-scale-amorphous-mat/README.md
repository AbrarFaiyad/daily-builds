# ALIGNN learning kit: LiCl graphs and one untrained forward pass

## Executive summary

ALIGNN (the `alignn` package) is a graph neural network for atomic structures. It turns a crystal into an atom graph plus a line graph of bonds, so the model sees bond lengths and bond angles. The package includes force-field and inverse-design (generator) variants. The source preprint, AmorphousMat, reports 202,741 melt-quenched amorphous structures and uses ALIGNN to predict glass densities and to generate structures from composition. This demo covers the input side of that workflow on LiCl: it builds rock-salt crystals at three volumes plus one rattled copy, converts them to ALIGNN graphs, runs one untrained forward pass, and checks density units. It does not test the paper's accuracy claims.

Run it: `pip install -r requirements.txt` then open `demo.ipynb`

> **Notice:** This kit is AI-generated, educational, and unreviewed. It is a learning aid, not a validated result. The demo's numbers come from an untrained network and a unit check, and do not test the paper's claims.
