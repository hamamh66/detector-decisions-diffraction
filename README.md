# Detector decisions after diffraction

[![DOI](https://zenodo.org/badge/DOI/10.5281/zenodo.25166634.svg)](https://doi.org/10.5281/zenodo.25166634)

Reproducible implementation of error budgets for deciding which of two detector windows collects more light after Fresnel diffraction simulated with an approximate quantum Fourier circuit. The code computes exact contrast-error intervals from detector rows, a measurement-conditioned certificate that uses the two observed window probabilities, exact binomial and time-uniform sequential decision rules, an allowance for stochastic gate faults, and a randomized choice between omitting the smallest Fourier rotation and doubling it, coupled across the forward and inverse transforms, with a sharp wrong-sign threshold for sequential tests. All calculations are ideal state-vector simulations of the sampled periodic model.

## Contents
- `Detector_QFT.ipynb`: the complete study. Run the cells in order.
  1. Dense and matrix-free circuits, checked against FFT propagation.
  2. Input-independent contrast-error interval from detector rows.
  3. Pilot at 16 modes.
  4. Measurement-conditioned certificate, validity and attainment checks.
  5. Allowance versus window brightness.
  6. Minimum Fourier cutoff for 32 to 1024 modes.
  7. Sequential benchmark on 32 scenes (Gaussian beams, double slits, phase masks) at 64 and 256 modes.
  8. Fault budget.
  9. Results file.
  10. Online policies on paired full-circuit shot streams.
  11. Fixed pixel counts up to 4096 modes, with component timings.
  12. Local commutator corrections, two-dimensional diffraction, line routing and time-uniform tests.
  13. Paired phase settings and the largest measured contrast under a wrong sign.
  14. 128 additional phase masks under adverse output replacement.
  15. Evidence retained across a circuit switch.
  16. Comparison of analytic, norm and null thresholds on shared shot streams.
  17. Cumulative correct decisions (figure).
  18. Optional copy of small result files to Google Drive on Colab.
- `results/`: `results.json` (sections 1 to 8), `online.json` (1,920 online trial records and timings), `extensions.json` (section 12), `paired.json`, `masks.json`, `transfer.json` and `ablation.json` (sections 13 to 16). A declared sign of zero means unresolved.
- `figures/`: the six figures produced by the notebook.

## Requirements
Python 3 with NumPy, SciPy, Matplotlib and Pillow (`pip install -r requirements.txt`). No quantum SDK or external data is needed. A complete run takes about twenty minutes on two CPU cores.

## Reproducibility
All random draws use fixed seeds: 314159, 982, 7, 20261, 20262 and 4041 for sections 3 to 8, and entropy [7931, qubits, scene, repetition, stream] for sections 10 to 12; section 14 uses mask seeds 1000 to 1127. All results except timings reproduce exactly. The timings in `results/online.json` were recorded on an arm64 CPU with NumPy 2.3.5 and SciPy 1.18.1; timings on other machines differ.

## Licence
MIT. See `LICENSE`.

## Citation
Hamam, H. (2026). Detector decisions after diffraction: error budgets for approximate quantum Fourier circuits (v1.1.0). Zenodo. https://doi.org/10.5281/zenodo.25166634
