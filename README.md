# LineageNet Notebooks

This repository contains Jupyter notebooks for reproducing and exploring LineageNet in both static and evolving lineage tracing settings.

## Contents

- `LineageNet_LARRY_D2_D4.ipynb`
  Reproduces the static setting analysis for the D2 to D4 dataset.

- `LineageNet_LARRY_D4_D6.ipynb`
  Reproduces the static setting analysis for the D4 to D6 dataset.

- `LineageNet_Darlin.ipynb`
  Reproduces the evolving setting analysis on the DARLIN dataset.

## Overview

LineageNet is designed to learn lineage relationships from single-cell data and barcode information.  
These notebooks provide example workflows for:

- data loading and preprocessing
- model training or inference
- pairwise lineage evaluation
- downstream analysis and visualization

## Requirements

Recommended environment:

- Python 3.10 or later
- Jupyter Notebook or JupyterLab

Main Python packages may include:

- numpy
- pandas
- scanpy
- anndata
- matplotlib
- seaborn
- scikit-learn
- torch

Please install any additional dependencies required by the notebooks before running them.

## Data

The notebooks expect access to the corresponding processed datasets.  
Please place the input data in the paths specified inside each notebook, or update the file paths to match your local environment.

If you plan to make this repository public, make sure no private or system-specific paths remain in the notebooks.

## Usage

1. Clone the repository.
2. Install the required dependencies.
3. Open Jupyter Notebook or JupyterLab.
4. Run the notebook of interest cell by cell.

## Notes

- The static notebooks correspond to fixed time interval analyses.
- The DARLIN notebook corresponds to the evolving setting.
- For reproducibility, we recommend setting random seeds consistently.

## Citation

If you use this repository, please cite the associated LineageNet work.

## Contact

For questions or feedback, please open an issue on GitHub.
