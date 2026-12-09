# Cats vs Dogs Image Classification

A Deep Learning project focused on binary image classification using Python, TensorFlow, Keras, and MobileNetV2.

The goal of this project is to classify images into two categories: **Cats** and **Dogs**.

## Project Overview

This project uses Transfer Learning with a pre-trained MobileNetV2 model to build an image classification system.

The workflow consists of two main stages:

1. Dataset Preparation: Downloading and organizing the Cats vs Dogs dataset.
2. Model Training: Building, training, fine-tuning, and evaluating a deep learning model.

## Technologies Used

- Python
- TensorFlow
- Keras
- NumPy
- Matplotlib
- Hugging Face Datasets
- MobileNetV2

## Project Structure

```text
deep_learning_project_cats_vs_dogs/
│
├── data.ipynb
├── model.ipynb
├── README.md
├── requirements.txt
├── .gitignore
│
└── cat_vs_dog_dataset/
    ├── cats/
    └── dogs/
```

## Dataset

The project uses the [Microsoft Cats vs Dogs dataset](https://huggingface.co/datasets/microsoft/cats_vs_dogs), loaded through the Hugging Face Datasets library.

The dataset is organized into two directories:

- `cats/`
- `dogs/`

The dataset files are not included in this repository. They are downloaded and organized locally by running `data.ipynb`.

## Model Architecture

The model is built using MobileNetV2 with ImageNet pre-trained weights.

The original classification head is removed, and the following layers are added:

- MobileNetV2 feature extractor
- Global Average Pooling
- Dense output layer with Sigmoid activation

The model uses Binary Crossentropy as its loss function and Accuracy as its evaluation metric.

## Training Process

The training process consists of two stages:

### 1. Initial Training

- Load MobileNetV2 with ImageNet weights.
- Freeze the pre-trained MobileNetV2 layers.
- Train the newly added classification layers.

### 2. Fine-Tuning

- Unfreeze the last six layers of MobileNetV2.
- Use a lower learning rate.
- Continue training to adapt the pre-trained model to the Cats vs Dogs dataset.

## Data Preparation

The dataset is divided into:

- Training set
- Validation set
- Test set

A 25% validation split is used. Additionally, 640 images are separated from the remaining training subset for testing.

Images are resized to 160 × 160 pixels and normalized to the range [-1, 1].

## Installation

Clone or download this repository, then install the required dependencies:

```bash
pip install -r requirements.txt
```

## How to Run

1. Open `data.ipynb`.
2. Run the notebook to download and organize the dataset.
3. Open `model.ipynb`.
4. Run the notebook cells to load the dataset, build the model, train it, and evaluate its performance.

Make sure both notebooks are executed from the project root directory.

## Project Goals

This project was developed to gain practical experience in:

- Deep Learning
- Convolutional Neural Networks (CNNs)
- Transfer Learning
- Fine-Tuning
- Image Classification
- TensorFlow and Keras

## Author

**Ilia Khatami**

GitHub: https://github.com/ilibili22
