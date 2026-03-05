# resnet18-data-augmentation-comparison
Comparative study of data augmentation techniques (Mixup, AugMix) for CIFAR-10 image classification using ResNet18 implemented in PyTorch.

## Project Overview

Data augmentation is a crucial technique in deep learning that helps improve model generalization and robustness. This project performs a comparative analysis of different augmentation techniques applied during the training of a ResNet18 convolutional neural network.

The study evaluates the performance of a baseline model trained without augmentation and compares it with models trained using advanced augmentation techniques such as Mixup and AugMix. The goal is to analyze how these augmentation strategies affect classification accuracy, training stability, and model robustness.

Experiments were conducted using the CIFAR-10 dataset and implemented using the PyTorch deep learning framework.

## Dataset

This project uses the **CIFAR-10 dataset**, a widely used benchmark dataset for image classification tasks.

Dataset Details:
- 60,000 color images
- 10 different classes
- Image size: 32x32 pixels
- 50,000 training images
- 10,000 test images

Classes included:
- Airplane
- Automobile
- Bird
- Cat
- Deer
- Dog
- Frog
- Horse
- Ship
- Truck

## Model Architecture

This project uses the ResNet18 deep convolutional neural network architecture.

ResNet (Residual Network) introduces skip connections that help mitigate the vanishing gradient problem and allow deeper networks to be trained efficiently.

Key characteristics:

• Residual learning using skip connections
• Efficient training for deep networks
• High performance on image classification tasks

The model was implemented using PyTorch and trained on the CIFAR-10 dataset.

## Data Augmentation Techniques

The project compares the following augmentation strategies:

Baseline Model
The model is trained on the original dataset without applying any augmentation techniques. This serves as a reference point for evaluating improvements.

Mixup
Mixup is a data augmentation technique that creates new training samples by combining pairs of images and their corresponding labels. It improves generalization and helps reduce overfitting.

AugMix
AugMix generates augmented images by applying a combination of multiple augmentation operations and mixing them together. It is designed to improve model robustness and stability.

## Project Workflow

The workflow followed in this project includes:
Loading the CIFAR-10 dataset
Data preprocessing and normalization
Implementing the ResNet18 architecture
Training a baseline model without augmentation
Training models using Mixup augmentation
Training models using AugMix augmentation
Evaluating model performance
Visualizing training and validation metrics
Comparing the results of different techniques

## Project Structure

resnet18-cifar10-augmentation-study

dataset/
models/
notebooks/
results/
train.py
evaluate.py
requirements.txt
README.md

## Installation

Clone the repository:

git clone https://github.com/wyashverma/resnet18-cifar10-augmentation-study.git

Move into the project directory:

cd resnet18-cifar10-augmentation-study

Install dependencies:

pip install -r requirements.txt

## Running the Project

Train the model:

python train.py

Evaluate the model:

python evaluate.py

## Results and Analysis

The experiments analyze the impact of different augmentation techniques on model performance.

Evaluation metrics include:

• Training accuracy
• Validation accuracy
• Training loss
• Test accuracy
• Model generalization

The results demonstrate that advanced augmentation techniques such as Mixup and AugMix can improve model performance and robustness compared to the baseline model.

## Visualization

Training and evaluation metrics were visualized using graphs including:

• Training accuracy vs validation accuracy
• Training loss curves
• Model performance comparisons

These visualizations help analyze how augmentation techniques influence the learning behavior of the neural network.

## Technologies Used

Python
PyTorch
NumPy
Matplotlib
Deep Learning
Computer Vision
ResNet18 Architecture

## Key Skills Demonstrated

1. Deep Learning Model Development
- Image Classification
- Data Augmentation Techniques
- Model Training and Evaluation
- Experimental Analysis
- Data Visualization

## Applications

The techniques explored in this project can be applied in many real-world computer vision systems such as:

• Autonomous driving perception systems
• Medical image analysis
• Security and surveillance systems
• Industrial defect detection
• Object recognition systems

## Future Improvements

Possible extensions of this project include:

• Testing additional augmentation techniques
• Using deeper architectures such as ResNet50
• Training on larger datasets
• Hyperparameter tuning
• Deploying the model as a web application

## Author

Mohit Kumar
B.Tech Computer Science (Machine Learning)

## License

This project is developed for academic and research purposes.
