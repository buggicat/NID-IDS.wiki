# Feature Selection for Network Intrusion Detection

## Overview

`feature_selection.py` is a Python script for identifying the most relevant features for network intrusion detection models. The script implements a multi-stage feature selection process including correlation analysis, target correlation filtering, and Random Forest-based feature importance ranking. It processes one or more network traffic datasets to identify an optimal subset of features for model training.

The tool is designed for cybersecurity researchers and data scientists to preprocess network traffic datasets by eliminating redundant or irrelevant features, enabling more efficient and accurate intrusion detection models.

## Key Features

- **Correlation Analysis:** Identifies and removes highly correlated features to reduce redundancy.
- **Target Correlation Filtering:** Removes features with negligible correlation to the attack label.
- **Random Forest Feature Importance:** Uses ensemble learning to determine feature significance.
- **Visualization Tools:** Plots correlation heatmaps and feature importance bar charts.
- **Multi-dataset Integration:** Combines multiple CSV datasets for comprehensive analysis.
- **Interactive Data Loading:** Allows selection of multiple dataset files through a GUI.
- **Automated Decision Making:** Uses configurable thresholds for feature selection.
- **Result Persistence:** Saves selected features and feature weights for consistent use in model training.

## Feature Selection Process

The script implements a three-stage feature selection process:

1. **Correlation Analysis:** Eliminates redundant features with high inter-correlation (above `correlation_threshold`).
2. **Target Correlation Filtering:** Removes features with very low correlation to the attack label (below `min_correlation`).
3. **Feature Importance Ranking:** Uses Random Forest to identify and select the most predictive features (above `importance_threshold`).

## Configurable Parameters

The feature selection process can be customized using the following parameters (defaults shown):

- **correlation_threshold**: 0.9 — Features with correlation above this threshold are considered redundant.
- **importance_threshold**: 0.01 — Minimum importance score required to retain a feature.
- **min_correlation**: 0.05 — Minimum correlation with the target required to keep a feature.

## Workflow

1. **File Selection:**  
   - User selects one or more CSV files via a GUI file dialog.
   - All selected files are combined into a single DataFrame.

2. **Feature Selection:**  
   - The script runs the three-stage selection process:
     - Correlation analysis and removal.
     - Target correlation filtering.
     - Random Forest feature importance ranking and selection.

3. **Visualization:**  
   - Displays a correlation heatmap and a feature importance bar chart.

4. **Output:**  
   - Saves the final list of selected features to `selected_features.json`.
   - Saves all feature importance weights to `feature_weights.csv`.

## Output Files

- **selected_features.json:** Contains the final list of selected features for use in model training.  
  *Location:* `Code/selected_features.json`
- **feature_weights.csv:** Provides detailed importance scores for all features evaluated by the Random Forest classifier.  
  *Location:* `Code/feature_weights.csv`

## Method Descriptions

- **select_optimal_features(df, ...):**  
  Runs the three-stage feature selection process and returns the selected features and their importance scores.

- **main():**  
  Handles file selection, data loading, feature selection, and output file saving.

## Notes

- The script expects an `attack` column as the target label in all input CSVs.
- The script is intended to be run directly (not imported).
- Plots are displayed interactively and not saved to disk by default.

