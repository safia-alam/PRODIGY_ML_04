# PRODIGY_ML_04
gesture recognition system using the LeapGestRecog dataset

Task 4 – Gesture Recognition
This task implements a gesture recognition system using the LeapGestRecog dataset. The pipeline covers:

Data Loading & Preprocessing:

Convert images to grayscale

Resize to 64×64

Flatten for classical ML models

Model Training:

Logistic Regression for baseline results

Test/train split for evaluation

Evaluation:

Accuracy score

Visualization of sample predictions

Dataset: LeapGestRecog (Kaggle)

Baseline Accuracy: ~85% (reduced dataset for quick iteration).
Scalable To:

Convolutional Neural Networks (CNNs) for higher accuracy

Real-time recognition via webcam integration

How to Run
Download the dataset from Kaggle – LeapGestRecog and extract it into the data/ folder.

Run the Jupyter Notebook cells in sequence:

Cell 1: Import libraries and set parameters

Cell 2: Load and preprocess dataset

Cell 3: Train Logistic Regression model

Cell 4: Evaluate performance

Cell 5: Visualize predictions

To speed up initial testing, limit images per class (as shown in code).

Example Prediction
makefile
Copy
Edit
Predicted: Thumbs Up
Actual: Thumbs Up

Future Improvements
Replace Logistic Regression with CNN architecture (e.g., TensorFlow/Keras)

Apply data augmentation for robustness

Optimize for real-time inference on low-power devices
