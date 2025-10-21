# SWOT SSH Wave/Non-wave Decomposition

[![Python](https://img.shields.io/badge/Python-3.8%2B-blue.svg)](https://www.python.org/)
[![License](https://img.shields.io/badge/License-MIT-green.svg)](LICENSE)
[![ONNX](https://img.shields.io/badge/ONNX-Supported-orange.svg)](https://onnx.ai/)

A deep learning model for decomposing SWOT (Surface Water and Ocean Topography) Sea Surface Height (SSH) data into wave and non-wave components.

## 🌊 Overview

This project provides a complete pipeline for separating SWOT SSH observations into:
- **Wave Component**: Internal Gravity Waves(IGWs)
- **Non-wave Component**: Balanced motions including mesoscale eddies, submesoscale currents, and large-scale circulation

The decomposition uses deep learning models with an overlap-add sliding window approach for processing SWOT datasets.

## 📁 Project Structure

```
SWOT-SSH-Decomposition/
├── README.md                   # This file
├── requirements.txt            # Python dependencies
├── data/                      # Data directory
│   ├── SWOT_L3_*.nc          # Input SWOT data files
│   └── *.nc                  # Output decomposition results
├── model/                     # Trained models
│   ├── model.onnx            # ONNX model file
│   └── model_readme.md        # Model readme file
├── notebooks/                 # Jupyter notebooks
│   └── Test_decomposition.ipynb  # Main analysis notebook
├── figures/                   # Generated plots
    └── decomposition_results.png
```

## 🛠️ Installation

### Prerequisites

- Python 3.8 or higher
- CUDA-compatible GPU (optional, for acceleration)

### Method Using pip

```bash
# Clone the repository
git clone https://github.com/yourusername/SWOT-SSH-Decomposition.git
cd SWOT-SSH-Decomposition

# Install dependencies
pip install -r requirements.txt
```

### Required Packages

```
# Core numerical & data handling
numpy>=1.25
xarray>=2024.3
pandas>=2.2
scipy>=1.11
netCDF4>=1.7
h5py>=3.9

# Visualization
matplotlib>=3.8
cartopy>=0.23
cmocean>=4.0
seaborn>=0.13

# Machine learning / model inference
torch>=2.3
onnx>=1.16
onnxruntime>=1.17

# Utilities
tqdm>=4.66
PyYAML>=6.0
```

## 📊 Data Requirements

### Input Data Format

The tool expects SWOT Level 3 SSH data in NetCDF format with the following variables:
- `ssha_filtered`: Filtered sea surface height anomaly
- `mdt`: Mean dynamic topography
- `internal_tide`: Internal tide component

### Example Data

Download SWOT L3 V2 data from:
- [AVISO](https://doi.org/10.24400/527896/A01-2023.018)
## 🎯 Quick Start

### 1. Configure Paths

Open `notebooks/Test_decomposition.ipynb` and update the base directory:

```python
# Update this to your project root
BASE_DIR = "/path/to/SWOT-SSH-Decomposition"
```

### 2. Prepare Data and Model

```bash
# Place test SWOT data in the data/ directory
cp your_swot_file.nc data/

# Place pre-trained model in the model/ directory
cp your_model.onnx model/model.onnx
```

### 3. Run Analysis

```jupyter
# Execute the all cells
```

### 4. View Results

The notebook will generate:
- Decomposed SSH fields (NetCDF format)
- Visualization plots

## ⚙️ Configuration

### Key Parameters

```python
# Model configuration
USE_TORCH = False              # True for PyTorch, False for ONNX
GPU_ID = 0                     # GPU device ID
MODEL_FILENAME = "model.onnx"  # Model file name

# Processing parameters
REGION = 64                    # Window size (must match training)
STRIDE = 16                    # Overlap stride
PAD = 25                       # Boundary padding

# South Chian Sea domain
LAT_MIN, LAT_MAX = 3, 28      # Latitude bounds
LON_MIN, LON_MAX = 105, 130   # Longitude bounds
```

## 📈 Example Results

The decomposition produces high-quality separation of wave and non-wave components:

![Decomposition Results](figures/decomposition_results.png)

### Key Functions

- `load_swot_subset()`: Geographic data subsetting
- `build_input_adt()`: Construct absolute dynamic topography
- `overlap_add_predict_2heads()`: Main decomposition algorithm
- `make_onnx_infer_fn()`: ONNX model inference wrapper
