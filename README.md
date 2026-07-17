# Day 13: Learning Rate and Optimizer Tuning with CIFAR-10

## Overview

This project explores how learning rate selection and optimizer choice affect the training dynamics of deep neural networks. Using the CIFAR-10 image classification dataset and TensorFlow/Keras, multiple experiments were conducted to understand model convergence, validation performance, and learning rate scheduling techniques.

The notebook demonstrates practical methods for diagnosing training behavior and improving model performance through optimizer comparison and adaptive learning rate reduction.

---

## Objectives

* Load and preprocess the CIFAR-10 dataset.
* Build a Convolutional Neural Network (CNN) for image classification.
* Perform a Learning Rate Range Test.
* Compare Adam and SGD optimizers on the same architecture.
* Apply ReduceLROnPlateau for adaptive learning rate scheduling.
* Analyze validation loss improvements during training.
* Evaluate the final model on unseen test data.

---

## Dataset

**CIFAR-10**

The CIFAR-10 dataset contains 60,000 color images belonging to 10 classes:

* Airplane
* Automobile
* Bird
* Cat
* Deer
* Dog
* Frog
* Horse
* Ship
* Truck

Dataset Characteristics:

* 50,000 training images
* 10,000 testing images
* Image size: 32 × 32 × 3

---

## Technologies Used

* Python
* TensorFlow / Keras
* NumPy
* Pandas
* Matplotlib
* Scikit-learn

---

## Project Workflow

### Data Preparation

* Load CIFAR-10 dataset
* Normalize pixel values
* Visualize sample images

### CNN Model Development

* Build a CNN architecture using Conv2D and MaxPooling layers
* Add fully connected layers for classification
* Compile and train the model

### Learning Rate Analysis

* Run a Learning Rate Range Test
* Monitor loss behavior across different learning rates
* Identify suitable learning rate values

### Optimizer Comparison

Train identical CNN architectures using:

* Adam Optimizer
* SGD Optimizer with Momentum

Compare:

* Validation Accuracy
* Convergence Speed
* Stability During Training

### Learning Rate Scheduling

Implement:

* ReduceLROnPlateau

Features:

* Automatically lowers learning rate when validation loss stops improving
* Helps stabilize training
* Improves convergence on difficult optimization problems

### Model Evaluation

Evaluate the trained model using:

* Test Accuracy
* Test Loss
* Validation Curves
* Learning Rate Analysis

---

## Results

Key observations from this project:

* Learning rate significantly impacts convergence speed and training stability.
* Very high learning rates cause unstable training and loss divergence.
* Very low learning rates slow down optimization.
* Adam generally converges faster than SGD.
* ReduceLROnPlateau improves validation performance by adapting the learning rate during training.
* Proper learning rate scheduling can improve both stability and final accuracy.

---

## Author

Ayesha Faiz

