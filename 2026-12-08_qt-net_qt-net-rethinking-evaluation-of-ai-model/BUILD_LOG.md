# Build log

Date: 2026-12-08

## Objective

Create a small CPU-only learning kit demonstrating QT-Net's atomic-environment holdout evaluation principle in the context of molten salt research and machine-learning interatomic potentials.

## Source inspection

- Read the item metadata, builder brief, and build specification.
- Reviewed the QT-Net project documentation and paper abstract.
- Reviewed the DScribe 2.1.x SOAP API.
- Confirmed that DScribe 2.1.2 publishes CPython 3.12 manylinux x86-64 wheels on PyPI.
- Selected established scientific Python dependency versions with binary-wheel support.

## Implementation decisions

- Used DScribe for actual SOAP calculations rather than approximating the descriptor.
- Replaced the original neural-network training pipeline with lightweight ridge regression.
- Replaced the original environment-classification pipeline with K-means clustering.
- Generated 180 synthetic sodium chloride coordination environments.
- Used an explicitly artificial reference property rather than fabricating DFT or molecular dynamics results.
- Selected the held-out environment cluster without consulting reference-property values.
- Designed both regression experiments to use identical training budgets and test configurations.
- Added checks for descriptor validity, train-test separation, environment exclusion, and finite predictions.
- Limited numerical computation to CPU execution.
- Selected NumPy 1.26.4 to reduce compiled-extension ABI compatibility risks.
- Pinned direct requirements and key numerical dependencies. Remaining indirect notebook dependencies are resolved by pip.
- Restricted output to two small CSV files and two PNG figures at 100 dpi.

## Failures and mitigations

The complete QT-Net research pipeline was not attempted because its original datasets, dependency stack, and training experiments exceed the intended scope of this small offline demonstration.

The notebook instead implements the central evaluation principle using real SOAP descriptors and a lightweight regression model. It does not import or execute QT-Net itself, reproduce its neural-network architecture, or reproduce its published numerical findings.

No runtime failures were observed because installation and notebook execution were not performed. This is not evidence that verification has passed.

## Verification status

- Package installation: NOT RUN.
- Notebook execution: NOT RUN.
- End-to-end dependency resolution: NOT RUN.
- Runtime measurement: NOT RUN.
- Output generation: pending notebook execution.
- Numerical results: not claimed.
- Hardware requirement: CPU only.
- Network requirement during execution: none.
- Expected workload: 180 small SOAP calculations, one K-means clustering operation, two ridge regression fits, and two figures.

## Verification instructions

From the repository root, run:

`python tools/verify_build.py 2026-12-08_qt-net_qt-net-rethinking-evaluation-of-ai-model`

For manual wheel-only dependency installation:

`pip install --only-binary=:all: -r requirements.txt`

From inside the build folder, after notebook conversion and dependency installation:

`papermill demo.ipynb demo.ipynb -k python3`

Expected generated files:

- output/metrics.csv
- output/predictions.csv
- output/environment_holdout.png
- output/prediction_parity.png

All measurements and figures must come from actual notebook execution. No precomputed or fabricated outputs are included.
