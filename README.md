# 🧠 Handwritten Digit Recognition using Deep Learning

## 📌 Project Overview
This project focuses on building a deep learning model to recognize handwritten digits using the MNIST dataset. The model is trained to classify images of digits (0–9) with high accuracy.

---

## 🚀 Objectives
- Load and preprocess image data  
- Build and train a neural network model  
- Evaluate model performance  
- Predict handwritten digits accurately  

---

## 🛠 Tools & Technologies
- Python  
- TensorFlow  
- Keras  
- NumPy  
- Matplotlib  

---

## 📊 Dataset
- **MNIST Dataset**
- 60,000 training images  
- 10,000 testing images  
- Each image is 28x28 pixels (grayscale)  

---

## 🔄 Workflow

### 1. Data Loading
- Loaded dataset using Keras built-in MNIST dataset  

### 2. Data Preprocessing
- Normalized pixel values (0–255 → 0–1)  
- Reshaped data for model input  

### 3. Model Building
- Used a Sequential Neural Network  
- Layers:
  - Flatten layer  
  - Dense layer (ReLU activation)  
  - Output layer (Softmax activation)  

### 4. Model Training
- Optimizer: Adam  
- Loss Function: Sparse Categorical Crossentropy  
- Achieved high accuracy after training  

### 5. Model Evaluation
- Evaluated model on test dataset  
- Generated confusion matrix  

---

## 📈 Results
- Achieved 97% accuracy on test data  
- Model successfully classifies handwritten digits  

---

## 🔢 Sample Prediction

The model correctly identified the handwritten digit:

- **Actual Label:** 9  
- **Predicted Label:** 9  

This demonstrates the model’s ability to accurately recognize handwritten digits.

---

## 📊 Visualizations
- Accuracy and loss graphs  
- Confusion Matrix  
- Sample predictions  

---

## 🧠 Key Learnings
- Understanding of Neural Networks  
- Image data preprocessing  
- Model training and evaluation  
- Performance analysis using confusion matrix  

---

## 🔗 Future Improvements
- Use Convolutional Neural Networks (CNN)  
- Improve accuracy further  
- Deploy model using web application  

---
