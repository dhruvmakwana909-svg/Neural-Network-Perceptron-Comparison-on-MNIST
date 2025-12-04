Neural Network & Perceptron Comparison on MNIST

This project explores and compares classic and neural approaches for image classification using benchmark datasets like MNIST Dataset

 Loads real dataset from TensorFlow using mnist.load_data()
 Preprocesses images (reshape + normalize)
 Implements a from-scratch perceptron class (no built-in model)
 Trains perceptron on 784-D image features
 Applies PCA to compress 784 → 2 and visualizes decision boundary 📊
 Uses neural model MLPClassifier for deeper learning
 Generates activation graphs for:

Sigmoid

Tanh

ReLU
(using Matplotlib)

You coded perceptron yourself instead of using library

You added PCA visualization, which most beginners skip

You compared traditional ML vs neural network

You plotted activation functions to explain model behavior

Uses both TensorFlow and scikit-learn in one project

Decision boundary map makes it research-style impressive

<img width="800" height="600" alt="pca component figgr" src="https://github.com/user-attachments/assets/aeb4b964-89a1-44d0-9bd7-99e5768b4adb" />

<img width="800" height="400" alt="Acivtion function" src="https://github.com/user-attachments/assets/1905bce3-4850-4eef-bd08-ca699ae0814b" />

