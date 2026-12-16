# Decoupled GNN Transfer Learning: Extrapolation in Doped MoS2

## Executive summary

Decoupled GNN transfer learning separates materials representation learning from downstream property regression. Sugiura and Mizoguchi combine frozen pretrained graph-network embeddings with ridge or support-vector regression to improve extrapolation beyond training distributions. This CPU-only demonstration recreates the central regression workflow using synthetic MoS2 local environments, a small pretrained neural graph encoder, and a frozen-feature ridge model. We compare against direct descriptor regression and a target-only neural network on independent interpolation and extrapolation tests. All data are generated locally. The demonstration illustrates transfer learning and distribution-shift evaluation; it does not reproduce the published benchmarks, use the original pretrained networks, or establish interatomic-potential accuracy.

## Run it

Run it: `pip install -r requirements.txt` then open `demo.ipynb`

This kit is AI-generated, educational, and unreviewed.

## Environment

- Python 3.12.
- Linux-compatible binary wheels.
- CPU only.
- No CUDA, compiler, external dataset or checkpoint downloads.

To enforce wheel-only installation:

    pip install --only-binary=:all: -r requirements.txt

To execute the notebook noninteractively:

    papermill demo.ipynb demo.ipynb -k python3

Run these commands from the learning-kit directory.

## Learning objectives

- Understand graph-based representation learning.
- Construct permutation-invariant local atomic descriptors.
- Pretrain a lightweight neural graph encoder on auxiliary properties.
- Freeze embeddings and train a downstream ridge regressor.
- Compare transfer learning against descriptor regression and target-only neural prediction.
- Avoid preprocessing and test-set leakage.
- Evaluate interpolation, extrapolation and chemistry-specific errors.
- Identify limitations when adapting property prediction to interatomic potentials.

## Generated outputs

Notebook execution creates:

| File | Contents |
|---|---|
| `output/metrics.csv` | MAE, RMSE and bias for each model and test split |
| `output/predictions.csv` | Individual reference and predicted synthetic energies |
| `output/comparison.csv` | Interpolation and extrapolation RMSE and their ratio |
| `output/chemistry_metrics.csv` | Errors separated by Mo-centered and W-centered environments |

All outputs are text CSV files generated from actual notebook computations. No numerical results are supplied before execution.

## Original research

Tasuku Sugiura and Teruyasu Mizoguchi, "Achieving Robust Extrapolation in Materials Property Prediction via Decoupled Transfer Learning," PRX Intelligence 1, 023019 (2026).

- Paper: https://doi.org/10.1103/pbrg-x848
- Preprint: https://arxiv.org/abs/2602.18054
- Repository: https://github.com/nmdl-mizo/decoupled-gnn-transfer-learning
- Package license: MIT

The original repository includes pretrained embeddings and downstream regression scripts. This kit implements a lightweight analogue of the frozen-embedding regression workflow rather than installing or executing the original research repository.

## Verification status

The notebook was prepared without code execution. Installation, runtime, convergence and numerical results remain subject to independent verification. No benchmark outcome is assumed or claimed.
