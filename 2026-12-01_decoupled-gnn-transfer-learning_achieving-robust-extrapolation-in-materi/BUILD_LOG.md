# Build log

## Build identification

- Item: Achieving robust extrapolation in materials property prediction via decoupled transfer learning.
- Build date: 2026-12-01.
- Hardware class: CPU.
- Python target: 3.12.
- Research application: synthetic strained MoS2 local environments with substitutional W.

## Source inspection

Read the builder brief, build-task specification and item metadata.

Inspected the original research repository README to establish the separation between graph embedding extraction and downstream regression, the pretrained network families, the regression methods, the evaluation partitions and the documented licensing.

## Implementation

Constructed a standalone educational implementation of the decoupled transfer-learning approach:

1. Generate independent synthetic source, target-training and target-test datasets.
2. Represent local atomic graphs with permutation-invariant radial message aggregation.
3. Pretrain a small neural encoder using four synthetic auxiliary properties.
4. Freeze the learned hidden-layer parameters.
5. Train ridge regression on the frozen embeddings.
6. Compare against descriptor ridge regression and a target-only neural network.
7. Evaluate independent interpolation and strain-extrapolation datasets.
8. Calculate chemistry-specific prediction errors.
9. Generate numerical conclusions conditionally from measured results.

The target-only neural baseline uses the same hidden width as the pretrained encoder, but does not receive source-domain training.

## Blockers and design decisions

The original pretrained embedding extraction workflow requires external model checkpoints and legacy Open Catalyst software. These requirements are incompatible with the intended lightweight, locally generated, wheel-only demonstration.

The original research repository is therefore not installed or executed. Its central methodology is demonstrated through a simplified neural graph encoder and scikit-learn regression models.

The generated source and target properties intentionally share analytic structural motifs. This assumption permits an educational transfer-learning experiment but limits the scientific generality of its outcome.

Source pretraining covers a broader strain interval than target training. The extrapolation experiment therefore measures transfer into a region with unavailable target labels but available synthetic source-domain coverage.

Ridge hyperparameters are selected using training-only cross-validation. The neural-network baseline uses a fixed configuration rather than an exhaustive hyperparameter search.

## Dependency strategy

Use established pinned releases of NumPy, SciPy, scikit-learn, joblib, threadpoolctl, papermill and ipykernel.

These versions were selected for Python 3.12 compatibility and availability of Linux wheels. Dependency resolution and wheel installation have not been executed.

Avoid PyTorch, PyTorch Geometric, Open Catalyst packages, GPU libraries and compiled local extensions.

## Runtime and reproducibility precautions

- Fixed NumPy random seed.
- Fixed scikit-learn random states.
- Small generated datasets.
- Single-threaded numerical training sections.
- Bounded neural-network iteration counts.
- Small ridge hyperparameter grid.
- Training-only preprocessing.
- Separate interpolation and extrapolation test sets.
- Neighbor-permutation invariance assertion.
- Finite-value and array-shape assertions.
- Relative output paths.
- No network operations during execution.
- No binary output files.
- No saved model weights or intermediate caches.

## Output files

Generated only when the notebook runs:

- `output/metrics.csv`
- `output/predictions.csv`
- `output/comparison.csv`
- `output/chemistry_metrics.csv`

No figures are generated or saved. The result tables provide the numerical comparisons without binary artifacts or plotting dependencies.

## Failures and corrections

No runtime failures were observed because execution was unavailable.

Potential implementation problems were addressed during static construction:

- Prevented preprocessing leakage through scikit-learn pipelines and fold-specific target scaling.
- Used independent generated test environments instead of reusing target training rows.
- Made copied encoder parameters read-only during downstream fitting.
- Avoided unsupported pretrained-model dependencies.
- Avoided binary files in the output directory.
- Avoided hardcoded experimental conclusions.
- Distinguished synthetic property extrapolation from force-field validation.

These are preventative implementation decisions, not claims of successful runtime testing.

## Verification

Status: unexecuted.

Suggested installation command:

    pip install --only-binary=:all: -r requirements.txt

Suggested notebook execution command:

    papermill demo.ipynb demo.ipynb -k python3

The publisher's verification workflow must confirm successful installation, notebook execution, output-file limits and runtime compliance.

No numerical results, measured runtimes, successful installation claims or reproduced publication benchmarks are fabricated.

## Scientific limitations

The demonstration does not establish accurate DFT formation energies, atomic forces, stable molecular dynamics or reliable free-energy predictions.

It is a small educational analogue of frozen graph-representation transfer learning, not a reproduction of the published CGCNN, SchNet or DimeNet++ experiments.

## License

Original research package: MIT.

Original distributed datasets and embeddings: CC BY 4.0, as documented by the research repository.

AI-generated learning kit. Educational and unreviewed.
