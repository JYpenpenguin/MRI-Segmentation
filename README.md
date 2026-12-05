# MRI Segmentation Using MedSAM

## Overview

This project explores the application of **MedSAM (Medical Segment Anything Model)** for MRI image segmentation, with a focus on identifying and segmenting anatomical structures relevant to biomechanical facial simulation.

The project uses Python and PyTorch, with DICOM (`.dcm`) images as the primary input format.

## Project Structure

```text
MRI Segmentation/
│
├── MedSAM/                  # MedSAM source code (Git submodule)
├── notebooks/               # Jupyter notebooks and experiments
├── scripts/                 # Python scripts
├── data/                    # MRI datasets (not tracked by Git)
├── checkpoints/             # Model weights (not tracked by Git)
├── outputs/                 # Generated segmentation results
├── .gitignore
├── .gitmodules
└── README.md
```

## Requirements

- Python 3.12
- Git
- Visual Studio Code
- VS Code Python and Jupyter extensions
- PyTorch
- MedSAM

## Setup Instructions

### 1. Clone the repository

```bash
git clone --recurse-submodules YOUR_REPOSITORY_URL
cd MRI-Segmentation
```

If the repository was cloned without its submodules:

```bash
git submodule update --init --recursive
```

### 2. Create a Python virtual environment

```powershell
python -m venv .venv
```

Activate the environment on Windows:

```powershell
.venv\Scripts\Activate.ps1
```

### 3. Upgrade pip

```powershell
python -m pip install --upgrade pip
```

### 4. Install PyTorch and torchvision

Follow the official [PyTorch installation instructions](https://pytorch.org/get-started/locally/) to install compatible versions of PyTorch and torchvision for your operating system and hardware.

### 5. Install scientific and imaging packages

```powershell
pip install numpy matplotlib scipy scikit-image SimpleITK
```

### 6. Install Jupyter dependencies

```powershell
pip install jupyter ipykernel
```

### 7. Install MedSAM

Install MedSAM from the local Git submodule:

```powershell
pip install -e ./MedSAM
```

### 8. Download the MedSAM checkpoint

Download the pretrained MedSAM model checkpoint following the instructions in the official [MedSAM repository](https://github.com/bowang-lab/MedSAM).

Place the checkpoint in:

```text
checkpoints/
└── medsam_vit_b.pth
```

The checkpoint is not included in this repository.

### 9. Configure VS Code

1. Open the project folder in VS Code.
2. Install the Python and Jupyter extensions if needed.
3. Open the desired notebook in `notebooks/`.
4. Select the `.venv` Python interpreter as the notebook kernel.

## Running the Project

Open the relevant notebook under `notebooks/` and run the cells sequentially.

MRI datasets should be placed in the local `data/` directory.
Change dataset path in code if necessary. 

Generated segmentation masks, visualizations, and other results should be saved in `outputs/`.

## Data and File Management

The following directories and files are excluded from Git tracking:

- `.venv/`: Local Python virtual environment.
- `data/`: MRI datasets.
- `checkpoints/`: Pretrained model weights.
- `outputs/`: Generated results.

These files must be obtained or generated locally.

## References

- [MedSAM GitHub Repository](https://github.com/bowang-lab/MedSAM)
- [PyTorch Documentation](https://pytorch.org/docs/stable/index.html)
- [SimpleITK Documentation](https://simpleitk.org/)
