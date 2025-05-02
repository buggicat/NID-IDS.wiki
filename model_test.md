# MLP Model Testing for Network Intrusion Detection

## Overview

`model_test.py` is a Python script for evaluating a trained PyTorch-based intrusion detection model on new network traffic data. It loads a pre-trained model, applies it to test datasets, and provides detailed performance analysis through metrics, visualizations, and reports.

This tool is intended for cybersecurity professionals and researchers to validate model performance, perform inference on new or unlabeled traffic, and analyze results across attack types.

## Key Features

- **Pre-trained Model Loading:** Loads saved model weights and architecture from disk.
- **Feature Consistency:** Ensures test data matches the feature set used during training.
- **GPU Acceleration:** Utilizes CUDA GPU for faster inference if available.
- **Batch Processing:** Handles large datasets efficiently.
- **Comprehensive Evaluation:** Generates metrics and reports when ground truth is available.
- **Visualization:** Produces ROC and Precision-Recall curves.
- **Probability Outputs:** Provides class probabilities for each prediction.
- **Detailed Logging:** Maintains logs for each test run.
- **Interactive File Selection:** GUI-based file selection for test datasets.
- **Robustness Testing:** Adds random noise to test data to evaluate model resilience.
- **Summary and Metrics Tables:** Produces formatted tables and summaries with key metrics.
- **Organized Output:** Creates results folders based on input filename and timestamp.
- **Filtered Warnings:** Suppresses specific sklearn warnings for cleaner output.

## Requirements

- Python 3.6+
- PyTorch
- Trained model (created with `model_train.py`)
- Network traffic datasets in CSV format (with or without labels)
- NVIDIA GPU with CUDA support (optional)

### Dependencies

- `torch`
- `numpy`
- `pandas`
- `matplotlib`, `seaborn`
- `scikit-learn`
- `tkinter`
- `pickle`
- `json`
- `logging`
- `datetime`
- `gc`
- Standard Python libraries

## Model Architecture

The script uses the `IDSNet` neural network class, which includes:
- An attention mechanism for feature weighting
- Batch normalization and dropout for regularization
- Fully connected layers for classification
- Output layer for 4 attack classes

## Testing Pipeline

1. **Environment Setup**
   - Determines device (CPU/GPU)
   - Configures logging and output directories

2. **Model and Preprocessing Loading**
   - Loads the trained model and feature list
   - Loads the scaler used during training

3. **Data Loading and Preprocessing**
   - Loads test data from CSV
   - Adds missing features as zeros
   - Converts columns to numeric and fills missing values
   - Adds random value noise to 20% of feature values for robustness testing
   - Scales features using the loaded scaler

4. **Inference and Prediction**
   - Runs batch predictions using the model
   - Outputs class predictions and probabilities

5. **Evaluation and Analysis**
   - If ground truth labels are present:
     - Generates classification report and metrics table
     - Plots ROC and Precision-Recall curves
     - Summarizes prediction distribution and per-class metrics
   - If labels are absent:
     - Outputs prediction distribution and probabilities

6. **Results and Output**
   - Saves predictions, metrics, and visualizations in a results directory named after the input file and timestamp
   - Maintains a log file for each test run

## Command-Line Usage

Run the script interactively:

```
python model_test.py
```

A file dialog will prompt for the test CSV file. After processing, results are saved in a new directory under `Results/`.

## Output Files and Directories

- **predictions.csv:** Original data with predictions and probabilities
- **metrics_table.txt:** Detailed metrics (if ground truth is available)
- **summary.txt:** Summary of predictions and metrics
- **roc_curves.png:** ROC curves for each class (if ground truth is available)
- **pr_curves.png:** Precision-Recall curves (if ground truth is available)
- **Log file:** Detailed log in `Logs/`

All outputs are organized in a subdirectory of `Results/` named after the input file and timestamp.

## Attack Types

The model predicts the following classes:

| Label | Name         |
|-------|--------------|
| 0     | Normal       |
| 1     | DDoS         |
| 2     | Memcrashed   |
| 3     | PortScan     |

## Notes

- The script expects the test CSV to have the same features as used during training (missing features are filled with zeros).
- If the "attack" column is present, evaluation metrics are computed; otherwise, only predictions are output.
- The script is intended to be run directly, not imported.
- Robustness testing is performed by adding random noise to 20% of feature values before prediction.

---
This documentation reflects the actual workflow and features implemented in `model_test.py`.
