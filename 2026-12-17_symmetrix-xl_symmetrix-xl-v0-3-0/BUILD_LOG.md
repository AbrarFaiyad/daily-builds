# Build log

Build pass 2 (implementation) for the Symmetrix-XL v0.3.0 learning kit. CPU only. The notebook was run with papermill from inside the build folder, using a venv in a scratch directory outside the build folder, with ipykernel installed.

## What was done

1. Read PLAN.md. Checked the package metadata: the PyPI JSON reports the license as null, but the wheel METADATA says MIT and the LICENSE file in the source distribution is MIT (Copyright 2024-2025 William C Witt). The paper ID arXiv:2610.01036 appears in the package README.
2. Created a Python 3.12 venv in a scratch directory and installed `symmetrix-xl[mace]==0.3.0`, `ipykernel`, `papermill`, and `matplotlib`. This pulled `mace-field-torch==1.1.0`, `torch==2.15.0`, and the CUDA runtime wheels that PyPI's torch depends on. `symmetrix doctor` passes for the CPU/OpenMP backend.
3. Read the converter (`extract_mace_data`) and the `Symmetrix` calculator source from the sdist to confirm the API. The sdist was fetched by URL from the PyPI JSON, because `pip download --no-binary` hung while building metadata.
4. Prototyped the pipeline in a scratch directory: random MACE model, conversion, `Symmetrix` calculator, energy and force comparison, and a warm timing loop. Then wrote demo.ipynb with a generator script and ran it.
5. Ran `papermill demo.ipynb demo.ipynb` from the build folder with the venv on PATH. It finished with no error outputs. A second run to a temp copy also finished cleanly. Both runs took about 10 seconds.
6. Wrote requirements.txt from `pip freeze` of the venv, minus pip (112 pins, each `name==x.y.z`). Wrote README.md and this log.

## What failed and how it was fixed

- **`python3` not on PATH.** Used the system Python 3.12 interpreter to create the venv.
- **`pip download --no-binary` hung** while building the sdist metadata. Fixed by downloading the sdist URL from the PyPI JSON with curl.
- **`import e3nn` raised UnpicklingError** under torch 2.15 (weights-only load default). `mace` sets `TORCH_FORCE_NO_WEIGHTS_ONLY_LOAD` on import, so the notebook imports `mace` before e3nn.
- **Small random model needed a C++ compiler.** First model: 8 channels, angular order 2, correlation 2. `Symmetrix(...)` reported `origin=prebuilt status=absent operator=R1 reason=identity-mismatch`, then failed with `CXX compiler executable was not found: c++`. No compiler is installed. Fixed by using a 128-channel model with angular order 3 and correlation 3, which matches the prebuilt operators in the wheel (the standard-l0 bundle in the foundation operator manifest). This is a deviation from PLAN.md, which proposed a tiny 1-interaction model with cutoff 4.0 Å. That model could not run here.
- **Atom count in PLAN.md was wrong.** A 2 × 2 × 2 repeat of the two-atom rocksalt cell gives 16 atoms. Changed to 4 × 4 × 2 to get 64 atoms.
- **Timing measured cached results** on the first draft, because ASE returns cached forces for an unchanged geometry. Fixed by perturbing positions on every timed call.
- **Converter CLI prints the output path** (`WRITING JSON TO ...`). The notebook calls `extract_mace_data` from Python and writes the JSON to a temp directory, so no paths reach the output.
- **Warnings in output.** A Kokkos OpenMP warning about `OMP_PROC_BIND` is avoided by setting `OMP_PROC_BIND` and `OMP_PLACES` before importing `symmetrix`. The cuequivariance notice printed by `mace` and `symmetrix` on import is suppressed.

## Results of the build run (see the notebook for the live output)

- Energy agreement: |dE| = 9.8e-06 eV on 22.2 eV total. Force agreement: max |dF| = 9.7e-07 eV/Å. Parity status PASS against the 1e-4 eV and 1e-3 eV/Å tolerances.
- Warm timing on a 64-atom cell, 8 threads: the PyTorch reference ran at about 1.8 × 10³ atom-steps/s and Symmetrix-XL at about 0.8 × 10³ atom-steps/s (ratio about 0.45x). A quick thread sweep (1, 4, 8, and 16 threads, prototype runs) gave ratios between about 0.33x and 0.6x. The reference was faster in every case. The kit reports this as measured, and does not tune it. The package's speed claims concern large GPU systems, which this demo does not reproduce.

## Not done or not verified

- The MACE-OMAT-0 medium checkpoint was not downloaded, per the rules. The 2.225 million atom-steps/s figure, the RTX 5090 result, and the 40,000-atom SrTiO₃ case were not reproduced.
- The LAMMPS integration docs and upstream Symmetrix v0.3.0 page were cited from the package metadata and the release URLs; they were not read in full.
- The source paper's author list was not retrieved, so the notebook cites it by title and arXiv ID only.
- Torch was installed from PyPI with CUDA runtime dependencies. A CPU-only torch index was not used, so the install is large (several GB).
- Output hygiene: the notebook, README, this log, and output files were scanned for absolute paths, user and host names, and tokens. None were found.

## Review pass (pass 3)

Checked against PLAN.md and the task rules:
- Cell order and kernelspec `python3`; no `%pip`/`!pip` cells; no error outputs; one inline figure; notebook 66 kB; every file under 5 MB.
- Executive summary is 89 words and identical in the notebook and README.
- Scanned the notebook, README, log, and output files for absolute paths, user/host names, and tokens: none found. No hidden folders or caches left.
- requirements.txt: every line is `name==x.y.z`; `papermill` and `ipykernel` included.
- Notebook output matches the Results cell.

Changes: none to the notebook. Known small differences: `output/timing.csv` comes from the second (verification) run, so its timings (34.7 and 77.3 ms) differ slightly from the notebook's printed values (34.9 and 76.9 ms). The torch install still brings in CUDA wheels, but the demo runs on CPU only. Deleted PLAN.md.
