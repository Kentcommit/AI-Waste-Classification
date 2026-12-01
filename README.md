# AI Waste Classification

An offline desktop application that classifies waste images into six categories using a trained ResNet18 model. It also shows the top predictions, confidence scores, and basic recycling or disposal guidance.

## Categories

- Cardboard
- Glass
- Metal
- Paper
- Plastic
- Trash

## Features

- Desktop GUI built with Tkinter
- Local image classification with PyTorch
- Automatic use of a CUDA GPU when available
- Top three prediction results with confidence bars
- Disposal guidance for the predicted category
- Support for JPG, JPEG, PNG, BMP, and WEBP images

## Project Structure

```text
AI - Waste Classification/
├── Program/
│   ├── waste_classifier_app.py
│   ├── waste_resnet18.pth
│   ├── programe.ipynb
│   └── README_Portable.txt
├── dataset-resized/
└── README.md
```

## Requirements

- Windows
- Python 3.10 or later
- PyTorch
- Torchvision
- Pillow

## Installation

Create and activate a virtual environment in the project folder:

```powershell
python -m venv .venv
.venv\Scripts\Activate.ps1
```

Install the required packages:

```powershell
python -m pip install torch torchvision pillow
```

## Run the Application

From the project folder, run:

```powershell
python "Program\waste_classifier_app.py"
```

Keep `waste_classifier_app.py` and `waste_resnet18.pth` in the same `Program` folder.

## How to Use

1. Start the application.
2. Select **Select Image**.
3. Choose a waste image from your computer.
4. Review the main classification, confidence, top predictions, and disposal guidance.

## Model

The application loads `waste_resnet18.pth` and validates that it contains:

- The expected six waste class names
- The trained ResNet18 model weights

The model runs on GPU when CUDA is available; otherwise, it runs on CPU. Images are resized to `224 x 224` pixels and normalized before inference.

## Training

Model training and evaluation are documented in [`Program/programe.ipynb`](./Program/programe.ipynb).
