# GW150914 — Computational Gravitational-Wave Analysis

**Author:** N. Satyanarayana  
**Institution:** IISER Tirupati  
**Field:** Computational Astrophysics / Gravitational-Wave Astronomy

## Project Overview

This project investigates the gravitational-wave event GW150914 using publicly available data from the LIGO Hanford (H1) and Livingston (L1) detectors.

The analysis uses Python-based scientific tools, particularly GWpy, PyCBC, NumPy, SciPy and Matplotlib, to explore detector data, examine the chirp signal and investigate waveform consistency.

## Methodology

The project includes:

1. Acquisition and inspection of LIGO strain data.
2. Data cleaning, filtering and whitening.
3. Cross-correlation analysis between H1 and L1.
4. Time-frequency analysis using spectrograms and Q-transforms.
5. Extraction and comparison of dominant-frequency tracks.
6. Matched filtering using IMRPhenomD waveform templates.
7. Exploratory template subtraction and residual analysis.
8. Chirp-mass investigation using a leading-order Newtonian inspiral model.
9. Equal-mass template scans and inter-detector timing comparisons.

## Selected Results

- The matched-filter analysis produced peak SNR values of approximately **19.4 for H1** and **14.0 for L1** using the selected trial waveform.
- The matched-filter peak-time difference was approximately **7.08 ms**.
- The refined equal-mass template scan gave best-fitting component masses of approximately **36.5 solar masses for H1** and **35.5 solar masses for L1**.
- The corresponding chirp masses were approximately **31.78 and 30.90 solar masses**, respectively.
- The Newtonian inspiral fit showed sensitivity to the selected frequency interval.

## Limitations

This is an exploratory undergraduate computational analysis, not a full gravitational-wave parameter-estimation study.

The template scan assumes equal component masses and does not explore the full parameter space of mass ratio and spins. The reported SNR values are template-dependent and are not detection significances. The Newtonian chirp-mass estimates are sensitive to the fitting interval.

A complete Bayesian analysis and a more rigorous treatment of detector calibration, noise and waveform uncertainties remain possible future extensions.

## Tools and Technologies

- Python
- GWpy
- PyCBC
- NumPy and SciPy
- Matplotlib
- Jupyter Notebook
- Git and GitHub

## Repository

https://github.com/satyanarayana-astro/LIGO-Gravitational-Wave-Analysis
