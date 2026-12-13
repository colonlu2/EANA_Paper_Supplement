# Selected waveform data

`waveforms.npz` stores exactly 261 unique, already-selected recordings for the paper's 87 comparisons. Each named array has columns **time (s), noise electrical input (V), ANS amplifier monitor (V), microphone (V)** as float64. Load with `numpy.load(..., allow_pickle=False)`. No filtering, resampling, cropping, averaging, voltage rescaling or time alignment was applied while packaging. The cleaning here is file selection and removal of duplicate references, not modification of samples.

`recordings.csv` gives recording ID, dataset, nominal frequency (Hz), role, source recording name, sample count and SHA-256 of the four-column float64 sample bytes. `comparisons.csv` fixes the chosen noise-only, ANS-only and Both ON recording IDs for each comparison. It contains no fitted frequency, amplitude, phase or prediction. The 39 untuned, 39 steady-tuning and nine repeated-tuning triplets retain their own original reference measurements. There is one stored array per dataset/source recording, without duplicate copies for channel or comparison roles.

Each record has its own time origin. Phase ratios are calculated within source-only recordings, then applied to the simultaneous Both ON input coefficients. Do not directly subtract absolute phases from independent files. CH3 is the ANS amplifier monitor; its polarity is retained and accounted for by the characterized response.

FFT estimates use a Hann window, coherent-gain amplitude correction and interpolated spectral peaks. Final paper estimates use sine/cosine/DC least-squares fits with input-frequency refinement, documented and implemented in notebook (1). Acoustic calibration uses microphone sensitivity 0.0126 V/Pa and voltage gain 10 for all sweeps; RMS pressure = peak microphone volts / (√2 × 0.0126 × 10). SPL reference is 20 µPa RMS.

Detailed upstream duplicate, exclusion and reference-selection records stay outside this supplement. Original waveform databases are unchanged; the package includes the selected samples so the supplementary workflow does not depend on them.
