# CIFAR-10 Image Classification with CNN

## Project Objective

The goal of this project was to build and train a Convolutional Neural Network (CNN) from scratch using **TensorFlow** and **Keras** to classify images from the CIFAR-10 dataset. The target was to achieve a test accuracy of over **75%**.

## Final Results

* **Test Accuracy:** ~82.4%
* **Target Accuracy:** >75%
* **Epochs Trained:** 50
* **Best Model Saved:** `best_cifar10_model.keras`

## Architecture Justification

* **Layer Structure:** Used three `Conv2D` layers with an increasing number of filters (32, 64, 128) to capture progressively complex visual patterns.
* **Regularization:** Implemented `Dropout(0.3)` and **Real-time Data Augmentation** (rotation, width/height shifts, and horizontal flips) to mitigate overfitting.
* **Optimization:** Employed the `Adam` optimizer and a `ReduceLROnPlateau` callback to adjust the learning rate dynamically when the validation loss plateaued.

## Visualizations Included

1. **Training History:** Plots for training vs. validation accuracy and loss.
2. **Confusion Matrix:** A heatmap showing per-class performance and common misclassifications.
3. **Error Analysis:** Visualization of 10 misclassified images with their true vs. predicted labels.
4. **Feature Maps:** Extraction of activations from the first convolutional layer to visualize edge and texture detection.

## How to Run

1. Install dependencies: `pip install -r requirements.txt`
2. Open the Jupyter Notebook: `jupyter notebook notebooks/cifar10_cnn_final.ipynb`
3. Run all cells to see the results and visualizations.
