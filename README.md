# LineageNet Reproducibility Notebooks

This repository provides Jupyter notebooks for reproducing the main LineageNet analyses in static and evolving lineage tracing settings.

The material is organized for reviewer-friendly reproduction. The focus is on making the workflow easy to inspect, run, and verify.

## Repository Contents

- `LineageNet_LARRY_D2_D4.ipynb`  
  Reproduces the static-setting analysis for the LARRY D2 to D4 dataset.

- `LineageNet_LARRY_D4_D6.ipynb`  
  Reproduces the static-setting analysis for the LARRY D4 to D6 dataset.

- `LineageNet_Darlin.ipynb`  
  Reproduces the evolving-setting analysis on the DARLIN dataset.

## Purpose

These notebooks demonstrate how LineageNet is applied in two settings:

- static lineage analysis across fixed time intervals
- evolving lineage analysis with same-timepoint pair supervision

The notebooks are intended to be run directly in Jupyter Notebook or JupyterLab.

## Environment

Recommended setup:

- Python 3.10 or later
- Jupyter Notebook or JupyterLab

Typical dependencies include:

- `numpy`
- `pandas`
- `scanpy`
- `anndata`
- `matplotlib`
- `seaborn`
- `scikit-learn`
- `torch`

Example environment setup:

```bash
conda create -n lineagenet_review python=3.10
conda activate lineagenet_review
pip install notebook jupyterlab numpy pandas scanpy anndata matplotlib seaborn scikit-learn torch
```

Please also install any additional packages required by individual notebook cells.

## Data Access

Because the input datasets are too large for direct storage in this GitHub repository, they are hosted in a shared Google Drive folder:

`https://drive.google.com/file/d/1KhkJQ5LzcRK81h9PFgV2uEeXUmzLYa2p/view?usp=sharing`

Please download the data from the Google Drive folder and place the files under `Github_codes/` using the layout shown below.

## Data Layout

A convenient local layout is:

```text
Github_codes/
├── README.md
├── LineageNet_LARRY_D2_D4.ipynb
├── LineageNet_LARRY_D4_D6.ipynb
├── LineageNet_Darlin.ipynb
├── Li_2023_Cell.h5ad
├── Results_LarryD2_D4/
│   ├── data_pre_raw_manifold.h5ad
│   └── data_pos_raw_manifold.h5ad
└── Results_LarryD4_D6/
    ├── data_pre_raw_manifold.h5ad
    └── data_pos_raw_manifold.h5ad
```

## Notebook Input Paths

### `LineageNet_LARRY_D2_D4.ipynb`

This notebook reads:

- `./Results_LarryD2_D4/data_pre_raw_manifold.h5ad`
- `./Results_LarryD2_D4/data_pos_raw_manifold.h5ad`

### `LineageNet_LARRY_D4_D6.ipynb`

This notebook reads:

- `./Results_LarryD4_D6/data_pre_raw_manifold.h5ad`
- `./Results_LarryD4_D6/data_pos_raw_manifold.h5ad`

### `LineageNet_Darlin.ipynb`

This notebook reads:

- `./Li_2023_Cell.h5ad`

If your local paths differ, please update the corresponding path variables in the notebooks before running them.

## Recommended Execution Order

Run the notebooks independently based on the analysis of interest:

1. `LineageNet_LARRY_D2_D4.ipynb`
2. `LineageNet_LARRY_D4_D6.ipynb`
3. `LineageNet_Darlin.ipynb`

Within each notebook, run cells from top to bottom.

## Expected Outputs

Depending on the notebook, the outputs may include:

- processed pairwise lineage predictions
- training or evaluation summaries
- coupling or similarity matrices
- figures for static or evolving analyses
- intermediate tables used for downstream interpretation

These outputs can be compared against the results reported in the submission.

## Notes on the Two Settings

### Static setting

The two LARRY notebooks analyze fixed time-interval datasets and use LineageNet to derive lineage structure for downstream interpretation.

### Evolving setting

The DARLIN notebook analyzes the evolving setting, where supervision is defined on same-timepoint cell pairs and evaluation is carried out on the corresponding pair-level prediction task.

## Runtime Considerations

Runtime depends on dataset size, hardware, and whether GPU acceleration is available.

In general:

- CPU execution is possible for inspection and smaller-scale runs
- GPU is recommended for faster model training
- preprocessing and model-related cells may take longer than plotting or export cells

## Reproducibility Notes

For more consistent reproduction:

- keep the random seed unchanged if a seed is provided
- run notebook cells in order
- avoid modifying preprocessing steps unless needed for path adaptation
- use consistent software versions when possible

## Troubleshooting

Common issues include:

- missing Python packages
- invalid local data paths
- version mismatch in `scanpy`, `anndata`, or `torch`
- insufficient memory for large intermediate objects

If a notebook fails because of a missing path, the simplest fix is usually to update the file locations in the corresponding data-loading cell.

If the Google Drive link does not open correctly, please make sure the shared folder permission allows access to anyone with the link.

## Scope

This repository is designed for notebook-based reproduction of the analyses. It is not intended to be a packaged software release or a standalone command-line toolkit.
