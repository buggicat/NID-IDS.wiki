# Feature Labelling for Network Intrusion Detection

## Overview

`feature_labelling.py` is a Python script for processing and labelling network traffic data for intrusion detection systems. It handles raw network packet data, applies attack labels from XML definition files, converts categorical features to numerical values, and normalizes data for machine learning. Supported attack types include DDoS, Memcrashed Spoofer, and Port Scan.

The tool is intended for cybersecurity researchers and data scientists preparing datasets for machine learning-based network intrusion detection.

## Key Features

- **Attack Labelling:** Parses attack definitions from XML files and applies labels to network traffic data.
- **Attack Type Support:** Handles DDoS, Memcrashed Spoofer, and Port Scan attacks with specific detection logic.
- **Categorical Conversion:** Transforms categorical network features (including IPs and ports) into numerical values.
- **Data Normalization:** Scales features to the 0-1 range for model training.
- **Feature Filtering:** Supports feature selection based on a predefined feature dictionary (`feature_dict.json`).
- **Error Handling:** Robust handling of file errors, parsing exceptions, and data inconsistencies.
- **Progress Reporting:** Console output with statistics and processing steps.
- **Batch Processing:** Processes data in logical stages with intermediate file outputs.
- **Data Validation:** Checks for data integrity at various processing stages.
- **Flexible Attack Type Filtering:** Can filter for specific attack types during processing.

## Requirements

- Python 3.6+
- Network traffic data in CSV format
- Attack definition files in XML format (optional)

### Dependencies

- `pandas`
- `numpy`
- `scikit-learn`
- `ipaddress`
- `xml.etree.ElementTree`
- `json`
- `os`

## Processing Pipeline

1. **Attack Labelling (`label_attack_data`):**
   - Reads network traffic data from CSV.
   - Parses attack definitions from XML.
   - Identifies attack packets based on time windows, IP addresses, and protocols.
   - Applies detection logic for each attack type:
     - **DDoS:** Attacker-to-victim and response traffic.
     - **Memcrashed Spoofer:** UDP protocol, memcached port, and victim targeting.
     - **Port Scan:** Connection patterns, SYN flags, and port distributions.
   - Labels each packet with the appropriate attack type:
     - `0`: normal
     - `1`: ddosattack
     - `2`: memcrashedspooferattack
     - `3`: portscanattack

2. **Numerical Conversion (`convert_to_numerical`):**
   - Converts categorical features (IPs, ports, protocol, flags) to numerical values.
   - Ensures protocol fields are integers.
   - Maps attack labels to consistent numeric values.
   - Converts boolean and flag fields to binary integers.
   - Handles any remaining string columns.

3. **Feature Normalization (`normalize_data`):**
   - Scales numerical features to the 0-1 range using MinMaxScaler.
   - Preserves attack labels during normalization.
   - Filters features based on `feature_dict.json` if available.
   - Handles missing, infinite, and NaN values.

4. **Main Processing Pipeline (`main`):**
   - Orchestrates the overall workflow.
   - Handles file path management and creates intermediate files.
   - Executes the three main processing stages sequentially.
   - Cleans up temporary files after processing.
   - Returns final output path.

## Command-Line Usage

The script is designed to be imported and called from another script:

```python
from feature_labelling import main

# Basic usage
success, output_file = main('input.csv', 'attacks.xml', 'output.csv')

# Advanced usage with optional parameters
success, output_file = main(
    input_csv='network_traffic.csv',
    xml_file='attack_definitions.xml',
    output_csv='processed_data.csv',
    normalize=True,
    attack_type="ddosattack"  # Only process specific attack type
)
```

## Method Descriptions

- **ensure_directory(file_path):** Creates a directory if it doesn't exist.
- **save_dataframe(df, file_path):** Saves a DataFrame to CSV with error handling.
- **print_attack_distribution(df):** Prints attack type distribution statistics.
- **label_attack_data(csv_file, xml_file, output_csv, attack_type="any"):** Parses attack labels from XML and adds them to the dataset.
- **convert_to_numerical(csv_file, output_csv):** Converts categorical features to numerical values.
- **normalize_data(csv_file, output_csv):** Normalizes numerical features to the 0-1 range.
- **main(input_csv, xml_file=None, output_csv=None, normalize=True, attack_type="any"):** Main entry point for the feature labelling pipeline.

## Attack Types

The script labels network traffic into these categories:

1. **Normal** (`0`)
2. **DDoS** (`1`)
3. **Memcrashed Spoofer** (`2`)
4. **PortScan** (`3`)

## Output Files

- **Main Output File:** Processed CSV with all features converted, normalized, and labelled.
- **Intermediate Files:** Temporary files for labelled and numerical data, removed after processing.

## Notes

- The script expects consistent column names in the input CSV.
- The feature dictionary (`feature_dict.json`) is used for feature filtering during normalization.
- The script is not intended to be run directly; import and call `main()` from another script.
