# Build log

## Build date

2026-12-07

## Package

scout-matter

## Status

Implemented; execution and verification pending.

No code execution, installation, benchmark measurement, or notebook validation was performed during authoring.

## Investigation

Reviewed the supplied item metadata, the scientific paper description, upstream scout-matter documentation, and PyTorch release information.

The upstream documentation describes a Python 3.10 environment with CUDA 11.8 dependencies. Meaningful crystal generation also requires compatible MatterGen checkpoints.

These requirements conflict with the requested Python 3.12, CUDA 12.8, wheel-only installation, and prohibition on downloading models.

## Implementation decisions

- Implemented a small analytic Gaussian diffusion model rather than attempting an incompatible upstream installation.
- Selected distorted rocksalt NaCl as a chemically recognizable periodic crystal family relevant to salt-system research.
- Used differentiable volume-per-atom and periodic soft-coordination objectives.
- Implemented independent fixed and adaptive sampling-time guidance rules using PyTorch automatic differentiation.
- Used identical initial states and stochastic increments for all three sampling strategies.
- Added independent integer-coordination and minimum-distance screening.
- Included finite-gradient, finite-state, and reference-geometry sanity checks.
- Used 128 candidates per method and 48 reverse diffusion steps to keep computational requirements small.
- Enabled CUDA execution when available, with CPU fallback.
- Used PyTorch 2.8.0 because its Linux x86-64 PyPI wheel uses CUDA 12.8 dependencies and supports Blackwell GPUs.
- Pinned all explicitly listed requirements to existing releases with Linux Python 3.12 wheel support.
- Avoided compiled third-party extensions, checkpoint downloads, external datasets, and custom CUDA kernels.
- Saved numerical results as CSV and figures as text-based SVG to avoid binary files in the output directory.
- Limited inline figures to three, each approximately six by four inches at 90 dpi.

## Failures and resolutions

No runtime failures were observed because execution was unavailable.

The upstream compatibility issue was addressed through an explicitly labeled educational surrogate rather than by claiming that scout-matter could be installed and executed unchanged.

Potential periodic coordination undercounting was addressed by enumerating neighboring periodic images.

Potential gradient instability was addressed using bounded gradient corrections.

Potential computational-graph accumulation was addressed by detaching states between sampling steps.

## Expected generated files

- `output/method_summary.csv`
- `output/candidates.csv`
- `output/sampling_history.csv`
- `output/sampling_history.svg`
- `output/structural_constraints.svg`
- `output/screening_yield.svg`

No numerical results or generated figures have been fabricated or prepopulated.

## Outstanding verification

The verification workflow must confirm:

- Successful wheel-only dependency installation.
- Successful notebook execution with the python3 kernel.
- Working CUDA operations on the supported GPU environment.
- Completion within the required runtime.
- Finite structural metrics and valid generated files.
- Matching executive summaries.
- Compliance with notebook size and output restrictions.
- Absence of binary files in the output directory.

## Scientific limitations

The notebook does not execute scout-matter or MatterGen, use pretrained weights, reproduce the paper's adaptive-guidance algorithm, generate unrestricted crystal structures, or validate formation energies and thermodynamic stability.

The comparison uses illustrative guidance hyperparameters and a single paired sampling experiment. Adaptive guidance is not assumed to outperform the fixed-guidance baseline.

Any measured conclusions must come from the executed notebook.

## Documentation consulted

https://github.com/link-lab3629/scout-matter

https://arxiv.org/abs/2604.13354

https://link.springer.com/article/10.1007/s44207-026-00021-y

https://pypi.org/project/torch/2.8.0/

https://pytorch.org/get-started/previous-versions/

## License

Upstream scout-matter: MIT.

This kit is AI-generated, educational, and unreviewed.
