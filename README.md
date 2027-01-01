# GW150914: A Computational Analysis of a Binary Black Hole Merger

A computational astrophysics project analysing the gravitational-wave event GW150914 using publicly available LIGO data, Python, GWpy and PyCBC.

## Project Overview

GW150914 was the first direct detection of gravitational waves from a binary black hole merger, announced by the LIGO Scientific Collaboration in 2016.

This project explores the gravitational-wave signal recorded by the two Advanced LIGO detectors:

- **H1:** Hanford Observatory, Washington.
- **L1:** Livingston Observatory, Louisiana.

The project investigates the signal in both the time and frequency domains, compares the two detector observations, applies matched filtering and explores approximate binary parameters.

## Project Objectives

1. Acquire and inspect publicly available LIGO strain data.
2. Preprocess detector signals using filtering and whitening.
3. Investigate the signal using time-domain plots and Q-transforms.
4. Extract and compare dominant-frequency evolution.
5. Estimate the relative arrival-time difference between detectors.
6. Apply matched filtering using theoretical gravitational-wave templates.
7. Explore approximate chirp masses using inspiral fitting and template scans.
8. Examine residuals after subtracting fitted waveforms.

## Current Scope

This is an exploratory undergraduate computational astrophysics project. Its main purpose is to understand gravitational-wave data analysis techniques and their physical interpretation.

The parameter scans are simplified investigations. They are not intended to replace a full Bayesian parameter-estimation analysis.

## Data Source

- **Event:** GW150914
- **GPS reference time:** 1126259462.4
- **Sampling frequency:** 4096 Hz
- **Data duration:** 32 seconds
- **Number of samples:** 131072 per detector
- **Detectors:** H1 and L1

Data source: [Gravitational Wave Open Science Center (GWOSC)](https://gwosc.org/)

## Software and Dependencies

| Package | Purpose |
|---|---|
| NumPy | Numerical computation |
| SciPy | Scientific computing and signal processing |
| Matplotlib | Data visualisation |
| GWpy | Gravitational-wave data analysis |
| GWOSC | Access to public gravitational-wave data |
| PyCBC | Matched filtering and waveform generation |
| Astropy | Astronomy and physical units |
| h5py | HDF5 data handling |
| JupyterLab | Interactive notebooks |

### Reproducibility and Environment Verification

The project dependencies were installed and tested in a clean Python virtual environment.

**Tested environment:**
- Python 3.14.5
- GWpy 4.2.0
- PyCBC 2.12.1
- NumPy 2.4.5
- SciPy 1.17.1
- Matplotlib 3.10.9
- Astropy 7.2.0
- GWOSC 0.8.3
- h5py 3.16.0
- JupyterLab 4.5.7

**Verification performed:**
- Successful import of all major scientific dependencies.
- Successful generation of an IMRPhenomD waveform using PyCBC.
- Successful creation of a GWpy TimeSeries.
- Successful access to the original GW150914 HDF5 strain dataset.
- Successful construction of a calibrated GWpy TimeSeries from the HDF5 strain samples.
- Successful dependency consistency check using `pip check`.

**HDF5 compatibility note:** The standard GWpy HDF5 reader encountered a metadata compatibility issue with the `Npoints` attribute in the supplied data file. The strain samples and timing metadata were therefore loaded explicitly using h5py and passed to GWpy. The original data file was not modified.

These checks verify the core environment and data-loading operations. They do not constitute a complete independent rerun of every notebook.

## Installation

Clone the repository:

```bash
git remote add origin https://github.com/satyanarayana-astro/LIGO-Gravitational-Wave-Analysis.git
cd LIGO-Gravitational-Wave-Analysis
```

Create and activate a virtual environment:

```bash
python -m venv .venv
```

macOS/Linux:

```bash
source .venv/bin/activate
```

Windows:

```bash
.venv\Scripts\activate
```

Install the project dependencies:

```bash
python -m pip install --upgrade pip
pip install -r requirements-project.txt
```

Launch JupyterLab:

```bash
jupyter lab
```

## Analysis Workflow

The project is organised into four main notebooks.

### 1. Physics and Toy Waveforms

`01_physics_and_toy_waveforms.ipynb`

- Introduction to gravitational-wave physics.
- Binary inspiral and merger concepts.
- Construction of simplified gravitational-wave waveforms.
- Exploration of chirp behaviour.

### 2. LIGO Data Cleaning and Preprocessing

`02_ligo_data_cleaning_clean.ipynb`

- Loading detector strain data.
- Inspecting the time series.
- Filtering and whitening.
- Comparing H1 and L1 detector data.
- Preliminary timing analysis.

### 3. Time-Frequency Analysis

`03_ligo_analysis_clean.ipynb`

- Q-transform analysis.
- Time-frequency visualisation.
- Dominant-frequency ridge extraction.
- Comparison of frequency evolution between detectors.
- Investigation of inter-detector timing.

### 4. Template Matching and Parameter Exploration

`04_template_checks_clean.ipynb`

- Generating theoretical waveforms using PyCBC.
- Applying matched filtering.
- Examining matched-filter signal-to-noise ratios.
- Exploring equal-mass binary templates.
- Investigating approximate chirp masses.
- Comparing waveform residuals.

## Analysis Pipeline

The overall analysis follows this sequence:

1. Understand the physics of binary black hole mergers.
2. Obtain and inspect public LIGO strain data.
3. Clean and whiten the detector signals.
4. Investigate time-frequency structure.
5. Extract and compare frequency evolution.
6. Generate theoretical waveform templates.
7. Apply matched filtering.
8. Explore binary parameters using simplified scans.
9. Examine residuals and scientific limitations.

## Numerical Results

### Matched Filtering

Using an IMRPhenomD trial waveform with equal component masses of 36 solar masses:

| Detector | Peak SNR |
|---|---:|
| H1 | 19.34 |
| L1 | 13.95 |

### Refined Equal-Mass Template Scan

| Detector | Best component mass | Chirp mass | Maximum SNR |
|---|---:|---:|---:|
| H1 | 36.50 M☉ | 31.78 M☉ | 19.396 |
| L1 | 35.50 M☉ | 30.90 M☉ | 13.976 |

### Inter-Detector Timing

Across the equal-mass template bank from 25+25 to 45+45 solar masses:

| Quantity | Result |
|---|---:|
| Mean delay | 7.034 ms |
| Median delay | 7.080 ms |
| Standard deviation | 0.194 ms |
| Minimum delay | 6.836 ms |
| Maximum delay | 7.568 ms |

### Inspiral Chirp-Mass Fitting

Using a leading-order inspiral frequency model over the 40–180 Hz interval:

| Detector | Approximate chirp mass |
|---|---:|
| H1 | 31.42 M☉ |
| L1 | 30.70 M☉ |

### Template Residual Analysis

The exploratory template-subtraction analysis showed reductions in residual RMS:

- H1: approximately 66.6%.
- L1: approximately 57.9%.

These values describe the selected analysis window and processing procedure; they are not formal goodness-of-fit measurements.

## Scientific Limitations

The following limitations are important when interpreting the results:

- The template scan considers equal-mass binaries and does not explore the full mass-ratio parameter space.
- Spin parameters are not comprehensively explored.
- The inspiral chirp-mass model uses a leading-order approximation and is sensitive to the selected fitting interval.
- The matched-filter results are based on simplified template searches, not a complete parameter-estimation framework.
- The reported SNR values are not false-alarm probabilities or formal detection significances.
- The detector timing comparison is not a complete sky-localisation analysis.
- Template subtraction and residual analysis depend on the signal-processing choices.

Therefore, the reported chirp masses should be treated as exploratory estimates rather than precise measurements.

## Figure Gallery

The following figures illustrate the main stages of the GW150914 analysis.

### 1. Data and Detector Noise

![Aligned detector strain](figures/01_data_and_noise/GW150914_H1_L1_aligned.png)

![Noise ASD](figures/01_data_and_noise/GW150914_noise_ASD.png)

### 2. Time-Frequency Analysis

![H1 Q-transform](figures/02_time_frequency/GW150914_H1_qtransform.png)

![L1 Q-transform](figures/02_time_frequency/GW150914_L1_qtransform.png)

![Q-transform comparison](figures/02_time_frequency/GW150914_qtransform_comparison.png)

![Frequency ridge](figures/02_time_frequency/GW150914_frequency_ridge.png)

![Aligned frequency tracks](figures/02_time_frequency/GW150914_aligned_frequency_tracks.png)

![Frequency residual](figures/02_time_frequency/GW150914_frequency_residual.png)

![Frequency points](figures/02_time_frequency/GW150914_frequency_points.png)

### 3. Inter-Detector Timing

![Delay versus mass](figures/03_timing/GW150914_delay_vs_mass.png)

### 4. Matched Filtering

![Matched-filter SNR](figures/04_matched_filtering/GW150914_matched_filter_SNR.png)

![Template residual](figures/04_matched_filtering/GW150914_template_residual.png)

![Final residual comparison](figures/04_matched_filtering/GW150914_final_residual_comparison.png)

![Unshifted merger comparison](figures/04_matched_filtering/GW150914_merger_unshifted.png)

### 5. Parameter Exploration

![Inspiral fit](figures/05_parameter_estimation/GW150914_inspiral_fit.png)

![Mass search](figures/05_parameter_estimation/GW150914_mass_search.png)

![Mass template scan](figures/05_parameter_estimation/GW150914_mass_template_scan.png)

![Refined mass scan](figures/05_parameter_estimation/GW150914_refined_mass_scan.png)

![Refined SNR scan](figures/05_parameter_estimation/refined_mass_scan.png)

## Repository Structure

```text
GW150914/
│
├── 01_physics_and_toy_waveforms.ipynb
├── 02_ligo_data_cleaning_clean.ipynb
├── 03_ligo_analysis_clean.ipynb
├── 04_template_checks_clean.ipynb
│
├── H1_GW150914.hdf5
├── requirements-project.txt
│
├── figures/
│   ├── 01_data_and_noise/
│   ├── 02_time_frequency/
│   ├── 03_timing/
│   ├── 04_matched_filtering/
│   ├── 05_parameter_estimation/
│   └── FIGURE_INDEX.md
│
└── README.md
```

## Future Improvements

Possible extensions of this project include:

- Exploring unequal-mass binary systems.
- Investigating the effects of component spins on waveform morphology.
- Comparing different waveform approximants.
- Improving noise characterisation and transient-noise handling.
- Performing Bayesian parameter estimation using Bilby or other gravitational-wave inference tools.
- Investigating detector response and sky localisation.
- Comparing the simplified results with published GW150914 parameter estimates.

## References and Resources

1. B. P. Abbott et al. (LIGO Scientific Collaboration and Virgo Collaboration), **Observation of Gravitational Waves from a Binary Black Hole Merger**, *Physical Review Letters*, 116, 061102 (2016).  
   https://doi.org/10.1103/PhysRevLett.116.061102

2. Gravitational Wave Open Science Center (GWOSC).  
   https://gwosc.org/

3. GWpy Documentation.  
   https://gwpy.github.io/docs/

4. PyCBC Documentation.  
   https://pycbc.org/pycbc/latest/html/

5. LIGO Open Science Center Tutorials.  
   https://gwosc.org/tutorials/

---

**Project status:** Core data analysis, matched filtering, exploratory parameter scans, figure organisation and notebook organisation completed. Documentation and final repository validation are the remaining tasks.
