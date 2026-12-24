# BUILD_LOG

Learning kit for VibroML (arXiv:2604.27685). Everything ran on CPU. Venvs and scratch scripts live in a temporary directory outside this folder.

## Environment and install

- `python3` was not on the PATH, but Python 3.12 was available. A venv was created in a temporary directory outside this folder from it, and ipykernel was installed there.
- Latest PyPI versions were checked and pinned: numpy 2.5.5, matplotlib 3.11.2, ase 3.30.0, papermill 2.7.0, ipykernel 7.4.0, nbformat 5.11.1.
- `requirements.txt` is the full `pip freeze` of that venv (65 pins, including transitive dependencies).
- A fresh venv installed `requirements.txt` with exit code 0.
- `vibroml` 0.2.1 is on PyPI but was **not** installed. Its MLIP engines need extra packages and model weights, and the kit rules forbid large downloads. The demo uses ASE only.

## Source checks (documentation only)

- The item's arXiv abstract was fetched and matches the item's numbers: 3,225 of 6,574 entries searched, 96% below the 2% soft-mode cutoff, and median hull distance 180 to 89 meV/atom.
- The public README was fetched. It documents the CLI `vibroml --cif ... --engine mace|m3gnet|chgnet`, `--delta` (default 0.03 Å), `--fmax`, `--supercell`, and `--method` (including `ga`), with an MIT license.
- The atomate2 and ProtoCSP integrations listed in the item are not in the README. The notebook marks them unverified.

## What I tried, and what failed

1. **Probe of unrelaxed structures (fcc, bcc, sc).** Values were misleading. The unrelaxed fcc cell (a = 3.61 Å, positions relaxed only) reported one imaginary mode. The scratch code also printed the lowest *real* part, which was 0.0 for every imaginary mode. ASE returns imaginary frequencies as complex numbers, so the real part hides them. Fix: read the imaginary part and make it negative (`signed_meV` in the notebook).
2. **Relaxed structures (cell and positions).** Relaxed fcc (a = 3.5897 Å), bcc (a = 2.8552 Å), and the 1-atom bcc primitive cell had no imaginary modes. There was nothing to remediate, so a strained input was needed.
3. **Linear-strain scan (positions relaxed, cell fixed).** For fcc and bcc, scales from 0.90 to 1.10 had no imaginary modes. Scales of 1.15 and 1.20 showed imaginary modes for both (9 for fcc, 3 for bcc). The fcc result at these scales was not investigated further.
4. **Remediation test (bcc, 2-atom cubic cell).** Scale 1.11 and 1.12: no imaginary modes. Scale 1.13: three small imaginary modes (16.8 cm⁻¹). One remediation step left one imaginary mode. Scale 1.14: three imaginary modes (70.2 cm⁻¹). One step gave ΔE = −0.0147 eV on 2 atoms and removed them all.
   - **Decision:** use the 2-atom conventional bcc cell at scale 1.14, with a 0.1 Å displacement along the most unstable mode and a positions-only re-relaxation. The 1.14 scale is a large, artificial expansion (about 48% volume); the notebook says so.
5. **Not used:** a 1-atom primitive cell (only acoustic modes at Γ), and an fcc cell (no usable soft mode in the range tested).

## Final notebook run

- Executed with papermill from inside this folder, using relative paths and the `python3` kernel: `papermill demo.ipynb demo.ipynb`. Exit code 0, about 2 s of execution, 20 cells.
- No traceback or error outputs remain in the saved notebook.
- Key real numbers (also quoted in the notebook's Results): strained input E = 1.1361 eV with three imaginary modes at −8.71 meV. Remediated E = 1.1213 eV (ΔE = −0.0148 eV, −7.38 meV/atom), zero imaginary modes, optical modes at +9.34, +9.39, +9.55 meV.
- The whole run is deterministic (no random numbers).
- Scan of the notebook and outputs: no absolute paths, no user or host names, no environment variables, and no credentials. Papermill metadata records only the relative `demo.ipynb` paths.

## Outputs and sizes

- `output/frequencies.png`: 600×400 px (6×4 in at 100 dpi), about 27 KB.
- `output/frequencies.csv`: 12 data rows, about 0.3 KB.
- `demo.ipynb`: about 61 KB, with one inline figure.
- `README.md`, `requirements.txt`, `BUILD_LOG.md`, and `PLAN.md` (left in place for the review pass).

## Known gaps

- The demo is EMT on a strained toy cell; no MLIP or DFT was run, and the paper's results are not reproduced.
- The Γ-point check uses a single cell. Finite-temperature stability, the genetic-algorithm search, and the DFT validation are out of scope.
- The claim that the 2-atom cell's soft modes are folded zone-boundary modes is not checked by symmetry analysis.

## Review pass (pass 3)

Checked against PLAN.md and the task rules: cell order and kernelspec `python3`; no `%pip`/`!pip` cells; no error outputs; executive summary is 105 words and identical in notebook and README; README section order; every line of requirements.txt pinned, with `papermill` and `ipykernel` present; sizes (folder about 112 KB, one 6x4 in PNG, one CSV); no absolute paths, user or host names, or credentials in any file; no `__pycache__` or `.ipynb_checkpoints`.

Changed: nothing needed fixing. Deleted PLAN.md. The notebook was not re-executed in this pass; the saved outputs are from the pass-2 papermill run.
