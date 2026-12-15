<h1 align="center">Filter Raw MEG/EEG Data</h1>

<p align="center">
  Band-pass, high-pass or low-pass filters raw MEG/EEG data with MNE-Python Raw.filter, optionally adding notch filters, and reports the filter response and PSD.
</p>

<p align="center">
  <a href="https://github.com/brainlife/abcd-spec"><img src="https://img.shields.io/badge/ABCD_Spec-v1.1-green.svg" alt="ABCD Spec v1.1"></a>
  <a href="https://doi.org/10.25663/brainlife.app.757"><img src="https://img.shields.io/badge/Brainlife-brainlife.app.757-blue.svg" alt="Run on brainlife.io"></a>
  <a href="license.txt"><img src="https://img.shields.io/badge/License-AGPL--3.0-lightgrey.svg" alt="License"></a>
</p>

## At a glance

<!-- brainlife-app:begin (generated from the App manifest; edit the manifest, not this block) -->

> **Band-pass, high-pass or low-pass filters raw MEG/EEG data with MNE-Python Raw.filter, optionally adding notch filters, and reports the filter response and PSD.**

Applies `mne.io.Raw.filter` (FIR or IIR) with the chosen cut-offs and, if notch frequencies are given, `mne.io.Raw.notch_filter` (applied first) to remove line noise and harmonics. Saves the filtered raw data, a filter frequency-response plot, a PSD plot of the filtered data and an HTML report comparing original and filtered data; `product.json` summarises both recordings and shows the two plots. Use it early in MEG/EEG preprocessing; leave `l_freq` empty for a low-pass only or `h_freq` empty for a high-pass only. It needs a continuous raw `.fif` recording.

| | |
|---|---|
| **Inputs** | `neuro/meeg/mne/raw` |
| **Outputs** | `neuro/meeg/mne/raw` · `report/html` |
| **Container** | `brainlifemeeg/mne:1.12.1` |
| **Resources** | 4 CPUs · 20 GB memory · 2 h walltime |
| **Run it** | [doi.org/10.25663/brainlife.app.757](https://doi.org/10.25663/brainlife.app.757) |

#### Inputs

| Input | Datatype | Required | Description |
|---|---|---|---|
| `mne` | `neuro/meeg/mne/raw` | yes | Continuous MEG/EEG recording to filter (raw `.fif`). |

#### Outputs

| Output | Datatype | Description |
|---|---|---|
| `out_dir` | `neuro/meeg/mne/raw` (tag `filt-raw`) | Filtered raw data (`raw.fif`). |
| `out_figs` | — | Filter frequency-response plot (`filter_response.png`) and PSD of the filtered data (`psd.png`); not archived, shown in `product.json`. |
| `out_report` | `report/html` | HTML report comparing original and filtered data (`report.html`). |

<details>
<summary><b>Parameters</b> (14)</summary>

| Parameter | Type | Default | Description |
|---|---|---|---|
| `l_freq` | number | `required` | Lower pass-band edge (Hz) of the band-pass. Blank (`None`) means no lower edge, so the data are only low-passed. |
| `h_freq` | number | `required` | Upper pass-band edge (Hz) of the band-pass. Blank (`None`) means no upper edge, so the data are only high-passed. |
| `notch` | string | `required` | Comma-separated list of integer frequencies (Hz) to remove with a separate notch filter, applied before the band-pass. Blank skips notch filtering. |
| `picks` | string | `required` | Channels to filter, passed to MNE as given: a channel type (e.g. `eeg`), a channel name, `all` or `data`. Blank picks all data channels. A comma-separated list is not parsed and is rejected by MNE. |
| `filter_length` | string | `required` | Length of the FIR filter: `auto` (chosen from the transition bandwidths) or a duration such as `10s` or `5500ms`. Only used when `method` is `fir`. A blank value is rejected by MNE (`TypeError`) when `method` is `fir`. |
| `l_trans_bandwidth` | string | `required` | Transition bandwidth at the low cut-off: `auto` (chosen from `l_freq`). Only used when `method` is `fir`. A numeric string such as `"0.5"` is rejected by MNE; a blank value is too (`TypeError`) when `method` is `fir`. |
| `h_trans_bandwidth` | string | `required` | Transition bandwidth at the high cut-off: `auto` (chosen from `h_freq`). Only used when `method` is `fir`. A numeric string such as `"3"` is rejected by MNE; a blank value is too (`TypeError`) when `method` is `fir`. |
| `method` | string | `required` | Filter implementation: `fir` (overlap-add FIR) or `iir` (forward-backward IIR via `filtfilt`). A blank value is rejected by MNE (`TypeError`). |
| `iir_params` | string | `required` | Parameters for IIR filtering, only used when `method` is `iir`; blank uses MNE's default 4th-order Butterworth (see `mne.filter.construct_iir_filter()`). Passed to MNE as given, and MNE requires a dict, so leave it blank. |
| `phase` | string | `required` | FIR filter phase, only used when `method` is `fir`: `zero` (zero-phase, non-causal), `zero-double` (applied forward and backward, non-causal) or `minimum` (minimum-phase, causal). A blank value is rejected by MNE (`TypeError`). |
| `fir_window` | string | `required` | Window for the FIR design: `hamming`, `hann` or `blackman`. A blank value is rejected by MNE (`TypeError`). |
| `fir_design` | string | `required` | FIR design algorithm: `firwin` (`scipy.signal.firwin()`) or `firwin2` (`scipy.signal.firwin2()`). A blank value is rejected by MNE (`TypeError`). |
| `skip_by_annotation` | string | `('edge', 'bad_acq_skip')` | Annotation description prefixes: segments whose description starts with one of them are not filtered and their neighbours are filtered separately (see `mne.io.Raw.filter`). Give the prefixes separated by commas, optionally in brackets or parentheses and quotes, e.g. `edge, bad_acq_skip` or `('edge', 'bad_acq_skip')`. Blank or absent: `edge` and `bad_acq_skip` (the MNE default); `[]`: no segment is skipped. |
| `pad` | string | `required` | Padding mode for FIR filtering, only used when `method` is `fir`: any `numpy.pad()` mode, or `reflect_limited`. Blank passes `None` to MNE, which then pads with `edge`. |

</details>

<!-- brainlife-app:end -->

## Running the App

### On brainlife.io

1. Open the App at [doi.org/10.25663/brainlife.app.757](https://doi.org/10.25663/brainlife.app.757).
2. Select the input `mne`: a `neuro/meeg/mne/raw` dataset from your project.
3. Set the pass-band edges `l_freq` and `h_freq`, optionally the `notch` frequencies, and any of the advanced filter parameters.
4. Press **Execute**.
5. The filtered raw data (`raw.fif`) and the HTML report (`report.html`) are saved to your project; the figures are shown on the process page.

### Locally

You need Singularity/Apptainer, which pulls the image `brainlifemeeg/mne:1.12.1` named in `main`.

1. Clone the App with its `brainlife_utils` submodule:

   ```bash
   git clone --branch v1.0 --recurse-submodules https://github.com/BrainlifeMEEG/filter-raw.git
   cd filter-raw
   ```

2. Create a `config.json` with the input path and the parameters:

   ```bash
   cat > config.json <<'EOF'
   {
       "mne": "/path/to/sub-01_task-example_raw.fif",
       "l_freq": 1,
       "h_freq": 50,
       "notch": "50, 100, 150, 200",
       "picks": "",
       "filter_length": "auto",
       "l_trans_bandwidth": "auto",
       "h_trans_bandwidth": "auto",
       "method": "fir",
       "iir_params": "",
       "phase": "zero",
       "fir_window": "hamming",
       "fir_design": "firwin",
       "skip_by_annotation": "('edge', 'bad_acq_skip')",
       "pad": "reflect_limited"
   }
   EOF
   ```

3. Run the App:

   ```bash
   ./main
   ```

   The results are written to `out_dir/`, `out_figs/` and `out_report/`, and `product.json` is written to the current directory.

## Configuration Parameters

The input path is the config key `mne` (a raw `.fif` file); a missing or blank `mne` stops the App with an error message in `product.json`. The other keys are the filter parameters below. The App reads every one of them except `skip_by_annotation` directly, so each of those must be present in `config.json` (an absent key raises a `KeyError`; an absent `skip_by_annotation` behaves like a blank one), and `load_config()` converts blank strings to `None` before use; the `config.json` shipped with the App holds example values, not defaults. A blank value works for `l_freq`, `h_freq`, `picks`, `notch`, `iir_params` and `pad`. A blank `skip_by_annotation` selects the default `edge`, `bad_acq_skip`. For `method`, `phase`, `fir_window` and `fir_design`, MNE rejects `None` with a `TypeError`, and so it does for `filter_length`, `l_trans_bandwidth` and `h_trans_bandwidth` when `method` is `fir`, so a value must be given.

| key | type | default | description |
|---|---|---|---|
| `l_freq` | number | `required` | Lower pass-band edge (Hz) of the band-pass. Blank (`None`) means no lower edge, so the data are only low-passed. |
| `h_freq` | number | `required` | Upper pass-band edge (Hz) of the band-pass. Blank (`None`) means no upper edge, so the data are only high-passed. |
| `notch` | string | `required` | Comma-separated list of integer frequencies (Hz) to remove with a separate notch filter, applied before the band-pass. Blank skips notch filtering. |
| `picks` | string | `required` | Channels to filter, passed to MNE as given: a channel type (e.g. `eeg`), a channel name, `all` or `data`. Blank picks all data channels. A comma-separated list is not parsed and is rejected by MNE. |
| `filter_length` | string | `required` | Length of the FIR filter: `auto` (chosen from the transition bandwidths) or a duration such as `10s` or `5500ms`. Only used when `method` is `fir`. A blank value is rejected by MNE (`TypeError`) when `method` is `fir`. |
| `l_trans_bandwidth` | string | `required` | Transition bandwidth at the low cut-off: `auto` (chosen from `l_freq`). Only used when `method` is `fir`. A numeric string such as `"0.5"` is rejected by MNE; a blank value is too (`TypeError`) when `method` is `fir`. |
| `h_trans_bandwidth` | string | `required` | Transition bandwidth at the high cut-off: `auto` (chosen from `h_freq`). Only used when `method` is `fir`. A numeric string such as `"3"` is rejected by MNE; a blank value is too (`TypeError`) when `method` is `fir`. |
| `method` | string | `required` | Filter implementation: `fir` (overlap-add FIR) or `iir` (forward-backward IIR via `filtfilt`). A blank value is rejected by MNE (`TypeError`). |
| `iir_params` | string | `required` | Parameters for IIR filtering, only used when `method` is `iir`; blank uses MNE's default 4th-order Butterworth (see `mne.filter.construct_iir_filter()`). Passed to MNE as given, and MNE requires a dict, so leave it blank. |
| `phase` | string | `required` | FIR filter phase, only used when `method` is `fir`: `zero` (zero-phase, non-causal), `zero-double` (applied forward and backward, non-causal) or `minimum` (minimum-phase, causal). A blank value is rejected by MNE (`TypeError`). |
| `fir_window` | string | `required` | Window for the FIR design: `hamming`, `hann` or `blackman`. A blank value is rejected by MNE (`TypeError`). |
| `fir_design` | string | `required` | FIR design algorithm: `firwin` (`scipy.signal.firwin()`) or `firwin2` (`scipy.signal.firwin2()`). A blank value is rejected by MNE (`TypeError`). |
| `skip_by_annotation` | string | `('edge', 'bad_acq_skip')` | Annotation description prefixes: segments whose description starts with one of them are not filtered and their neighbours are filtered separately (see `mne.io.Raw.filter`). Give the prefixes separated by commas, optionally in brackets or parentheses and quotes, e.g. `edge, bad_acq_skip` or `('edge', 'bad_acq_skip')`. Blank or absent: `edge` and `bad_acq_skip` (the MNE default); `[]`: no segment is skipped. |
| `pad` | string | `required` | Padding mode for FIR filtering, only used when `method` is `fir`: any `numpy.pad()` mode, or `reflect_limited`. Blank passes `None` to MNE, which then pads with `edge`. |

## Technical Details

### Filter Implementation

- **FIR filters**: use overlap-add FFT-based filtering for efficiency. Zero-phase filtering is applied by default, which requires extra memory and computation but provides symmetric spectral characteristics.
- **IIR filters**: use forward-backward filtering (`filtfilt`) to achieve a zero-phase response. Risk of filter instability with extreme parameters.

### Notch Filtering

When specified, notch filtering is applied as a separate step before band-pass filtering. Frequencies are parsed from the comma-separated list and converted to integers. The filter response plot shows the band-pass filter only.

### Power Spectral Density (PSD)

The report includes PSD calculations for both original and filtered data to visualize the effect of filtering in the frequency domain. `out_figs/psd.png` shows the PSD of the filtered data, excluding bad channels.

### Report Generation

Uses the MNE-Python `Report` class to create an interactive HTML report (`out_report/report.html`) with:

- a figure titled "Filter Response" (the frequency response of the band-pass filter, also saved as `out_figs/filter_response.png` and shown in `product.json`);
- the original data summary and PSD;
- the filtered data summary and PSD.

## Citing

If you use this App, please cite it, the software it builds on and brainlife.io:

- Filter Raw MEG/EEG Data. brainlife.io App. [doi:10.25663/brainlife.app.757](https://doi.org/10.25663/brainlife.app.757)
- Gramfort A, et al. MEG and EEG data analysis with MNE-Python. Front Neurosci 7(267):1-13 (2013). [doi:10.3389/fnins.2013.00267](https://doi.org/10.3389/fnins.2013.00267)
- Hayashi S, Caron BA, Heinsfeld AS, et al. brainlife.io: a decentralized and open-source cloud platform to support neuroscience research. *Nature Methods* 21:809–813 (2024). [doi:10.1038/s41592-024-02237-2](https://doi.org/10.1038/s41592-024-02237-2)
- Avesani P, McPherson B, Hayashi S, et al. The open diffusion data derivatives, brain data upcycling via integrated publishing of derivatives and reproducible open cloud services. *Scientific Data* 6:69 (2019). [doi:10.1038/s41597-019-0073-y](https://doi.org/10.1038/s41597-019-0073-y)

## Authors

- Maximilien Chaumon (https://github.com/dnacombo)
- Guiomar Niso (https://github.com/guiomar)

## Funding

[![Wellcome-226486/Z/22/Z](https://img.shields.io/badge/Wellcome-226486%2FZ%2F22%2FZ-purple.svg)](https://wellcome.org/)
[![NIH-NINDS-U24NS140384](https://img.shields.io/badge/NIH_NINDS-U24NS140384-green.svg)](https://reporter.nih.gov/project-details/11261037)
[![NIH-NINDS-UM1NS132207](https://img.shields.io/badge/NIH_NINDS-UM1NS132207-green.svg)](https://reporter.nih.gov/project-details/11411328)
[![NIH-NIBIB-R01EB029272](https://img.shields.io/badge/NIH_NIBIB-R01EB029272-green.svg)](https://reporter.nih.gov/project-details/10262925)
[![NIH-NIBIB-R01EB030896](https://img.shields.io/badge/NIH_NIBIB-R01EB030896-green.svg)](https://reporter.nih.gov/project-details/10428625)
[![NIH-NIMH-R01MH126699](https://img.shields.io/badge/NIH_NIMH-R01MH126699-green.svg)](https://reporter.nih.gov/project-details/10460628)
[![NIH-NIDCD-R01DC020088](https://img.shields.io/badge/NIH_NIDCD-R01DC020088-green.svg)](https://reporter.nih.gov/project-details/11140284)
[![NSF-BCS-1734853](https://img.shields.io/badge/NSF_BCS-1734853-blue.svg)](https://www.nsf.gov/awardsearch/showAward?AWD_ID=1734853)
[![NSF-BCS-2203524](https://img.shields.io/badge/NSF_BCS-2203524-blue.svg)](https://www.nsf.gov/awardsearch/showAward?AWD_ID=2203524)
[![NSF-IIS-1636893](https://img.shields.io/badge/NSF_IIS-1636893-blue.svg)](https://www.nsf.gov/awardsearch/showAward?AWD_ID=1636893)
[![NSF-OAC-2148729](https://img.shields.io/badge/NSF_OAC-2148729-blue.svg)](https://www.nsf.gov/awardsearch/showAward?AWD_ID=2148729)
[![NSF-IIS-1912270](https://img.shields.io/badge/NSF_IIS-1912270-blue.svg)](https://www.nsf.gov/awardsearch/showAward?AWD_ID=1912270)
[![NSF-IIS-2148700](https://img.shields.io/badge/NSF_IIS-2148700-blue.svg)](https://www.nsf.gov/awardsearch/showAward?AWD_ID=2148700)
[![NSF-OAC-1916518](https://img.shields.io/badge/NSF_OAC-1916518-blue.svg)](https://www.nsf.gov/awardsearch/showAward?AWD_ID=1916518)
[![ANR-20-NEUC-0004](https://img.shields.io/badge/ANR-20--NEUC--0004-orange.svg)](https://anr.fr/Project-ANR-20-NEUC-0004/)

<sub>brainlife.io, which runs this App, is publicly funded by Wellcome, the U.S. National Institutes of Health and the U.S. National Science Foundation; acknowledging that support helps keep it running. These Apps were also supported by the French Agence Nationale de la Recherche (ANR-20-NEUC-0004).</sub>

## License

Copyright (c) 2026 MEEG Brainlife team. Licensed under AGPL-3.0, see [license.txt](license.txt).
