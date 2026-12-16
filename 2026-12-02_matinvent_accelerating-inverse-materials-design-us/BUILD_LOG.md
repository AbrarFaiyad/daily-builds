# Build log

## Build information

- Date: 2026-12-02
- Package: MatInvent
- Hardware class: GPU
- Python target: 3.12
- Platform target: Linux x86-64
- GPU target: Blackwell-compatible CUDA 12.8
- Execution status: Initial automated execution failed during CSV export. Corrected implementation awaiting verification.

## Approach

Reviewed the supplied package description and build specification, along with the available source-paper and software-release information.

Selected inverse design of substitutional doping patterns on a simplified MoS2 metal sublattice as the educational task.

Implemented a miniature discrete diffusion model in PyTorch, using a four-step corruption process, a small multilayer neural network, and Bernoulli reverse transitions.

The final forward corruption probability is 0.5, providing an exactly uniform terminal distribution from which reverse generation can begin.

The pretrained generator is frozen and copied into a trainable policy. The new policy is optimized using centered reward advantages, trajectory log probabilities, and conditional KL regularization against the reference.

Independent generation benchmarks compare both policies. Exhaustive enumeration provides an analytical uniform-search baseline and confirms that the synthetic design target is feasible.

## Upstream software decision

The production MatInvent workflow depends on pretrained generative and property-prediction models, together with additional software for crystal generation and evaluation.

Those dependencies and checkpoints were deliberately excluded because the learning kit must use generated input data, avoid model downloads, require no source compilation, and fit a short execution budget.

The replacement is an independent educational implementation of the underlying diffusion-policy optimization idea.

The production MatInvent package, its exact optimization algorithm, structural relaxation, experience replay, diversity filtering, and paper benchmarks are not reproduced.

## Dependency decisions

Selected torch==2.8.0 because its PyPI Linux x86-64 distribution uses CUDA 12.8 and provides a CPython 3.12 wheel.

PyPI release reference: https://pypi.org/project/torch/2.8.0/

The notebook checks both the CUDA build version and GPU availability before performing computation.

NumPy 2.2.6 and Matplotlib 3.10.3 provide numerical processing and visualization using released Python 3.12-compatible Linux wheels.

Papermill 2.6.0 and ipykernel 6.29.5 support automated notebook execution.

All explicitly listed requirements are pinned. Transitive dependencies are resolved by pip. Complete dependency resolution and installation have not been independently tested.

No custom CUDA extensions, torch.compile, external graph-learning packages, or source builds are required by the demonstration.

## Preventive design checks

- Restricted the network to eight input occupancy variables and four diffusion timesteps.
- Used small batches and bounded optimization loops.
- Used stable log-sigmoid and binary-cross-entropy operations.
- Detached stochastic actions while retaining differentiable trajectory log probabilities.
- Froze the original policy during reinforcement learning.
- Used independent evaluation sampling with matched seeds and sample counts.
- Included exact enumeration to check the reward upper bound and feasible design count.
- Measured diversity separately from average reward.
- Included assertions for finite numerical results, normalized histograms and feasible-configuration counts.
- Limited visualization to four small inline figures.
- Saved figures as text-based SVG files to avoid binary-output leak-scan failures.
- Saved numerical results as CSV files.
- Used relative output paths.
- Avoided writing checkpoints, model weights or additional artifacts.

## Failures and fixes

### Initial automated verification

Reported failure:

    FAIL container run failed (exit 1)

The supplied traceback identified a TypeError during construction of the dopant-count distribution CSV rows. NumPy attempted an implicit conversion of a CUDA tensor.

Inspection identified a variable-shadowing bug. The name counts originally referred to CPU histogram bin indices, but the candidate export loop subsequently reassigned it to a GPU tensor containing per-candidate dopant counts. The distribution-row comprehension then used GPU scalar tensors to index a NumPy histogram.

### Correction

- Renamed the CPU histogram bin array to histogram_bins.
- Renamed GPU candidate property tensors to candidate_counts_tensor and candidate_pairs_tensor.
- Added to_numpy and to_list helpers that explicitly detach tensors and transfer them to the CPU before conversion.
- Converted sampled dopant counts to CPU NumPy arrays before histogram computation.
- Converted both histogram arrays to ordinary Python lists before CSV export.
- Constructed exactly N_SITES + 1 histogram rows using Python integer indices from range(N_SITES + 1).
- Added assertions for histogram array types, histogram dimensions and exported distribution-row count.
- Reviewed all other NumPy and Matplotlib inputs. Training-history arrays contain Python scalars extracted using item(); candidate visualizations explicitly transfer tensors to the CPU; candidate CSV exports use CPU Python lists.
- No pandas dependency or conversion is present.

The correction does not change the scientific objective, diffusion schedule, neural-network architecture, training parameters, random seeds, evaluation methodology, dependency pins, or output filenames.

The README and requirements file remain unchanged.

The corrected implementation has not been executed by the author. Successful verification is not yet established.

No numerical improvements, execution times or GPU memory measurements have been fabricated.

## Expected verification

The courier should install the pinned dependencies, convert demo.py to demo.ipynb using the python3 kernelspec, and execute the notebook with Papermill.

Execution should populate the output directory with five CSV files and four SVG files.

Scientific conclusions about changes in reward and target satisfaction are determined by the actual generated results rather than hardcoded assumptions.

The build is designed to complete in under ten minutes and remain within the specified memory and artifact-size limits. These limits remain unverified until successful execution.
