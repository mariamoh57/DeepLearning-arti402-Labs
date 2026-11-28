# ARTI 402 - Deep Learning Labs 

Welcome to my repository for the **Deep Learning (ARTI 402)** course! 

This repository contains all the lab assignments, algorithm implementations, and projects completed during this course.
The goal of these labs is to bridge the gap between theoretical deep learning concepts and practical, hands-on programming.

## Labs Directory

|  &nbsp;&nbsp;Lab&nbsp;&nbsp;  | Topic | Concepts Covered | Tools Used | Status |
| :---: | :--- | :--- | :--- | :---: |
| **&nbsp;Lab 1&nbsp;** | [From a Single Neuron to a Layer](DeepLearning-Labs/Lab1/arti402_lab1_2240005715.ipynb) | Forward pass, Weights & Biases, Dot Product, Model Parameters Count | `Python`, `NumPy` | Completed |
| **Lab 2** | [Activations, Loss, and How a Network Learns](DeepLearning-Labs/Lab2/arti402_lab2_2240005715.ipynb) | ReLU, Sigmoid, Softmax, Categorical Cross-Entropy, Gradient Descent, Backpropagation | `Python`, `NumPy`, `Matplotlib` | Completed |
| **Lab 3** | [CNN Architecture: The Four Building Blocks](DeepLearning-Labs/Lab3/ARTI402_Lab3_2240005715.ipynb) | Convolution, Max Pooling, Flattening, Feature Extraction, Translation Invariance | `Python`, `NumPy`, `Matplotlib` | Completed |
| **Lab 4** | [Recurrent Networks: RNN, LSTM and GRU](DeepLearning-Labs/Lab4/ARTI402_Lab4_2240005715.ipynb) | Sequential Data, Weight Sharing over Time, Memory Gates, Vanishing Gradients | `Python`, `NumPy`, `Matplotlib` | Completed |
| **Lab 5** | [Optimizers: SGD, Momentum, RMSProp, and Adam](DeepLearning-Labs/Lab5/ARTI402_Lab5_2240005715.ipynb) | Gradient Descent Variants, Mini-batches, Learning Rate Decay, Adaptive Optimization | `Python`, `NumPy`, `Matplotlib` | Completed |
| **Lab 6** | [Regularization: Closing the Gap](DeepLearning-Labs/Lab6/arti402_Lab6_2240005715.ipynb) | L1 & L2 Regularization, Dropout, Weight Initialization, Batch Normalization, Overfitting Detection | `Python`, `NumPy`, `Matplotlib` | Completed |
| **Lab 7** | [TensorFlow and Keras](DeepLearning-Labs/Lab7/arti402_Lab7_2240005715.ipynb) | Keras Workflow (Build, Compile, Fit, Evaluate), Framework Layers & Optimizers, Early Stopping Callbacks, `tf.data.Dataset`, Model Saving & Reloading | `Python`, `TensorFlow`, `Keras` | Completed |
| **Lab 8** | *PyTorch Training Loop (Reference)* | PyTorch Autograd, custom training loops, Tensors vs Arrays, DataLoaders, `nn.Module` | `Python`, `PyTorch` | Reference |
| **Lab 9** | *Autoencoders (Reference)* | Unsupervised Representation Learning, Encoder/Decoder architecture, Denoising Autoencoders, Bottleneck Compression | `Python`, `PyTorch` | Reference |
| **Lab 10** | [Attention: Letting the Network Look Back](DeepLearning-Labs/Lab10/ARTI402_Lab10_2240005715.ipynb) | Scaled Dot-Product Attention, Query-Key-Value (QKV), Self-Attention, Causal Masking | `Python`, `NumPy`, `Matplotlib` | Completed |
| **&nbsp;&nbsp;Lab 11&nbsp;&nbsp;** | [Generative Models: VAEs and GANs](DeepLearning-Labs/Lab11/ARTI402_Lab11_2240005715.ipynb) | Variational Autoencoders (VAEs), Reparameterization Trick, KL Divergence, Posterior Collapse, Latent Space Interpolation, 1D GANs | `Python`, `NumPy`, `Scikit-Learn`, `Matplotlib` | Completed |

## Technologies & Tools

- **Programming Language:** Python 3
- **Libraries:** NumPy, Matplotlib (More industry-standard frameworks to be added soon)
- **Environment:** Jupyter Notebook

## 💡 Key Learnings & Implementations
- **Foundations:** Implementing mathematical models of neurons, forward passes, and dimensionalities in batched data processing from scratch.
- **Optimization & Learning:** Measuring model performance using Categorical Cross-Entropy loss, applying Gradient Descent, and deriving Backpropagation manually using the chain rule.
- **Computer Vision (CNNs):** Building the four core blocks of Convolutional Neural Networks (Filtering, Pooling, Flattening, Dense) to achieve translation invariance and feature extraction.
- **Sequential Data (RNNs):** Implementing RNN and LSTM cells to handle variable-length sequences, understanding the vanishing gradient problem, and utilizing gates for long-term and short-term memory.
- **Advanced Optimizers:** Developing optimizers from scratch (SGD with Momentum, RMSProp, Adam) to solve complex optimization challenges like zig-zagging and adapting step sizes per parameter.
- **Deep Learning Frameworks (TensorFlow/Keras):** Transitioning from NumPy scratch implementations to high-level framework workflows. Designing architectures using `keras.Sequential`, managing optimization with pre-built callbacks (like Early Stopping), and handling input pipelines efficiently with `tf.data`.
- **Unsupervised Representation Learning:** Understanding Autoencoders for dimensionality reduction, feature extraction without labels, and implementing denoising autoencoders in PyTorch to increase robustness against input corruption.
- **Attention Mechanisms & Transformers:** Building scaled dot-product attention from scratch using NumPy, understanding the Query-Key-Value (QKV) mechanism, implementing self-attention, and applying causal masks for autoregressive text generation.
- **Generative Models (VAEs & GANs):** Implementing Variational Autoencoders from scratch using NumPy (reparameterization trick, KL divergence, $\beta$-VAE trade-offs, and latent space interpolation) alongside building a 1D Generative Adversarial Network (Generator vs. Discriminator) to model data distributions.
  
---
  
**Maria Mohammed Al-Sadiq  7FA01**  
