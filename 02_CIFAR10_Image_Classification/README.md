# CIFAR-10 Image Classification (PyTorch)

A simple CNN-based classifier for the CIFAR-10 dataset implemented in PyTorch.

## Features
- End-to-end workflow: data loading → model definition → training → evaluation
- Visualizes sample images
- Saves trained model for reuse
- Easy to run on CPU or GPU

## Requirements
- Python 3.10+
- PyTorch
- torchvision
- matplotlib
- numpy

## Installation
```bash
conda create -n cifar10 python=3.10 -y
conda activate cifar10
pip install torch torchvision matplotlib numpy
