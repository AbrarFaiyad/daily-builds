# BUILD_LOG

Build of the MatterViz learning kit, following `PLAN.md` (pass 2 of 3). Dated 2026-12-29.

## What was done

1. **Versions checked against the package index.** `numpy 2.6.0`, `matplotlib 3.11.2`, `papermill 2.7.0`, and `ipykernel 7.4.0` are the latest releases on the index, matching the plan.
2. **Venv in /tmp.** Created with the Python 3.12.3 interpreter and installed the four pins. `pip freeze` gave 63 packages, which became `requirements.txt`.
3. **Read the source.** Shallow clone of the MatterViz repository into /tmp (not the build folder). The pseudopotential module (`src/lib/pseudopotential/`) parses Quantum ESPRESSO UPF v1/v2 headers and reads POTCAR. Cutoffs are stored in Rydberg, with PseudoDojo `low`/`normal`/`high` suggestions. The README and `license` file confirm MIT (Copyright (c) 2021 Janosh Riebesell).
4. **Notebook generated** by a script kept in /tmp (`make_nb.py`), with 18 cells in the required order.
5. **Palette checked.** The two categorical colors used in the chart (`#2a78d6`, `#eb6834`) pass `validate_palette.js` in light mode: lightness, chroma, CVD ΔE 24.7, normal-vision ΔE 33.6, and contrast ≥3:1.
6. **Test runs with papermill.** Run from the build folder with relative paths, kernel `python3`, in the /tmp venv. Each run took about 1.3 s.
7. **Clean-venv check.** A second venv in /tmp installed `requirements.txt` with no errors. Its `pip freeze` matched the file line for line, and papermill ran the notebook successfully.

## What failed and how it was fixed

- **`python3` not found** in the shell (only `python` 3.12.3 exists here). Fixed by creating the venv with `python`. The plan named `python3`; the commands in this log use `python`.
- **Deviation from the plan: cutoffs in Ry, not eV.** The plan's synthetic headers used eV hints. The MatterViz source shows that UPF cutoffs are stored in Ry, so the synthetic headers were changed to Ry and converted to eV only for display.
- **My own error in the results text.** The first draft said the stringent profile's higher plane-wave count came from valence. It does not: the count depends only on the cutoff, and the 3× gap is `(66/31)^1.5 ≈ 3.1`. Fixed the sentence, regenerated the notebook, and re-ran it.
- **Y-axis tick labels had no thousands separators.** Added a formatter and re-ran the notebook. No other figure changes were needed.

## Final state

- `demo.ipynb`: 18 cells, zero error outputs, kernelspec `python3`, 58.6 KB. Five code cells, one saved figure (`output/pw_counts.png`, 600×400 px, 100 dpi).
- `output/`: `pw_counts.png` (≈26 KB) and `pw_counts.csv` (4 rows).
- The results checked by hand: for the standard profile at 31 Ry, V ≈ 2315 bohr³ and N_pw ≈ 6747, matching the notebook output.
- No absolute paths, user names, or host details appear in any file or in the papermill metadata.

## Not done / limits

- MatterViz itself was not run. It is a JavaScript/Svelte library, and its pseudopotential comparison page was not accessible in verification. The hafnium numbers (12→26 electrons, 789→1800 eV) are the developer's announced claims and are quoted, not reproduced.
- Papermill prints a kernel warning about unencrypted TCP transport. It is a local-kernel log message, not a notebook error, and it does not appear in the saved outputs.

## Review (pass 3 of 3)

Checked against PLAN.md and the task rules: executive summary is 117 words and identical in the notebook and README; cell order and kernelspec `python3` are correct; no `%pip`/`!pip` cells; no error or traceback outputs; no absolute paths, user names, or host details in any file; sizes are well under the limits (notebook 58.6 KB, one inline figure, output/ holds only a PNG and a CSV); requirements.txt is fully pinned and includes `papermill` and `ipykernel`; no stray caches or checkpoint folders. The one plan deviation (cutoffs in Ry, not eV) is already logged above. No changes to the kit files were needed. PLAN.md was deleted.
