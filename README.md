# 🐶🐱 CNN Cat vs Dog Classifier

This project implements a Convolutional Neural Network (CNN) using TensorFlow/Keras to classify images of cats and dogs. The model achieves high accuracy and demonstrates the effectiveness of deep learning for image recognition tasks.

---

## 📂 Dataset
- Source: Kaggle Cat vs Dog dataset
- Total images: 25,000 (12,500 cats & 12,500 dogs)
- Split: 80% training, 20% validation/testing

---

## ⚙️ Tools & Libraries
- Python
- TensorFlow / Keras
- OpenCV, NumPy, Matplotlib

---

## 🚀 Model Architecture
- Input: 128×128 RGB images
- Convolutional + MaxPooling layers
- Fully connected dense layers
- Output: Binary classification (Cat 🐱 or Dog 🐶)

---

## 📊 Results
- Training Accuracy: ~95%
- Validation Accuracy: ~90%
- Loss decreased steadily across epochs

---

## 📷 Sample Predictions
*(Insert screenshot of cat vs dog predictions)*  
![Prediction Example](/prediction_sample.png)

---

## ▶️ How to Run
```bash
git clone https://github.com/Sunita10Sonar/CNN-Cat-vs-Dog-Classifier.git
cd CNN-Cat-vs-Dog-Classifier
pip install -r requirements.txt
jupyter notebook CNN_Cat_vs_dog.ipynb
