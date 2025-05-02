# MLP Model Training for Network Intrusion Detection

## Overview

`model_train.py` is a Python script for training a deep learning model to detect network intrusions. The script implements a Multi-Layer Perceptron (MLP) architecture (IDSNet) specifically designed for Intrusion Detection Systems (IDS). It processes network traffic data with extracted features, handles class imbalance, performs training with validation, and evaluates model performance with detailed metrics and visualizations.

The tool is designed for cybersecurity researchers and practitioners to build robust machine learning models capable of identifying various types of network attacks including DDoS, Memcrashed, and PortScan attacks.

## Key Features

- **PyTorch Deep Learning:** Utilizes PyTorch for building and training neural networks.
- **GPU Acceleration:** Automatically leverages CUDA GPU acceleration when available.
- **Class Imbalance Handling:** Implements undersampling, oversampling, and combined balancing strategies.
- **Noise Injection:** Adds controlled Gaussian noise to features and random noise to labels for robustness.
- **Attention Mechanism:** Implements a feature-wise attention layer to focus on important attributes.
- **Early Stopping:** Stops training when validation loss does not improve.
- **Comprehensive Metrics:** Calculates accuracy, precision, recall, F1-score, and confusion matrices.
- **Multi-dataset Integration:** Combines datasets from multiple sources for improved diversity.
- **Visualization Tools:** Creates ROC and Precision-Recall curves for validation and test sets.
- **Interactive Data Loading:** Allows selection of multiple dataset files through a GUI.
- **Robust Logging:** Maintains detailed logs of the training process.
- **Model Persistence:** Saves trained models, scalers, and training history.

## Architecture

### IDSNet Neural Network

The neural network architecture includes:
- Feature-wise attention layer to focus on important attributes.
- Batch normalization for training stability.
- Fully connected layer with 16 units.
- Strong regularization with 70% dropout to prevent overfitting.
- Output layer for 4 attack classes.

```
Input Layer (feature size) → Attention Mechanism → Feature Weighting
                                        ↓
Dense Layer (16 units) with BatchNorm → ReLU Activation
                                        ↓
                            Dropout (70%)
                                        ↓
                         Output Layer (4 classes)
```

## Requirements

- Python 3.6+
- PyTorch
- Network traffic datasets in CSV format with attack labels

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
- Standard Python libraries

## Processing Pipeline

1. **Environment Setup**
   - Creates necessary directories for models, logs, and results.
   - Configures logging with timestamps.
   - Sets up device configuration (CPU/GPU).

2. **Data Loading and Preprocessing**
   - Loads multiple CSV files with network traffic features.
   - Handles missing columns by adding placeholders.
   - Ensures all required features are present.
   - Fills missing values with zeros.

3. **Noise Injection**
   - Adds Gaussian noise to features (`add_feature_noise`).
   - Adds random label noise (`add_label_noise`).

4. **Class Imbalance Handling**
   - Supports undersampling, oversampling, and combined balancing strategies (`balance_classes`).
   - Uses a weighted sampler for class-balanced training.

5. **Data Splitting and Scaling**
   - Splits data into training, validation, and test sets.
   - Applies standard scaling and saves the scaler for later use.

6. **Model Training**
   - Trains the IDSNet model with early stopping and L2 regularization.
   - Uses weighted cross-entropy loss based on class distribution.
   - Tracks training and validation metrics.
   - Saves the best model based on validation accuracy.

7. **Threshold Calibration**
   - Calibrates optimal prediction thresholds for each class using validation data.

8. **Evaluation and Visualization**
   - Evaluates model on validation and test sets.
   - Generates classification reports and confusion matrices.
   - Plots ROC and Precision-Recall curves for both sets.
   - Prints and saves prediction summaries and comparison tables.

9. **Results and Output**
   - Saves all results, metrics, and visualizations in a timestamped results directory.
   - Logs all steps and metrics in a timestamped log file.

## Command-Line Usage

Run the script interactively:

```
python model_train.py
```

A file dialog will prompt for one or more CSV files. The script will guide you through the training process.

## Output Files

- **trained_model/best_model.pt:**  
  Model weights with best validation performance.

- **trained_model/scaler.pkl:**  
  StandardScaler fitted on training data.

- **Results/model_evaluation_<timestamp>/**:  
  Timestamped directory containing all evaluation results, including:
  - `model_summary.txt`: Training parameters, dataset sizes, and final metrics.
  - `validation_roc_curves.png`: ROC curves for the validation set.
  - `validation_pr_curves.png`: Precision-Recall curves for the validation set.
  - `test_roc_curves.png`: ROC curves for the test set.
  - `test_pr_curves.png`: Precision-Recall curves for the test set.

- **Logs/train_<timestamp>.log:**  
  Detailed log of the training process.


## Attack Types

The model is designed to classify network traffic into 4 categories:

| Label | Name         |
|-------|--------------|
| 0     | Normal       |
| 1     | DDoS         |
| 2     | Memcrashed   |
| 3     | PortScan     |

## Notes

- The script expects the input CSVs to have an `attack` column for ground truth labels.
- All features used for training must be present in the feature dictionary (`feature_dict.json`).
- The script is intended to be run directly, not imported.
- For best results, include diverse and balanced datasets for all attack types.

---
This documentation reflects the actual workflow and features implemented in `model_train.py`.
