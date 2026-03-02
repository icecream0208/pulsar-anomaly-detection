# Pulsar Anomaly Detection (Gaussian Mixture Models)

This repository packages a Jupyter-based anomaly detection project for pulsar candidate screening.

## What This Project Does
- Loads and explores pulsar candidate data.
- Trains Gaussian/GMM-based anomaly detection models across multiple feature configurations.
- Selects models using validation ROC-AUC, PR-AUC, and F1.
- Reports final test performance.

## Dataset
The notebook expects `HTRU_2.csv`.
- The `.csv` is git-ignored by design.
- Place your dataset file at `HTRU_2.csv` before running.

## Quick Start
1. Create and activate a Python environment.
2. Install dependencies:
   ```bash
   pip install -r requirements.txt
   ```
3. Launch Jupyter:
   ```bash
   jupyter notebook
   ```
4. Open `pulsar_anomaly_detection.ipynb` and run all cells.

## Results Snapshot
- Best validation AUC: 0.96193
- Final test metrics: F1 = 0.8274, Precision = 0.9078, Recall = 0.7602

## Repository Structure
- `pulsar_anomaly_detection.ipynb`: sanitized notebook version for public sharing.
- `requirements.txt`: Python dependencies.
- `.gitignore`: excludes local/large/sensitive files.
