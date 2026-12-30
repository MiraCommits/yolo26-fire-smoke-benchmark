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

Datasets, benchmark videos, model weights, outputs, and reports are local assets and are excluded from Git. Provide the required data and benchmark inputs locally before running the relevant notebooks.
