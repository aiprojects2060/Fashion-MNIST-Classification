# Fashion MNIST Classification Project

This repository contains the completion of the Fashion MNIST Classification project. The objective of this project is to build a convolutional neural network (CNN) using PyTorch to classify images from the Fashion-MNIST dataset.

## Project Structure

The project was divided into two submission options:

### Option 1 – AI-Graded
Contains the auto-graded Jupyter Notebook submission.
- `Option 1 – AI-Graded/Fashion MNIST Classification.ipynb`: A complete notebook that includes:
  - Downloading and preparing the Fashion-MNIST dataset.
  - Displaying sample images from the validation set.
  - Designing a custom CNN architecture (`CNN` class) with convolutional, max pooling, and fully connected layers.
  - Training the model for 10 epochs using `CrossEntropyLoss` and standard SGD optimizer.
  - Evaluating the model and tracking cost and accuracy.
  - Plotting the cost and accuracy over the training epochs.

### Option 2 – Peer-Reviewed
Contains screenshots and plots replicating the required outputs for the peer-reviewed assignment submission.
- **Validation Dataset Screenshots:**
  - `Option 2 – Peer-Reviewed/validation_image_0.png`
  - `Option 2 – Peer-Reviewed/validation_image_1.png`
  - `Option 2 – Peer-Reviewed/validation_image_2.png`
  - These images show the first three items of the validation dataset along with their true labels.
- **Training Metrics Plot:**
  - `Option 2 – Peer-Reviewed/cost_accuracy_plot.png`
  - A dual-axis plot demonstrating the decreasing cost and the increasing accuracy (reaching >85%) over the 10 training epochs.

## Requirements
- Python 3.8+
- PyTorch
- Torchvision
- Matplotlib
- Numpy
- Jupyter Notebook

## Running the Code
To execute the project notebook locally:
1. Clone this repository.
2. Install the necessary dependencies (e.g., `pip install torch torchvision matplotlib numpy jupyter`).
3. Open the notebook situated in `Option 1 – AI-Graded/` using Jupyter or your preferred IDE.
4. Run all cells to download the dataset, train the CNN model, and visualize the results.
