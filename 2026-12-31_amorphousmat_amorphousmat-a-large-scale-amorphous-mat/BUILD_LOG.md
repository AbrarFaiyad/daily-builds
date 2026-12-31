# BUILD_LOG

Build of the ALIGNN (`alignn`) learning kit from arXiv:2612.47486 (AmorphousMat), following `PLAN.md`.

## Environment

- Python 3.12 (the only interpreter available) in a venv under the system temp directory, not in this folder.
- NVIDIA GPU with 16 GB. torch 2.16.0 (CUDA 13.2 build) lists `sm_120`, and a matmul ran on the GPU.
- PyPI versions matched the plan: `alignn==2026.11.2`, `jarvis-tools==2026.6.12`, `ase==3.30.0`, `torch==2.16.0`, `numpy==2.6.0`, `matplotlib==3.11.2`, `papermill==2.7.0`, `ipykernel==7.4.0`, `nbformat==5.11.1`.

## What I tried, and what failed

1. **Plan's `ALIGNN` class.** `alignn.models.alignn.ALIGNN` is DGL-based. DGL is optional and not installed, and constructing the class raised `TypeError: 'NoneType' object is not callable`. Fix: used `ALIGNNAtomWisePure`, the DGL-free model in the same package, with `build_pure_torch_graph` (the plan's first fallback, documented in the risk table). The notebook says so.
2. **First graph had zero edges.** My first probe used a 2-atom simple-cubic cell. The nearest Li–Cl image is 4.44 Å away, outside the 4.0 Å cutoff. This was my setup error, not a package bug. Fix: the 8-atom rock-salt conventional cell, which gives 144 edges (8 atoms × 18 neighbours).
3. **Pure model defaults.** `atom_input_features=1` fails on the 92-feature `cgcnn` atom input (`8x92 and 1x32`). Fix: set 92. `calculate_gradient=True` fails under `torch.no_grad()`. Fix: set False for this inference demo. Both are in the gotchas cell.
4. **Output shape.** The plan expected `(4, 1)`. The model squeezes the last axis when `output_features=1`, so the real shape is `(4,)`. The Results text reports the real shape.
5. **License.** The plan said MIT. The `LICENSE.rst` in the wheel is NIST Terms of Use, while the PyPI classifier says MIT. The notebook reports both and does not choose one.
6. **Model downloads.** The package docs say some model classes download and cache weights on first use. The demo never constructs them, and I did not exercise those classes.

## Runs

- Papermill on the GPU, from this folder (`papermill demo.ipynb demo.ipynb`, kernel `python3`): all 20 cells ran in about 5 seconds with no errors.
- CPU fallback (`CUDA_VISIBLE_DEVICES=""`, in a copy under the temp directory): same printed numbers.
- Fresh venv built only from `requirements.txt`, then papermill from this folder: same printed numbers. This confirms the pins reproduce the environment.
- Saved notebook text was scanned for absolute paths, user and host names, and other machine details. None were found. The only leading-slash strings are URLs.
- The PNG was viewed directly and checked for correctness. Density falls as the inverse cube of the lattice scale, and the rattled copy sits on the 1.00 point.

## Not done

- The paper was not opened, and neither was the AmorphousMat GitHub repository. Their claims in the notebook come from the item record. Network access was limited to package installs.
- No pretrained ALIGNN weights or AmorphousMat data were downloaded, as the rules require.
- The paper's accuracy claims (ALIGNN-FF against 20 universal force fields, the 0.21 g/cm³ MAE, ~50 s inverse generation) are reported as the paper's claims and are not tested.
- `PLAN.md` was removed in the review pass.

## Review pass

Checked: file layout, no stray caches or checkpoints, requirements pinned as `name==x.y.z` (includes `papermill`, `ipykernel`), kernelspec `python3`, no error outputs, one inline figure, notebook about 72 KB, output/ about 32 KB, cell order against the task, no `%pip`/`!pip` cells, no absolute paths, user or host names in any file, and the executive summary (109 words, identical in notebook and README).
Changed: removed the GPU model name from this log (machine detail) and deleted `PLAN.md`. I did not re-run the notebook in this pass.
