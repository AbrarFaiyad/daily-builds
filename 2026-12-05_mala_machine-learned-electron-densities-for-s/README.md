# MALA: Learning Local Electronic Structure from Atomic Environments

## Executive summary

Materials Learning Algorithms (MALA) learns electronic structure from atomic environments, allowing researchers to predict quantities such as the local density of states (LDOS). This CPU-only study uses MALA's native Python bispectrum descriptors and neural network to investigate 24 displaced aluminum crystal configurations relevant to electrode modeling. A configuration-level training split tests generalization to unseen atomic structures. An explicitly defined analytic LDOS model replaces Quantum ESPRESSO reference calculations. The study compares predicted and reference spectra, spatially resolved errors, and integrated spectral weights. The package installed and ran in the builder image, taking 4.1 seconds on one CPU for these 24 configurations. This demonstrates the descriptor-to-LDOS workflow, not first-principles accuracy or accelerated self-consistent field convergence.

## Run it

Run it: `pip install -r requirements.txt` then open `demo.ipynb`.

Use Linux x86_64, Python 3.12, and the python3 notebook kernel. The study uses CPU-only PyTorch and does not require external data.

**Notice:** This kit is AI-generated, educational, and unreviewed. Dependencies were installed and the notebook was executed only in the builder's Linux image.

## Study design

| Property | Setting |
|---|---|
| Material | FCC aluminum |
| Configurations | 24 |
| Atoms per configuration | 4 |
| Training configurations | 18 |
| Held-out configurations | 6 |
| Spatial grid | 4 x 4 x 4 |
| Spatial points per configuration | 64 |
| Total spatial points | 1,536 |
| Energy grid | 49 points from -6 to 6 eV |
| Intended descriptor | MALA native Python bispectrum |
| Bispectrum angular parameter | twojmax = 2 |
| Descriptor cutoff | 3.4 angstrom |
| Intended network | mala.Network |
| Hidden layers | 48, 48 |
| Training epochs | 120 |
| Optimizer | Adam |
| Reference | Explicit analytic LDOS model |
| Derived quantity | Integrated occupied spectral weight |
| Hardware | CPU only |

## Learning objectives

- Generate periodic atomic configurations using ASE.
- Calculate MALA bispectrum descriptors directly from atomic structures.
- Understand the relationship between spatial grids, descriptors, and electronic structure targets.
- Train MALA's actual feed-forward neural network using its public network interface.
- Prevent data leakage using configuration-level dataset splits and training-only normalization.
- Compare predicted spectra against reference spectra and a simple baseline.
- Evaluate spatially resolved errors and integrated spectral quantities.
- Recognize what additional components are required for realistic electronic structure calculations.

## Generated outputs

The notebook creates these files during execution. Their existence and contents are not asserted before execution.

| File | Contents |
|---|---|
| `output/configuration_results.csv` | Results and failure information for all 24 configurations |
| `output/heldout_grid_errors.csv` | Spatially resolved held-out LDOS and occupied-weight errors |
| `output/training_history.csv` | Training loss for every completed epoch |
| `output/network_events.csv` | Network failures and replacement events, when applicable |
| `output/training_history.png` | Training convergence |
| `output/configuration_errors.png` | Errors across training and held-out configurations |
| `output/heldout_spectrum.png` | Predicted and reference spectrum at a held-out spatial point |
| `output/occupied_weight_parity.png` | Predicted versus reference integrated spectral weights |
| `output/spatial_error_slice.png` | Spatial distribution of prediction errors |

Plots requiring successful predictions are generated only when the necessary results exist.

Failed configurations remain in the configuration-level CSV. Missing errors are left blank rather than recorded as zero.

## Limitations

Quantum ESPRESSO cannot run in the builder image. The reference spectra therefore come from an analytic model of local atomic environments, not DFT.

The LAMMPS-accelerated descriptor backend is not exercised. MALA 1.4.0 includes a native Python bispectrum implementation suitable for single-element educational calculations. A Linux LAMMPS wheel with source-level evidence of ML-SNAP support exists, but its loading and compatibility with MALA remain untested.

MALA's actual neural network is the intended learning model. A small custom PyTorch optimization loop is used instead of the package's higher-level Trainer and DataHandler workflow.

If native MALA descriptors are unavailable for a usable training and test split, the notebook uses a separately identified radial descriptor representation. If MALA's network fails, the notebook attempts a separately identified PyTorch feed-forward network. Neither replacement is presented as a MALA implementation. Original descriptor failures and network replacement events are retained in the generated results.

The analytic spectra and integrated spectral weights have arbitrary units. They cannot establish physical electron densities, charge transfer, forces, total energies, or SCF convergence acceleration.

The dataset contains only small perturbations of FCC aluminum. Transfer to molten salts, electrochemical interfaces, and doped MoS2 requires additional descriptor capabilities and physically meaningful electronic structure reference data.

The native package imports, dependency resolution, and the study run were verified in the builder image only (Linux, Python 3.12, CPU). Results apply to this 24-configuration study and no other data size or machine.

## Sources

- Motivating preprint: https://arxiv.org/abs/2611.36958
- MALA repository: https://github.com/mala-project/mala
- Pinned package: https://pypi.org/project/materials-learning-algorithms/1.4.0/
- MALA documentation: https://mala-project.github.io/mala/
- MALA methods paper: https://arxiv.org/abs/2411.19617
- Package license: BSD-3-Clause.
