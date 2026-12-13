# Paper supplementary waveform analysis

This folder contains the complete analysis starting from the waveform recordings. 

The standalone repository includes all required waveform data and scientific calculation code. Create a Python environment and install the tested dependencies from the repository root. The full workflow was validated with Python 3.14.

```powershell
python -m venv .venv
.venv\Scripts\python -m pip install -r requirements.txt
.venv\Scripts\python -m jupyter lab
```

On macOS/Linux, use `.venv/bin/python` in place of `.venv\Scripts\python`. Select the environment's Python kernel and run each notebook from top to bottom before proceeding to the next one.

Run the notebooks in order:

1. `(0)_Waveforms_and_FFT.ipynb` — validate/load the 261 selected waveforms, estimate FFT amplitudes/frequencies, and inspect waveforms/spectra.
2. `(1)_Tone_Fits_and_Baseline_Phases.ipynb` — refine input frequencies; fit sine/cosine/DC coefficients; extract common-frequency amplitudes/phases and source-only response gains/phase shifts; inspect fitted waveform approximations.
3. `(2)_Prediction_Comparison_and_Errors.ipynb` — independently predict Both ON from baseline responses and actual inputs, compare against the measured tone, calculate pressure/SPL/EANA/errors and Tables 1–2.
4. `(3)_Paper_Data_Plots.ipynb` — editable data plots for Figures 4–7.

Requirements: Python, NumPy, pandas, SciPy, Matplotlib and Jupyter. Start in this folder or its parent. Data and column definitions are in `data/README.md`. The notebooks write derived CSVs only under `results/`; inputs are read only. No raw databases, external helper modules, stored fitted frequencies or supplied prediction summaries are needed.

The cohort is 87 comparisons: 39 untuned superposition, 39 steady cancellation tuning and nine repeated cancellation tuning. FFT estimates provide the initial spectral analysis; final amplitudes/phases and common frequencies use the fitted method used for the paper. Baseline phase ratios cancel independent recording time origins; Both ON microphone data never fit the independent source responses. Each dataset retains its own references and no cross-pass averaging is introduced.

The supplied data already reflect the paper's recording selection. Upstream exclusion and duplicate investigations are retained in the original research project and are not executed by this repository. The manuscript, static artwork and unrelated research are outside this supplement.

`data/` is the read-only input package. `results/` contains reproducible intermediate and final CSVs, included for inspection and overwritten when the notebooks run. The notebooks also contain saved outputs. To recompute from scratch, run (0)–(3); no existing result CSV is needed at the start.

Validation: all four notebooks executed in order both in the repository and in an isolated folder containing only notebooks and waveform inputs, with no precomputed results. All 87 comparisons reproduce the retained paper frequencies and results to numerical precision. The package contains 261 unique waveform content hashes. Analytic checks cover FFT amplitude scaling, off-bin frequency fitting and independent-time-origin baseline phase/prediction.
