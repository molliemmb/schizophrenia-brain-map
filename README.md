# Mapping Schizophrenia in the Brain

**Programming for Psychologists (2026/2027), VU Amsterdam**

Author: Anna Kouroukouni\
Course coordination: Matthias Nau\
Teaching assistance: Anna van Harmelen & Camilla U. Enwereuzor\
Date: Dec 05, 2026\
Data source: [Neurosynth: schizophrenia](https://neurosynth.org/analyses/terms/schizophrenia/)

## About the project
In this project, I visualize which brain regions are most consistently associated with schizophrenia across neuroimaging studies, using a meta-analysis map from Neurosynth. The map is shown on top of an anatomical brain scan, so that the associated regions can be located in the brain. I also look at how strong these associations are by plotting a histogram of the positive values in the map.

## Contents of this repository
| File | What it is |
|---|---|
| `schizophrenia_visualization.ipynb` | The Jupyter notebook with all the code, explanations and figures of the project |
| `schizophrenia_uniformity-test_z_FDR_0.01.nii.gz` | The schizophrenia map from Neurosynth (uniformity test, corrected with FDR 0.01), which shows the brain regions associated with schizophrenia |
| `anatomical.nii.gz` | The anatomical brain scan from Neurosynth, used as the background for the brain figure |
| `Screenshot 2026-12-07 215220.png` | Screenshot of my pull request with a code review for a classmate's repository (molliemmb/Fmri-visualization) |
| `README.md` | This file, which describes the project |

## Python packages used
- `os` and `glob` (built into Python): to find the data files automatically
- `nilearn`: to visualize the schizophrenia map on top of the anatomical scan
- `nibabel`: to load the MRI file and read its values
- `matplotlib`: to plot the histogram

The code was run in a conda environment (`schizo_env`) with Python 3.12.

## How to run the notebook
Download or clone this repository, keep all files in the same folder, and open the notebook in an environment where the packages above are installed. The notebook finds the MRI files automatically, so no file paths need to be changed.
