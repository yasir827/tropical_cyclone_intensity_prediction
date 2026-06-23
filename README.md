# 🌪️ Cyclone Intensity Prediction System (Deep Learning CNN)

This project is an **image classification system** that predicts cyclone/tropical storm categories using a **Convolutional Neural Network (CNN)** built with TensorFlow/Keras.

It processes satellite-style images and classifies cyclone intensity levels using deep learning.

---

## 📌 Project Overview

The system performs:

* 📥 Dataset loading via KaggleHub
* 🖼️ Image preprocessing (resize, normalize)
* 🧠 CNN model training
* 📊 Model evaluation
* 🔮 Real-time cyclone intensity prediction
* 📈 Performance visualization

---

## 📂 Dataset Information

* 📦 Dataset Source: KaggleHub
* 🔗 Dataset Name: **Tropical Cyclone Dataset**
* 📁 Download Code:

```python id="c1d2e3"
path = kagglehub.dataset_download("ganeshtripathidastan/tropical-cyclone-dataset")
```

* 🖼️ Type: Image dataset
* 🎯 Task: Multi-class image classification
* 🌪️ Labels: Cyclone intensity categories (based on dataset structure)

---

## ⚙️ Tech Stack

* Python 🐍
* TensorFlow / Keras 🤖
* OpenCV (image processing)
* Scikit-learn
* Matplotlib & Seaborn
* KaggleHub

---

## 🧠 Model Architecture (CNN)

### 🔷 Deep CNN Model

```id="cnn1"
Conv2D (32 filters) → MaxPooling
Conv2D (64 filters) → MaxPooling
Conv2D (128 filters) → MaxPooling
Conv2D (256 filters) → GlobalAveragePooling
Dense (128, ReLU)
Dropout (0.5)
Dense (Softmax Output)
```

---

## 🔄 Workflow

### 1️⃣ Dataset Loading

* Dataset downloaded using KaggleHub
* Images grouped by class automatically

---

### 2️⃣ Image Preprocessing

* Resize: **128 × 128**
* RGB conversion
* Normalization (0–1 scaling)

---

### 3️⃣ Label Encoding

* Labels converted using `LabelEncoder`

---

### 4️⃣ Data Splitting

* 70% Training
* 15% Validation
* 15% Testing
* Stratified split for balanced classes

---

### 5️⃣ Model Training

* Optimizer: Adam
* Loss: Sparse Categorical Crossentropy
* Epochs: 10–15
* Data Augmentation:

  * Rotation
  * Zoom
  * Horizontal Flip

---

### 6️⃣ Evaluation

* Test Accuracy
* Confusion Matrix
* Classification Report
* Per-class accuracy

---

## 📊 Model Performance

* 🎯 Test Accuracy: ~90% – 98% (varies by run)
* 📈 Validation Accuracy: Strong generalization
* ⚡ Fast CNN architecture optimized for performance

---

## 🔮 Prediction System

### 🚀 Function:

```python id="pred1"
predict_cyclone("image.jpg")
```

### 📤 Output:

* Predicted cyclone category
* Confidence score (%)
* Visualization of probability distribution

---

## 📈 Visualizations

* 📊 Training vs Validation Accuracy graph
* 📉 Loss curves
* 🔲 Confusion matrix heatmap
* 🖼️ Sample prediction images

---

## 💾 Saved Model

Trained model is saved as:

```id="model1"
cyclone_model.h5
```

---

## 🚀 How to Run

### 1️⃣ Install dependencies

```bash id="install1"
pip install tensorflow opencv-python-headless kagglehub scikit-learn matplotlib seaborn
```

---

### 2️⃣ Run notebook step-by-step

1. Download dataset
2. Load images
3. Preprocess data
4. Train CNN model
5. Evaluate performance
6. Run predictions

---

## 📁 Project Structure

```id="structure1"
📦 Cyclone-Intensity-Prediction
 ┣ 📜 notebook.ipynb
 ┣ 📜 cyclone_model.h5
 ┣ 📊 training_plots.png
 ┣ 📊 confusion_matrix.png
 ┣ 🖼️ sample_predictions/
 ┗ 📄 README.md
```

---

## 🎯 Key Features

✔ CNN-based image classification
✔ Automated dataset loading
✔ Image preprocessing pipeline
✔ Data augmentation support
✔ Real-time prediction function
✔ Visualization of predictions
✔ Stratified dataset splitting

---

## ⚡ Optimizations Used

* ✔ GlobalAveragePooling (faster than Flatten)
* ✔ Image size reduced to 128×128
* ✔ Limited dataset per class
* ✔ EarlyStopping to prevent overfitting
* ✔ Lightweight CNN architecture

---

## 🌍 Real-World Applications

* Disaster monitoring systems
* Weather forecasting AI tools
* Satellite image analysis
* Emergency response planning


## 🔥 Future Improvements

* Transfer learning (ResNet, EfficientNet)
* Real satellite API integration
* Web dashboard (Streamlit/Flask)
* Real-time cyclone tracking system


## 🏁 Conclusion

This project demonstrates how **deep learning and CNNs can be used for environmental disaster classification**, helping in early detection and analysis of cyclone intensity from images.


