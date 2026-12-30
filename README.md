# YOLO26 Fire and Smoke Benchmark

This repository contains the notebooks and Python dependencies for preparing a fire-and-smoke detection dataset and running model training, evaluation, and benchmark workflows with Ultralytics YOLO26.

## Project workflow

Run the notebooks in order:

1. `notebooks/01_data_preparation.ipynb` - prepare and validate source data.
2. `notebooks/02_dataset_merge.ipynb` - clean and merge datasets.
3. `notebooks/03_training.ipynb` - train the detector.
4. `notebooks/04_evaluation.ipynb` - evaluate the trained model.
5. `notebooks/05_benchmark_preparation.ipynb` - prepare benchmark inputs.
6. `notebooks/06_benchmark_inference.ipynb` - run inference on benchmark inputs.
7. `notebooks/07_benchmark_evaluation.ipynb` - evaluate benchmark results.

## Setup

Use Python with a virtual environment, then install the pinned dependencies:

```bash
python -m venv .venv
```

Activate the environment and run:

```bash
python -m pip install -r requirements.txt
python -m pip install jupyter
jupyter lab
```

Open the notebooks from the Jupyter interface. Dataset locations and available compute resources may need to be configured for your environment.

## Data and generated files

Datasets, benchmark videos, model weights, outputs, and reports are excluded from Git. Download the dataset and benchmark inputs from the [data-v1 GitHub Release](https://github.com/MiraCommits/yolo26-fire-smoke-benchmark/releases/tag/data-v1).

Download all eight `dataset-part-*.zip` assets and extract each into the project root. The large source archive `data/raw/dfire_04/archive.zip` is split into two `.part` files; download both and reassemble it on Windows with:

```cmd
copy /b dfire-archive.zip.part01+dfire-archive.zip.part02 data\raw\dfire_04\archive.zip
```
