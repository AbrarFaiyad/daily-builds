# BUILD_LOG

Build of the AIMNet2 (`aimnetcentral` / PyPI `aimnet` 0.2.6, MIT) learning kit. CPU only.

## Setup

- The default `python3` was not on PATH. A Python 3.12 interpreter was used to create a scratch virtual environment outside this folder.
- `torch==2.10.0+cpu` was installed from the PyTorch CPU index, which was reachable. The CPU build avoids CUDA packages.
- `aimnet==0.2.6` was installed into the same environment. Pip resolved `nvalchemi-toolkit-ops` to 0.6.0 and `warp-lang` to 1.20.1.
- A full `pip freeze` of the tested environment became `requirements.txt`. Direct packages are listed first.

## Plan corrections

- The plan said aimnet needs `torch>=2.10` and `warp-lang>=1.13,<2`. The wheel metadata actually says `torch>=2.1`, and it lists `nvalchemi-toolkit-ops>=0.4.1` but not `warp-lang`. The tested versions are the ones in `requirements.txt`. Warp came in through the transitive dependency chain.
- The plan pinned `nvalchemi-toolkit-ops==0.4.1`. The resolver chose 0.6.0, and that is what was tested.
- The plan split the held-out data into validation and test slices at larger distances. The test set in the notebook is instead 16 random distances held out from the 1.8–3.6 Å range. Testing at 3.6–4.0 Å would have measured extrapolation into a region the model never saw in training. No validation split was used, and no hyperparameters were tuned on the test set.
- The plan did not include `AIMNet2Calculator`. It was added because it is the package's inference path, and it accepts a trained `nn.Module`, so no weights need to be downloaded.
- The pretrained AIMNet2-Pd model was not downloaded. The rules ask for no large downloads, and the plan estimated its ensemble files at about 35 MB.

## What failed and how it was fixed

1. **`Output(..., mlp=dict(activation_fn=torch.nn.GELU, ...))` raised `TypeError: GELU is not a Module subclass`.** Fixed by passing an instance, `torch.nn.GELU()`.
2. **Warp's first model call printed a start-up banner to stdout, including a local kernel-cache path.** That would leak a machine path into the notebook output. Fixed by setting `warp.config.log_level = warp.LOG_WARNING` before importing aimnet. Verified that the banner disappears.
3. **Warp prints `Warp CUDA warning: Could not find or load the NVIDIA CUDA driver` on stderr.** This is expected on a CPU-only machine and does not affect results. It was left in the output and is documented in the notebook.
4. **Backpropagating a force-based loss in eval mode failed** with `element 0 of tensors does not require grad`. Confirmed in a separate test. Training uses `model.train()`. Evaluation calls the calculator, which is independent of this.
5. **Calculator outputs carry autograd history** (`grad_fn`). Fixed with `.detach()` before NumPy conversion.

## Verification runs

- Prototype training run (outside the notebook): 3,000 Adam steps took about 26 s on CPU. The notebook uses the same settings.
- `papermill demo.ipynb demo.ipynb --kernel python3 --execution-timeout 600`, run in the scratch environment: 26 of 26 cells, 36 s total, no error outputs.
- The same command was repeated after regenerating the notebook. The printed numbers matched the first run exactly, which fits the fixed seeds.
- A fresh scratch environment was built only from `requirements.txt` with `pip install -r requirements.txt`. It installed cleanly. Papermill then ran the notebook in 36 s with no error outputs.
- The `python3` kernelspec resolved to the scratch environment's interpreter.

## Checks on the outputs

- The notebook and outputs were searched for absolute paths, user names, and host names. The only matches were base64 characters inside the embedded PNG, which are not text.
- `demo.ipynb` is about 80 KB. `output/morse_curve.png` is about 37 KB (600 × 400 px, 100 dpi). `output/curve_predictions.csv` has 361 data rows.

## Not done

- The pretrained AIMNet2-Pd model was not downloaded or tested. Its accuracy claims are not checked in this kit.
- No GPU run was attempted, by design.
- The package's default `AIMNet2Calculator()` call (which fetches a registry model) was not run.
- The periodic-boundary inputs and the long-range Coulomb and dispersion modules were not exercised.

## Review pass

- Checked: notebook cell order and headings, kernelspec `python3`, no error outputs, no `%pip`/`!pip` cells, executive summary is 105 words and identical in the notebook and README, README section order, every requirements.txt line pinned (`papermill` and `ipykernel` included), sizes (folder about 160 KB, notebook about 85 KB, one inline figure), output/ holds only one PNG and one CSV, and no absolute paths, user names, or host names in any file or notebook output.
- Changed: nothing in the kit needed fixing. Deleted `PLAN.md`.
- Not re-run in this pass; the earlier papermill runs are the evidence for execution.
