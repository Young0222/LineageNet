# LineageNet

🧬 A notebook-based release for running LineageNet on static and evolving lineage tracing datasets.

This folder contains the main Jupyter notebooks used to run the LineageNet workflow on the datasets used in our study. If you want to inspect the pipeline, train the model, and generate the main analysis outputs, this is the place to start.

## 📦 What Is Included

This release focuses on three notebook entry points:

- `LineageNet_LARRY_D2_D4.ipynb`
  Static lineage analysis on the LARRY Day 2 to Day 4 setting.

- `LineageNet_LARRY_D4_D6.ipynb`
  Static lineage analysis on the LARRY Day 4 to Day 6 setting.

- `LineageNet_Darlin.ipynb`
  Evolving lineage analysis on the DARLIN dataset.

## 🗺️ Project Map

LineageNet is used here in two settings:

- `Static setting`
  The model analyzes fixed time-interval data and learns lineage-aware representations for downstream prediction and interpretation.

- `Evolving setting`
  The model works on same-timepoint supervision and predicts lineage relationships in a dynamic setting.

## 📁 Suggested Folder Layout

Please place the notebooks and data files under `Github_codes/` in a layout like this:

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

## 💾 Data Files

The input datasets are too large to store directly in this repository. They can be downloaded here:

[Google Drive data link]\([https://drive.google.com/file/d/1KhkJQ5LzcRK81h9PFgV2uEeXUmzLYa2p/view?usp=sharing](https://drive.google.com/file/d/1KhkJQ5LzcRK81h9PFgV2uEeXUmzLYa2p/view?usp=sharing))\

After downloading, place the files into the folder structure shown above.

## 📘 Notebook Inputs

### `LineageNet_LARRY_D2_D4.ipynb`

Reads:

- `./Results_LarryD2_D4/data_pre_raw_manifold.h5ad`
- `./Results_LarryD2_D4/data_pos_raw_manifold.h5ad`

### `LineageNet_LARRY_D4_D6.ipynb`

Reads:

- `./Results_LarryD4_D6/data_pre_raw_manifold.h5ad`
- `./Results_LarryD4_D6/data_pos_raw_manifold.h5ad`

### `LineageNet_Darlin.ipynb`

Reads:

- `./Li_2023_Cell.h5ad`

If your local file layout is different, update the corresponding path cells in the notebooks before running.

## ⚙️ Environment

Recommended setup:

- Python 3.10 or later
- Jupyter Notebook or JupyterLab

Typical Python packages:

- `numpy`
- `pandas`
- `scanpy`
- `anndata`
- `matplotlib`
- `seaborn`
- `scikit-learn`
- `torch`

Example setup:

```bash
conda create -n lineagenet python=3.10
conda activate lineagenet
pip install notebook jupyterlab numpy pandas scanpy anndata matplotlib seaborn scikit-learn torch
```

Some notebook cells may require extra packages depending on your local environment.

## 🚀 How To Run

✨ Pick the notebook that matches the dataset you want to analyze.

1. Open Jupyter Notebook or JupyterLab.
2. Launch one of the notebooks.
3. Run the cells from top to bottom.

The notebooks can be used independently:

1. `LineageNet_LARRY_D2_D4.ipynb`
2. `LineageNet_LARRY_D4_D6.ipynb`
3. `LineageNet_Darlin.ipynb`

## 📊 What You Can Expect

Depending on the notebook, outputs may include:

- pairwise lineage prediction results
- training and evaluation summaries
- coupling or similarity matrices
- figures for static and evolving analyses
- intermediate tables for downstream interpretation

## ⏱️ Notes On Runtime

Runtime depends on dataset size and hardware.

- CPU can work for inspection and lighter runs
- GPU is recommended for faster training
- preprocessing and model-training cells usually take longer than plotting cells
