# MNIST Handwritten Digit Classifier

A Deep Learning project that uses TensorFlow and Keras to recognize handwritten digits (0–9) from the MNIST dataset.

The goal of this project was to build a neural network, understand how Batch Normalization and Dropout work, and evaluate how accurately the model can classify handwritten digits.

The model achieved **97.72% test accuracy** on the MNIST test dataset.

## Project Overview

The MNIST dataset contains 70,000 grayscale images of handwritten digits. Each image is 28 × 28 pixels and belongs to one of ten classes (0–9).

In this project, I used a Deep Neural Network built with TensorFlow/Keras. The model learns patterns from the training images and predicts the corresponding digit for unseen images.

### Key Highlights

- Built a Deep Neural Network using TensorFlow and Keras.
- Applied image normalization and flattening.
- Used three Dense hidden layers.
- Implemented Batch Normalization and Dropout to support more stable training and reduce overfitting.
- Trained the model for 15 epochs.
- Evaluated performance using test accuracy and loss.
- Achieved **97.72% test accuracy**.

## Model Architecture

The model uses a Sequential architecture with three hidden Dense layers and a Softmax output layer.

![MNIST Model Architecture](images/model_architecture.png)

### Layer-by-Layer Structure

| Layer | Configuration |
|---|---|
| Input | 784 features (28 × 28 flattened image) |
| Dense Layer 1 | 128 units, ReLU |
| Batch Normalization | After Dense Layer 1 |
| Dropout | 30% |
| Dense Layer 2 | 64 units, ReLU |
| Batch Normalization | After Dense Layer 2 |
| Dropout | 30% |
| Dense Layer 3 | 32 units, ReLU |
| Dropout | 20% |
| Output Layer | 10 units, Softmax |

**Model parameters:**
- Total parameters: 111,914
- Trainable parameters: 111,530
- Non-trainable parameters: 384

## Dataset

The project uses the MNIST dataset provided directly through `tensorflow.keras.datasets`.

- Training images: 60,000
- Testing images: 10,000
- Image dimensions: 28 × 28 pixels
- Color format: Grayscale
- Number of classes: 10 (digits 0–9)

The dataset is loaded through the Keras API, so a separate dataset download is not required.

## Data Preprocessing

Before training, I prepared the image data through the following steps:

1. Loaded the MNIST dataset using TensorFlow/Keras.
2. Normalized pixel values from the range 0–255 to 0–1.
3. Converted the image data to `float32`.
4. Flattened each 28 × 28 image into a 784-feature vector to make it suitable for the Dense neural network.

## Model Training

The model was compiled with:

- **Optimizer:** Adam
- **Loss Function:** Sparse Categorical Crossentropy
- **Evaluation Metric:** Accuracy
- **Epochs:** 15
- **Batch Size:** 128
- **Validation Split:** 20%

Batch Normalization was included after the first two Dense layers. Dropout was applied at different stages to help reduce overfitting.

## Results and Evaluation

After training, I evaluated the model using the separate MNIST test dataset.

| Evaluation Metric | Result |
|---|---:|
| Test Loss | 0.0812 |
| Test Accuracy | 97.72% |
| Manual Prediction Accuracy | 97.72% |

The model correctly classified a large proportion of unseen handwritten digit images.

### Training and Validation Accuracy

![Training and Validation Accuracy](images/training_validation_accuracy.png)

### Training and Validation Loss

![Training and Validation Loss](images/training_validation_loss.png)

### Sample MNIST Digit

![Sample MNIST Digit](images/sample_mnist_digit.png)

## Technologies Used

- Python
- TensorFlow
- Keras
- NumPy
- Matplotlib
- Scikit-learn
- Google Colab / Jupyter Notebook

## Project Structure

```text
mnist-handwritten-digit-classifier/
│
├── images/
│   ├── model_architecture.png
│   ├── training_validation_accuracy.png
│   ├── training_validation_loss.png
│   └── sample_mnist_digit.png
│
├── mnist_handwritten_digit_classifier.ipynb
├── README.md
├── requirements.txt
└── .gitignore
```

## What I Learned

Through this project, I gained practical experience with:

- Building a Deep Neural Network using TensorFlow/Keras.
- Understanding Dense layers and activation functions.
- Applying Batch Normalization and Dropout.
- Preparing image data for neural network training.
- Monitoring training and validation performance.
- Evaluating a classification model on unseen data.

This project helped me strengthen my understanding of Deep Learning and gave me practical experience in building and evaluating an image classification model.
