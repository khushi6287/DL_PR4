# PR 4 — CNN from Scratch (CIFAR-10)

**Subject:** Deep Learning  
**Project:** Practical Report 4  
**Language:** Python

## Objective

Build and evaluate Convolutional Neural Network (CNN) models to classify CIFAR-10 images into 10 categories.

## Dataset

- **Name:** CIFAR-10
- **Source:** Built into TensorFlow/Keras
- **Training images:** 50,000
- **Test images:** 10,000
- **Image size:** 32 × 32 RGB
- **Classes:** Airplane, Automobile, Bird, Cat, Deer, Dog, Frog, Horse, Ship and Truck

## Topics Covered

- Loading and preprocessing CIFAR-10
- Convolution operation, padding and strides
- MaxPooling and AveragePooling
- Flatten layer
- LeNet-5 and a custom CNN
- CNN backpropagation
- Data augmentation
- Transfer learning with MobileNetV2
- Feature extraction and fine-tuning
- Residual connections
- Model evaluation and comparison

## Tools and Libraries

- Python 3
- TensorFlow / Keras
- NumPy
- pandas
- scikit-learn
- Matplotlib
- SciPy

## How to Run

1. Install the required libraries:
   ```bash
   pip install -r requirements.txt
   ```
2. Open `DL_PR4A.ipynb` in Jupyter Notebook or Google Colab.
3. Run the notebook cells from top to bottom.
4. Review the training plots, confusion matrix, misclassified images and model comparison.
5. Check the saved model files in the output folder.

The CIFAR-10 dataset is loaded directly through TensorFlow/Keras.

## Main Notebook

`DL_PR4.ipynb`

## Expected Outputs

- CIFAR-10 sample image grid and pixel histograms
- Convolution and feature-map visualisations
- CNN model summaries and parameter counts
- Training and validation accuracy/loss plots
- Confusion matrix and misclassified image examples
- Data augmentation comparison
- MobileNetV2 feature-extraction and fine-tuning results
- Saved trained model

