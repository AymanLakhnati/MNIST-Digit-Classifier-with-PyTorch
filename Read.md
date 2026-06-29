# MNIST Digit Classifier with PyTorch

This project is a deep learning practice project focused on building, training, evaluating, and visualizing a neural network using PyTorch.

The goal is to classify handwritten digits from the MNIST dataset using a Multi-Layer Perceptron (MLP). The project covers the complete machine learning workflow: loading data, building the model, training over multiple epochs, evaluating performance, plotting training curves, and visualizing predictions.

## Project Overview

This project trains a neural network to recognize handwritten digits from 0 to 9. It uses PyTorch to define the model architecture, compute the loss, perform backpropagation, and update the model weights using an optimizer.

The project is designed as a practical step in learning how neural networks work in real training workflows.

## What This Project Covers

* Loading and preparing image data
* Creating training and test data loaders
* Defining a neural network architecture with PyTorch
* Using activation functions
* Defining a loss function
* Using an optimizer
* Writing a full training loop
* Evaluating the model on a test set
* Tracking loss and accuracy across epochs
* Plotting training and testing curves
* Visualizing model predictions on sample images

## Model Architecture

The model is a simple Multi-Layer Perceptron (MLP). The input images are flattened before being passed through fully connected layers.

The general architecture follows this structure:

```text
Input Image → Flatten → Linear Layer → ReLU → Linear Layer → ReLU → Output Layer
```

The output layer produces class scores for the 10 possible digit classes:

```text
0, 1, 2, 3, 4, 5, 6, 7, 8, 9
```

## Training Process

The training loop follows the standard PyTorch workflow:

1. Set the model to training mode
2. Loop over batches of images and labels
3. Reset gradients with `optimizer.zero_grad()`
4. Run the forward pass
5. Compute the loss
6. Run backpropagation with `loss.backward()`
7. Update model weights with `optimizer.step()`
8. Track training loss and accuracy

After each epoch, the model is evaluated on the test set.

## Evaluation

The model is evaluated using:

* Test loss
* Test accuracy
* Prediction visualization on sample images

Correct predictions are shown in green, while incorrect predictions are shown in red.

## Visualizations

This project generates visual outputs to better understand model performance:

* `mnist_training_curves.png` — training and test loss/accuracy over epochs
* `mnist_predictions.png` — sample model predictions with confidence scores

These plots help show how the model improves during training and how well it performs on unseen data.

## Technologies Used

* Python
* PyTorch
* TorchVision
* NumPy
* Matplotlib
* Jupyter Notebook

## Project Files

```text
.
├── README.md
├── requirements.txt
├── neuralnt.ipynb
├── mnist_training_curves.png
└── mnist_predictions.png
```

## How to Run the Project

Clone the repository:

```bash
git clone https://github.com/your-username/your-repository-name.git
```

Navigate into the project folder:

```bash
cd your-repository-name
```

Install the required packages:

```bash
pip install -r requirements.txt
```

Open the notebook:

```bash
jupyter notebook neuralnt.ipynb
```

Run the notebook cells from top to bottom.

## Requirements

The main dependencies are:

```text
torch
torchvision
numpy
matplotlib
jupyter
```

## Key Learning Outcomes

Through this project, I practiced:

* Building a neural network with PyTorch
* Understanding the role of training and evaluation modes
* Using loss functions and optimizers
* Applying backpropagation in a real training loop
* Tracking model performance across epochs
* Debugging common tensor shape issues
* Visualizing predictions and confidence scores
* Structuring a machine learning project for GitHub

## Future Improvements

Possible improvements for this project include:

* Testing different neural network architectures
* Adding dropout or batch normalization
* Comparing optimizers such as SGD and Adam
* Training a Convolutional Neural Network (CNN)
* Adding a confusion matrix
* Saving and loading the trained model
* Improving prediction visualizations
* Deploying the model with a simple web interface

## Author

Created by Ayman Lakhnati as part of my AI and machine learning learning journey.
