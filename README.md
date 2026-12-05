# Neural Network Problem Solver – Fashion MNIST

## 1. Project Overview

This project implements a **Sequential Neural Network** using TensorFlow and Keras to classify images from the Fashion MNIST dataset into 10 clothing categories.

The model receives grayscale images of size 28 × 28 pixels and predicts the corresponding clothing category.

## 2. Dataset

The Fashion MNIST dataset contains:

- 60,000 training images
- 10,000 testing images
- Image dimensions: 28 × 28 pixels
- 10 clothing categories
- Grayscale pixel values normalized to the range [0, 1]

The 10 classes are:

1. T-shirt/top
2. Trouser
3. Pullover
4. Dress
5. Coat
6. Sandal
7. Shirt
8. Sneaker
9. Bag
10. Ankle boot

### Sample Images

![Fashion MNIST Sample Images](sample_images.png)

## 3. Installation and Setup

### Requirements

- Python 3
- TensorFlow
- NumPy
- Matplotlib
- Seaborn
- Scikit-learn
- Jupyter Notebook

### Install Dependencies

```bash
pip install tensorflow scikit-learn seaborn matplotlib numpy jupyter
```

### Run the Project

1. Clone the repository.
2. Open the project directory.
3. Start Jupyter Notebook or open the notebook in VS Code.
4. Open `fashion_mnist_nn.ipynb`.
5. Run all cells to reproduce the results.

```bash
jupyter notebook
```

## 4. Model Architecture

The model is built using the Keras Sequential API.

### Architecture Summary

| Layer (Type) | Output Shape | Parameters |
|---|---:|---:|
| Flatten | (None, 784) | 0 |
| Dense (128, ReLU) | (None, 128) | 100,480 |
| Dropout (0.2) | (None, 128) | 0 |
| Dense (10, Softmax) | (None, 10) | 1,290 |
| **Total Parameters** | | **101,770** |

### Layer Explanation

- **Input:** `keras.Input(shape=(28, 28))` defines the input image dimensions.
- **Flatten:** Converts each 28 × 28 image into a one-dimensional vector containing 784 values.
- **Dense (128, ReLU):** Learns patterns and relationships in the image data.
- **Dropout (0.2):** Randomly disables 20% of the neurons during training to help reduce overfitting.
- **Dense (10, Softmax):** Produces probabilities for the 10 clothing categories.

### Why These Parameters Were Selected

- **Adam optimizer:** An adaptive optimization algorithm that adjusts learning rates during training and works effectively for neural network optimization.
- **Sparse Categorical Crossentropy:** Suitable for multi-class classification when class labels are represented as integers.
- **15 Epochs:** Provides multiple training iterations while allowing training and validation performance to be monitored.
- **Validation Split = 0.2:** Reserves 20% of the training data for validation to monitor how well the model generalizes to unseen examples.
- **Dropout = 0.2:** Helps reduce overfitting by preventing the network from relying too heavily on particular neurons.

## 5. Training Performance

The model was trained for 15 epochs. Training and validation accuracy and loss were monitored throughout the process.

![Training Accuracy and Loss](loss_accuracy.png)

### Observations

- Training accuracy increased throughout training.
- Training loss generally decreased.
- Validation accuracy reached approximately 88.88% in the reported training run.
- The validation metrics fluctuated slightly, indicating that the model's generalization performance did not improve uniformly in every epoch.
- The difference between training and validation performance suggests some potential overfitting.

## 6. Model Evaluation

The model was evaluated using the separate Fashion MNIST test dataset.

| Metric | Result |
|---|---:|
|| Test Accuracy | **87.93%** |
| Test Loss | **0.3558** |

The model achieved 87.97% accuracy on 10,000 unseen test images.

## 7. Classification Report

The classification report provides Precision, Recall, and F1-score for each clothing category.

| Class | Precision | Recall | F1-score |
|---|---:|---:|---:|
| T-shirt/top | 0.81 | 0.84 | 0.82 |
| Trouser | 0.98 | 0.97 | 0.98 |
| Pullover | 0.76 | 0.82 | 0.79 |
| Dress | 0.93 | 0.84 | 0.88 |
| Coat | 0.80 | 0.81 | 0.80 |
| Sandal | 0.98 | 0.96 | 0.97 |
| Shirt | 0.68 | 0.68 | 0.68 |
| Sneaker | 0.93 | 0.97 | 0.95 |
| Bag | 0.98 | 0.97 | 0.97 |
| Ankle boot | 0.97 | 0.95 | 0.96 |

- **Best-performing category:** Trouser, with an F1-score of 0.98.
- **Most challenging category:** Shirt, with an F1-score of 0.68.

## 8. Confusion Matrix

The confusion matrix illustrates the relationship between actual and predicted clothing categories. Values outside the main diagonal represent incorrect classifications.

![Fashion MNIST Confusion Matrix](confusion_matrix.png)

## 9. Individual Prediction Example

The following example demonstrates the model's prediction for one test image.

![Prediction Example](prediction_example.png)

| Prediction Detail | Result |
|---|---|
| True Label | Ankle boot |
| Predicted Label | Ankle boot |
| Confidence | **99.20%** |

The model correctly classified this test image as an Ankle boot with a prediction confidence of 99.20%.

## 10. Conclusion

This project demonstrates how a basic feedforward neural network can be used for multi-class image classification.

The model achieved 87.97% test accuracy. It performed particularly well on categories such as Trouser, Sandal, and Bag, while Shirt was more challenging to classify.

The results show that a Dense neural network with Dropout can learn useful patterns from Fashion MNIST images, although visually similar clothing categories remain challenging.