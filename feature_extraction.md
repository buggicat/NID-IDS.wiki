# Network Traffic Feature Extraction Tool - Documentation

## Table of Contents
- [Overview](#overview)
- [Key Features](#key-features)
- [Dependencies](#dependencies)
- [Configuration](#configuration)
- [Data Processing Pipeline](#data-processing-pipeline)
- [Feature Categories](#feature-categories)
- [Attack Types](#attack-types)
- [Output Files](#output-files)

## Overview

This tool extracts features from network traffic data stored in PCAP files for intrusion detection systems (IDS). It supports multiple attack types, including DDoS, Memcached Spoofer, and Port Scanning, and provides a complete pipeline from raw packet data to normalized, machine learning-ready features.

## Key Features

- **Efficient Batch Processing:** Handles large PCAP files in memory-efficient batches.
- **Parallel Processing:** Utilizes multi-threading for faster feature extraction.
- **Attack-Specific and General Feature Extraction:** Extracts features for DDoS, Memcached, Port Scan, or all attacks.
- **Progress Tracking:** Real-time progress reporting with tqdm progress bars.
- **Comprehensive Feature Extraction:** Extracts over 30 network traffic features.
- **Memory Optimization:** Batch processing with memory cleanup between stages.
- **GUI File Selection:** Interactive file dialogs for selecting input files.
- **Feature Management:** Ensures consistent features across datasets using a JSON feature dictionary.
- **Sliding Window Analysis:** Time-based feature calculations using sliding windows.
- **Port Entropy Calculations:** Statistical analysis of port distribution patterns.
- **Integrated Labeling and Normalization:** Uses external module for attack labeling, numerical conversion, and normalization.
- **Interactive CLI:** User-driven workflow for selecting files and output type.

## Dependencies

### Standard Library
- collections
- datetime
- os
- json
- traceback
- warnings
- concurrent.futures
- sys

### Third-party Libraries
- pandas
- numpy
- ipaddress
- scipy.stats
- sklearn.preprocessing
- scapy.all
- matplotlib
- tqdm

### GUI Components
- tkinter

## Configuration

The tool uses a global configuration dictionary (`CONFIG`) with these parameters:

- **BATCH_SIZE**: Number of packets to process in a batch (default: 100,000)
- **DEBUG_MODE**: Enable verbose logging and error tracing (default: False)
- **KEEP_TEMP**: Keep temporary files after processing (default: False)
- **ANALYZE_FEATURES**: Perform feature importance analysis (default: True)
- **NUM_THREADS**: Number of threads for parallel processing (default: 4)

These can be set via environment variables:
- `BATCH_SIZE`
- `DEBUG_MODE` (1 for True, 0 for False)
- `KEEP_TEMP_FILES` (1 for True, 0 for False)
- `ANALYZE_FEATURES` (1 for True, 0 for False)
- `NUM_THREADS`

## Data Processing Pipeline

The tool implements the following pipeline:

1. **File Selection and Output Configuration**
   - User selects PCAP and XML files via GUI.
   - User chooses whether the data is for training or testing.

2. **Raw Data Loading**
   - Loads PCAP file in memory-efficient batches.
   - Counts packets for progress tracking.
   - Adjusts batch size based on file size and attack type.
   - Supports parallel packet processing.

3. **Feature Extraction**
   - Extracts raw packet metadata (timestamps, addresses, ports).
   - Calculates flow statistics (packet counts, byte counts).
   - Computes TCP flag statistics.
   - Tracks connection tuples.
   - Computes sliding window metrics and port scan features.

4. **Feature Engineering**
   - Calculates derived metrics (rates, entropy, ratios).
   - Adds sliding window features for pattern detection.
   - Computes port sequence statistics for scanning detection.

5. **Attack Labeling**
   - Uses an external module (`feature_labelling`) to label traffic based on XML attack definition files.

6. **Numerical Conversion**
   - Converts categorical features to numerical values using the external module.

7. **Data Normalization**
   - Scales features for machine learning models using the external module.

8. **Feature Consistency Management**
   - Ensures consistent features across datasets.
   - Handles missing features and maintains a master feature dictionary in JSON format.

9. **Final Output**
   - Saves the processed dataset as a CSV file in the appropriate directory.

## Feature Categories

- **Flow-based Features:**
  - `packet.rate`: Number of packets per time window.
  - `byte.count`: Total bytes per flow.
  - `memcached.packet.rate`: Number of Memcached packets per window.

- **Connection-based Features:**
  - `connection_count`: Number of connections observed.

- **Flag-based Features:**
  - `syn_ratio`: Ratio of SYN packets to total packets.
  - `flags`: Distribution or count of TCP flags.

- **Port Entropy Features:**
  - `src_port_entropy`: Entropy of source ports.
  - `dst_port_entropy`: Entropy of destination ports.

- **Window-based Features:**
  - `window.unique.dst.ports`: Unique destination ports per window.
  - `ports_per_packet_ratio`: Ratio of ports to packets in a window.

- **Packet-specific Features:**
  - `packet.length`: Length of each packet.
  - `header_payload_ratio`: Ratio of header size to payload size.
  - `ip.proto`: Protocol number (e.g., TCP, UDP).
  - `srcport`: Source port number.

- **Port Scan Features:**
  - `port_scan_density`: Density of port scans detected.
  - `src_dst_port_diversity`: Diversity of source and destination ports.

## Attack Types

The tool is optimized for detecting:
- **DDoS (Distributed Denial of Service):** Focus on traffic volume, connection patterns, flag distributions.
- **Memcached Spoofer:** Focus on Memcached port (11211) usage, header to payload ratio, amplification patterns.
- **Port Scan:** Focus on sequential port access, port diversity, sliding window port metrics, port scan density.

## Output Files

- **Extracted Features CSV:** Raw features from PCAP files.
- **Labeled Features CSV:** Features with attack labels.
- **Numerical Features CSV:** Categorical features converted to numerical values.
- **Normalized Features CSV:** Scaled features for machine learning.
- **Final Output CSV:** Cleaned, validated, and feature-consistent dataset for training or testing.

---
**Note:** Attack labeling, numerical conversion, and normalization are performed using the `feature_labelling` module, which must be present in the same directory as the script.