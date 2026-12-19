# BayBE 0.16.0 learning kit

BayBE is an open-source Python toolkit from the BayBE Team at Merck Group for Bayesian optimization of experiments. It proposes which experiments to run next, records their results, and updates its model, so each batch aims to reach a good result in fewer experiments. Release 0.16.0 adds lazy search-space construction, rank-weighted Gaussian-process ensembles for transfer learning, symmetry-aware surrogate models, and an LLM-based recommender. This demo runs a small synthetic two-variable design loop on a CPU, using a toy response rather than real chemistry, to show the recommend, measure, and update cycle. It makes no performance claims about the release.

## Run it

Run it: `pip install -r requirements.txt` then open `demo.ipynb`

Run the notebook from this folder so its relative paths (`output/`) resolve. The whole notebook runs on CPU in under a minute and writes `output/convergence.png` and `output/measurements.csv`.

## Notice

This kit is AI-generated, educational, and unreviewed. It is a small learning demo built on a synthetic toy objective. It is not a validated research workflow, and it makes no performance claims about BayBE.
