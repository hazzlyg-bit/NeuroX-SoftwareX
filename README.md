# NeuroX

**NeuroX** is a Python/Tkinter desktop application for processing, visualizing, and reporting quantitative results from **64-channel EEG** recordings exported by **Curry/Compumedics** as paired `.dat` (binary signals) and `.dap` (recording metadata) files.

> **Research software:** NeuroX provides descriptive EEG measurements and technical signal-quality indicators. It does **not** make medical diagnoses; results require expert interpretation.

## Components and versions

| Component | File | Version |
| --- | --- | --- |
| NeuroX graphical interface | `Interfaz_neuroX.py` | **v1.0** |
| EEG processing pipeline | `pipeline_eeg_completo.py` | **v2.0** |

These are component versions, **not yet an official Git release tag**. The repository contains the original application code described in the SoftwareX manuscript; do not replace it with experimental implementations without documenting the changes.

## Main functionality

- Load Curry/Compumedics EEG recordings using matching `.dat` and `.dap` files; read relevant recording metadata.
- Apply Butterworth filtering, a notch filter when supported by the sampling rate, windowed FastICA processing, and wavelet conditioning.
- Explore **five interactive visualizations**: filtered multichannel signals, filtered single-channel signals, FFT, frequency-band traces, and spectrograms.
- Quantify EEG spectral power using Welch PSD in the **delta (1–3 Hz), theta (3–8 Hz), alpha (8–12 Hz), and beta (12–30 Hz)** bands, with the 1–30 Hz reference interval.
- Examine scalp maps, band-power summaries, and frequency-band ratios.
- Review rule-based **technical** signal-quality flags and generate PDF reports.
- Reopen cached results without repeating the entire EEG processing workflow.

**Important reproducibility note:** In the original pipeline v2.0, Welch band powers are integrated with the trapezoidal rule over selected *discrete frequency bins*, **without exact-band-edge interpolation**. Consequently, the reported relative powers of the four bands may add up to **less than 100%**. Do not alter this behavior when reproducing the manuscript figures and results.

## Requirements

- Windows desktop environment is the documented development and test platform.
- **Python 3.13.9** was used for the documented implementation, with Tkinter available in the Python installation.
- Install project dependencies from `requirements.txt`. Exact tested package versions should be pinned and checked before public release.

## Installation and running from source

In a terminal (PowerShell on Windows), from the repository folder:

```powershell
python -m pip install -r requirements.txt
python Interfaz_neuroX.py
```

Alternatively, open `Interfaz_neuroX.py` in **Spyder** and run the script with the repository folder on the Python import path so it can import `pipeline_eeg_completo.py`.

Choose the EEG recording location through the graphical interface. Input files must include matching `.dat` and `.dap` names. The program can generate `CACHE/` and `INFORMES_NEUROX/` output directories under the selected recording base directory.

### Generating a Windows executable

The project has been packaged with PyInstaller, but building an executable requires testing the relevant build configuration and dependencies. This README does not assume that a working `NeuroX.spec` file is currently available in the repository.

## Data protection

**Do not upload participant EEG data or generated outputs to GitHub.** In particular, keep recording files, identifiable screenshots, cache contents, and participant reports out of commits. The `.gitignore` helps prevent common data files from being added but does not replace a manual review.

No identifiable EEG recordings are required to read this source code. The illustrative recording used in the associated manuscript is subject to the project's applicable ethical approvals and permissions.

## SoftwareX manuscript

**NeuroX: An integrated desktop application for quantitative EEG processing and automatic reporting** (manuscript in preparation).

The manuscript describes this original GUI v1.0 and pipeline v2.0. Formal agreement testing against Curry and clinical validation of the quality-screening criteria are **not claimed**.

## License and publication status

**Repository currently private; public release pending institutional authorization.** The software license and permission to publish the source code must be confirmed by **Universidad Simón Bolívar** before publication. **No license is granted by this README**; a license file will be added after authorization.

## Documentation and support

A 26-page Spanish user manual is available in this private repository: [NeuroX Manual_ES.pdf](NeuroX%20Manual_ES.pdf). Its figures and any participant-derived examples must be reviewed for publication permissions before the repository becomes public.

For questions, use the support contact identified in the accompanying SoftwareX manuscript.
