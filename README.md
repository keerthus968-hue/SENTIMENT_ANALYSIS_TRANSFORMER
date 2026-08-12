# Introduction to Neural Networks – Case Study

## Project Overview

**Introduction to Neural Networks** is a hands-on Deep Learning case study that demonstrates how a neural network can be developed and progressively optimized for **handwritten digit classification** using the **MNIST dataset**. The project focuses on understanding the fundamental concepts of neural networks and experimentally evaluating how different training configurations affect model performance.

The **MNIST dataset** contains **70,000 handwritten digit images** representing digits from **0 to 9**. Each image has a resolution of **28 × 28 pixels**, with pixel intensity values ranging from **0 to 255**.

## Objective

The primary objective of this case study is to understand the practical implementation of neural networks and analyze how different **hyperparameters, batch sizes, epochs, hidden layers, number of neurons, and activation functions** influence training and validation performance.

Rather than building only one model, the project follows an experimental approach by developing multiple neural network configurations and comparing their results to identify effective model-building strategies.

## Methodology

The project begins with loading and exploring the MNIST dataset, visualizing handwritten digit samples, and examining the distribution of images across different classes. The images are then prepared for neural network training.

Multiple neural network architectures are developed using **TensorFlow and Keras**. The experiments investigate the effect of:

* Number of training epochs
* Batch size
* Gradient Descent vs. Stochastic Gradient Descent
* Number of hidden layers
* Number of neurons
* Activation functions such as **Sigmoid, Tanh, and ReLU**
* Different neural network architectures

The models are trained using **Categorical Cross-Entropy loss**, **SGD optimizer**, and **Softmax activation** in the output layer for multi-class digit classification.

## Model Experiments

The case study progresses from a simple baseline neural network to more complex architectures. Initially, a baseline model without hidden layers is evaluated. The experiments then explore smaller batch sizes, increased epochs, hidden layers, different neuron counts, and alternative activation functions.

A key observation is that reducing the batch size from the full training dataset to **32** significantly improves the rate of learning. The experiments also demonstrate that increasing the number of epochs can improve training accuracy, but excessive training may lead to overfitting when validation performance stops improving.

Different activation functions are also compared. **Tanh and ReLU** demonstrate better performance than Sigmoid in the tested configurations. Adding additional hidden layers provides further improvement when combined with appropriate hyperparameter choices.

## Key Findings

The experiments provide several important insights:

* The baseline model initially achieved **less than 20% accuracy**.
* Using smaller batches with Stochastic Gradient Descent substantially improved learning performance.
* Batch sizes such as **32 and 64** provided better overall performance than using the entire dataset as one batch.
* Increasing epochs improves training accuracy but does not necessarily improve validation accuracy.
* Larger training durations can increase the risk of overfitting.
* **Tanh and ReLU** performed better than Sigmoid in the tested hidden-layer configurations.
* Carefully selected hidden layers, neurons, activation functions, batch size, and epochs collectively influence neural network performance.
* The final experiments achieved approximately **97%–98% validation accuracy**, while training accuracy reached **100%** in the later configuration.

## Project Outcome

This case study provides practical experience in designing, training, evaluating, and optimizing neural networks. It demonstrates that neural network performance depends not only on the architecture but also on appropriate **hyperparameter selection and systematic experimentation**.

The project highlights the importance of balancing **model accuracy, validation performance, training time, and overfitting** when developing Deep Learning models for real-world applications.

## Technologies Used

**Python | NumPy | Pandas | Matplotlib | Seaborn | TensorFlow | Keras | Scikit-learn | Jupyter Notebook**

**Project Focus:** Deep Learning | Neural Networks | MNIST Classification | Handwritten Digit Recognition | Hyperparameter Tuning | Gradient Descent | SGD | Activation Functions | Model Optimization
