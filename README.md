# MRI Segmentation Using MedSAM

## Overview

This project explores Medical Segment Anything (MedSAM) for MRI image segmentation, with a focus on anatomical structures relevant to biomechanical facial simulation. DICOM (`.dcm`) series are the primary input format.

The project supports two related but separate model workflows:

- **MedSAM:** the original 2D medical image model, prompted with a box on an individual slice.
- **MedSAM2:** the Bowang Lab 3D medical image and video model, prompted on a slice and able to propagate a mask through an ordered volume.

MedSAM2 is not Meta's general-purpose SAM 2 project. It builds on SAM 2 code and provides medical model checkpoints and workflows.

## Project Structure

```text
MRI Segmentation/
│
├── MedSAM/                  # Original MedSAM source (Git submodule)
├── MedSAM2/                 # Original MedSAM2 source (Git submodule)
├── notebooks/               # MedSAM and MedSAM2 notebooks
├── data/                    # Local MRI DICOM data (not tracked by Git)
├── checkpoints/             # Model checkpoints (not tracked by Git)
├── outputs/                 # Segmentation masks and visualizations (not tracked by Git)
├── .venv/                   # Python environment (not tracked by Git)
├── .gitignore
├── .gitmodules
└── README.md
```

## Requirements

- Python 3.12
- Git
- Visual Studio Code with the Python and Jupyter extensions
- PyTorch and torchvision
- SimpleITK and the scientific Python packages listed below
- MedSAM for the original 2D notebook
- MedSAM2 source code for the 3D notebook

## Setup Instructions

The commands below use **Command Prompt** in VS Code's integrated terminal. In VS Code, open **Terminal ΓåÆ New Terminal**, then use the terminal profile menu to choose **Command Prompt** if the terminal opened PowerShell.

### 1. Clone the project

```cmd
git clone --recurse-submodules YOUR_REPOSITORY_URL
cd /d "MRI Segmentation"
```

If you cloned without its submodules:

```cmd
git submodule update --init --recursive
```

### 2. Create and activate the Python environment

```cmd
python -m venv .venv
.venv\Scripts\activate.bat
```

If the project already has a working `.venv`, activate that environment instead of creating another one.

### 3. Upgrade pip and install PyTorch

```cmd
python -m pip install --upgrade pip
```

Follow the official [PyTorch installation instructions](https://pytorch.org/get-started/locally/) to install compatible PyTorch and torchvision versions for your operating system and hardware. For CPU inference, select a CPU build.

### 4. Install image and notebook packages

```cmd
python -m pip install numpy matplotlib scipy scikit-image SimpleITK jupyter ipykernel
```

### 5. Install original MedSAM

Install the existing MedSAM Git submodule into the active environment:

```cmd
python -m pip install -e .\MedSAM
```

Download the pretrained MedSAM checkpoint according to the [official MedSAM repository](https://github.com/bowang-lab/MedSAM) and place it here:

```text
checkpoints/medsam_vit_b.pth
```

The checkpoint is not included in this repository.

## Using MedSAM2

MedSAM2 is an optional 3D workflow. The notebook `notebooks/MedSAM2 DICOM 3D.ipynb` reads the existing DICOM series with SimpleITK, applies a box prompt on one slice, propagates the segmentation through the volume, and saves a new NIfTI mask under `outputs/`.

### CPU and GPU support

The MedSAM2 predictor builder supports CPU inference and automatically selects an available device. An Intel Iris Xe system therefore runs the model on CPU; expect inference over a full volume to take considerably longer than on an NVIDIA CUDA GPU. The separate Efficient MedSAM2 baseline in the official repository is also described for CPU inference, but that baseline is trained for a specific CT task and is not the same checkpoint as the general MedSAM2 model.

The official MedSAM2 installation page documents a Linux CUDA setup for GPU use. Upstream SAM 2 recommends WSL on Windows. Native Windows CPU use can avoid the CUDA extension build, but Windows is not the documented GPU setup.

### Option A: Add MedSAM2 to the existing `.venv`

You can reuse the environment that runs MedSAM, provided its dependencies are compatible. The MedSAM2 package requires PyTorch 2.5.1 or newer, torchvision 0.20.1 or newer, and NumPy 2.0.1 or newer. Check what an install would change before proceeding, since pip may update packages used by the working MedSAM setup.

From the project root in the VS Code Command Prompt terminal:

```cmd
git clone https://github.com/bowang-lab/MedSAM2.git
cd MedSAM2
set SAM2_BUILD_CUDA=0
python -m pip install --dry-run -e . jupyter matplotlib huggingface_hub
```

If the dry run proposes acceptable package changes, install:

```cmd
python -m pip install -e . jupyter matplotlib huggingface_hub
```

`SAM2_BUILD_CUDA=0` skips building the optional CUDA extension. It does not disable CPU inference.

### Option B: Keep MedSAM2 in a separate environment

Use a separate Python environment if the dependency preview would change packages required by your working MedSAM setup. Create and activate the new environment, then install PyTorch and torchvision compatible with the intended CPU or CUDA device before installing MedSAM2.

```cmd
cd /d "MRI Segmentation"
python -m venv .venv-medsam2
.venv-medsam2\Scripts\activate.bat
```

Then clone/install MedSAM2 as in Option A. When using this environment, select its kernel in VS Code instead of the original `.venv` kernel.

### Check the MedSAM2 checkpoint

The notebook downloads `MedSAM2_latest.pt` from the official [`wanglab/MedSAM2` Hugging Face collection](https://huggingface.co/wanglab/MedSAM2) when its checkpoint cell runs. The original `medsam_vit_b.pth` is a different model checkpoint and cannot be used by MedSAM2.

The collection also provides `MedSAM2_MRI_LiverLesion.pt`, which is tuned for liver lesions. Do not choose it for the facial/eyeball example unless the target task is liver-lesion segmentation. Any model output must be reviewed for the intended anatomy.

## Configure VS Code

1. Open the project folder in VS Code.
2. Install the Python and Jupyter extensions if needed.
3. Open the notebook you want to run from `notebooks/`.
4. Select the matching Python environment as the notebook kernel: `.venv` for MedSAM, or `.venv-medsam2` if using a separate MedSAM2 environment.
5. Run the notebook cells in order.

## Running the Project

Place MRI DICOM data in the local `data/` directory. The current notebooks use `data/dicom_patient_04`; update the path or series index in a notebook when using another dataset or DICOM series.

Generated masks and visualizations should be saved under `outputs/`. The MedSAM2 notebook writes a new 3D NIfTI mask and does not overwrite the existing MedSAM output.

Review segmentation results across the entire volume and correct errors before using them in research. These promptable models provide segmentation suggestions and are not validated clinical results.

## Data and File Management

The following local files and directories should not be tracked by Git:

- `.venv/` and `.venv-medsam2/`: Python environments
- `data/`: MRI datasets
- `checkpoints/`: model weights
- `outputs/`: generated results

These files must be obtained or generated locally. Confirm that `.gitignore` includes these entries.

## References

- [Official MedSAM repository](https://github.com/bowang-lab/MedSAM)
- [Official MedSAM2 repository](https://github.com/bowang-lab/MedSAM2)
- [Meta SAM 2 repository](https://github.com/facebookresearch/sam2)
- [MedSAM2 project page and paper](https://medsam2.github.io/)
- [PyTorch documentation](https://pytorch.org/docs/stable/index.html)
- [SimpleITK documentation](https://simpleitk.org/)
