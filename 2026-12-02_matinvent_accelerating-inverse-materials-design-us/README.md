# MatInvent: Reinforcement Learning for Inverse Design of Doped MoS2

## Executive summary

MatInvent combines generative crystal diffusion models with reinforcement learning to discover materials that satisfy targeted properties. Rather than retraining a generator from scratch for every objective, it adjusts the reverse diffusion process using rewards assigned to generated candidates. This notebook demonstrates that principle through a miniature inverse-design problem: generating substitutional doping patterns on a simplified MoS2 lattice while targeting a specified dopant concentration and discouraging dopant clustering. A small PyTorch diffusion model is trained on synthetic configurations and then optimized using policy gradients with reference-policy regularization. Independent sampling compares the original and optimized generators. This is an educational implementation of MatInvent's core idea, not an execution of its production software or pretrained crystal models.

## Run it

Run it: `pip install -r requirements.txt` then open `demo.ipynb`.

**Notice:** This kit is AI-generated, educational, and unreviewed. It has not been execution-tested.

## Requirements

- Linux x86-64 with Python 3.12.
- NVIDIA GPU with a CUDA 12.8-compatible driver.
- PyTorch 2.8.0 from PyPI, whose Linux x86-64 wheel uses CUDA 12.8.
- A python3 Jupyter kernel.

For strict wheel-only installation:

    pip install --only-binary=:all: -r requirements.txt

For automated notebook execution from this folder:

    papermill demo.ipynb demo.ipynb -k python3

The small neural network is intended to run comfortably within 16 GB of GPU memory. Actual runtime and memory consumption must be confirmed during verification.

No external model checkpoints, datasets, source compilation or network access are needed during notebook execution.

## Learning objectives

- Understand forward and reverse discrete diffusion.
- Train a small probabilistic denoising network.
- Represent reverse diffusion as a stochastic policy.
- Implement reward-driven policy-gradient optimization.
- Regularize a generator against a pretrained reference.
- Evaluate reward, target satisfaction and configuration diversity.
- Relate the demonstration to inverse design of doped materials.

## Generated output

The notebook produces the following files during execution:

| File | Description |
|---|---|
| output/pretraining_history.csv | Denoising training losses |
| output/rl_history.csv | Reward, target satisfaction and KL divergence |
| output/evaluation_summary.csv | Exact uniform baseline and generator comparison |
| output/generated_configurations.csv | Candidate-level configurations and rewards |
| output/dopant_count_distribution.csv | Generated composition distributions |
| output/optimization_history.svg | Reinforcement-learning training curves |
| output/dopant_distribution.svg | Original and optimized composition distributions |
| output/generated_candidates.svg | Examples of sampled doping patterns |
| output/reference_policy_kl.svg | Departure from the reference generator |

All saved outputs are text-based CSV or SVG files. Figures are also displayed inline.

## Scope

This is an independent implementation of the core learning principle behind MatInvent. The upstream package and pretrained models are not installed or executed. The reward is synthetic and does not represent calculated formation energy, dielectric response, or experimental performance.

Upstream repository: https://github.com/schwallergroup/matinvent

Source paper: https://www.nature.com/articles/s42256-026-01334-5

Upstream license: MIT.
