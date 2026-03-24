# Pneumonia Prediction from Chest X-Ray Images

This project uses deep learning to classify chest X-ray images into two categories: `NORMAL` and `PNEUMONIA`.

The notebook explores a full medical imaging workflow, including dataset inspection, preprocessing, model training, evaluation, and Grad-CAM visualization for interpretability.

## Features

- Binary image classification for pneumonia detection
- Comparison of a custom CNN and transfer learning with ResNet18
- Data augmentation and image preprocessing
- Training and validation curve analysis
- Accuracy, precision, recall, F1-score, and confusion matrix evaluation
- Grad-CAM visual explanations

## Tech Stack

- Python
- PyTorch
- Torchvision
- OpenCV
- Matplotlib
- Seaborn
- TorchCAM

## Dataset

The raw chest X-ray dataset is not included in this repository to keep the repo lightweight.

Place the dataset inside the `data/` directory before running the notebook, using a structure similar to:

```text
data/
  train/
    NORMAL/
    PNEUMONIA/
  val/
    NORMAL/
    PNEUMONIA/
  test/
    NORMAL/
    PNEUMONIA/
```

## Files

- `pneumonia_prediction.ipynb` - main notebook
- `data/README.md` - dataset placeholder note

## How to Run

1. Add the dataset under `data/`.
2. Install the notebook dependencies.
3. Open `pneumonia_prediction.ipynb`.
4. Run all cells in order.

## Notes

This project is a notebook-based research workflow rather than a packaged application. Its main strength is the end-to-end experimentation process, including both modeling and interpretability.
