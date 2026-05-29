# PRODIGY_ML_04

# Hand Gesture Recognition using Support Vector Machine (SVM)

## Overview

This project implements a Hand Gesture Recognition system using Machine Learning.

The model classifies different hand gestures from image data using:

- Image Processing
- Feature Extraction
- Support Vector Machine (SVM)

The system can recognize multiple hand gestures and can be extended for gesture-based human-computer interaction and control systems.

This project focuses on image-based hand gesture recognition. The trained model can be extended for real-time webcam-based gesture control systems and human-computer interaction applications.

---

## Dataset

Dataset contains grayscale hand gesture images divided into 20 gesture classes.

Classes:

0, 1, 2, 3, 4, 5, 6, 7, 8, 9,
10, 11, 12, 13, 14, 15, 16, 17, 18, 19

Each class contains approximately 300 images.

Dataset Structure:

test/
│
├── 0/
├── 1/
├── 2/
├── ...
└── 19/

---

## Technologies Used

- Python
- NumPy
- OpenCV
- Matplotlib
- Scikit-Learn
- Support Vector Machine (SVM)

---

## Project Workflow

### 1. Dataset Loading

Images are loaded from all gesture folders.

### 2. Preprocessing

- Convert images to grayscale
- Resize to 50 × 50 pixels
- Flatten image into feature vector

### 3. Model Training

Support Vector Machine (SVM) classifier is trained using the processed dataset.

### 4. Model Evaluation

Performance is evaluated using:

- Accuracy Score
- Classification Report
- Confusion Matrix

### 5. Prediction

The trained model predicts the gesture class for a new input image.

---

## Results

The model achieved very high classification accuracy on the provided dataset.

Generated Outputs:

- Dataset Distribution Graph
- Model Accuracy Graph
- Classification Report
- Confusion Matrix
- Prediction Result

---

## Screenshots

Screenshots are available in:

SVM_Screenshots/

Files:

- Dataset_Distribution.png
- Model_Accuracy.png
- Classification_Report.png
- Confusion_Matrix.png
- Prediction_Result.png

---

## Project Structure

PRODIGY_ML_04/
│
├── Hand_Gesture_Recognition.ipynb
├── gesture_model.pkl
├── README.md
├── test/
│ ├── 0/
│ ├── 1/
│ ├── ...
│ └── 19/
│
└── SVM_Screenshots/
├── Dataset_Distribution.png
├── Model_Accuracy.png
├── Classification_Report.png
├── Confusion_Matrix.png
└── Prediction_Result.png

---

## Future Improvements

- Real-time webcam gesture recognition
- Gesture-based computer control
- Media control using hand gestures
- Smart home device control
- Deep Learning (CNN) implementation for improved accuracy

---

## Author

Gayatri Gaikwad

Prodigy InfoTech Machine Learning Internship

Task-04: Hand Gesture Recognition using SVM
