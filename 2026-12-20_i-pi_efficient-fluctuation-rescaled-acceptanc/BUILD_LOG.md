# BUILD_LOG

Build of the i-PI learning kit for arXiv:2612.27670 (PIMD / replica exchange). Environment: CPU only, Python 3.12, venv under /tmp.

## What was checked
- Pins: `ipi==3.3.1`, `numpy==2.5.5`, `matplotlib==3.11.2`, `papermill==2.7.0`, `ipykernel==7.4.0` all exist on PyPI. `requirements.txt` is a `pip freeze` of a fresh venv (64 packages, all `name==x.y.z`).
- Release check: grep of the installed `ipi` package finds no fluctuation-rescaled acceptance criterion. The code matches on "rescal" are the existing thermostat velocity rescaling. Consistent with PLAN.md.

## What failed, and the fix
1. **Zero output, frozen atom.** First runs had potential 0 and the position never moved. Cause: `fixcom` removes centre-of-mass momentum, which for a one-atom system is all of it. Fix: `<fixcom>False</fixcom>`. Placing it under `<dynamics>` was rejected; it belongs under `<motion>`.
2. **Initialisation errors.** Masses must precede thermal velocities; atom labels are required; manual positions need one 3-vector per bead when P > 1 (a single vector gave a reshape error).
3. **Driver "Connection refused".** Happened when the server exited early (bad input). Fix: fix the input; the notebook now checks both exit codes.
4. **In-process `<ffdirect>` route.** Tried to avoid the socket cost. The `<parameters>` dictionary did not reach the PES constructor (`missing 1 required positional argument: 'k1'`). Not resolved; the socket route is used.
5. **Slow socket.** About 1.5 ms/step at P = 1, about 5 ms/step at P = 8. Run length cut to 8000 steps.

## Final runs
- Full notebook executed with papermill (`--kernel python3`, `--execution-timeout 600`) from the build folder. All cells completed; no error outputs.
- Seeded results: P=1 0.4609 ± 0.0163; P=4 0.6349 ± 0.0211; P=8 0.6293 ± 0.0362; P=16 0.6816 ± 0.0446; exact 0.6565.
- Statistics are rough (one seed, 8000 steps). The bead trend is visible but not a precise convergence test.
- REMD was **not** run: multi-replica `<system_template>` input was not validated within the time box.

## Files
- `demo.ipynb`, `README.md`, `requirements.txt`, `output/pimd_convergence.png`, `output/bead_convergence.csv`, `BUILD_LOG.md`, `PLAN.md` (left for the review pass).

## Review pass (pass 3)
Checked: executive summary is 110 words and identical in notebook and README; README section order; notebook kernelspec `python3`, no `%pip`/`!pip` cells, no error outputs; no absolute paths, user/host names or tracebacks in any file; sizes (notebook about 27 KB, output/ about 26 KB, PNG and CSV only); all 64 requirements pinned `name==x.y.z` including `papermill` and `ipykernel`; no `run/`, `__pycache__` or `.ipynb_checkpoints` left behind; results in the notebook match the logged run. Changed: nothing in the kit files needed fixing. Appended this note and deleted PLAN.md. Note: REMD was not run, and the notebook says so.
