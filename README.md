# Rice Leaf Disease Detection using Deep Learning

## 📌 Project Overview
This project focuses on automating the detection of crop diseases using computer vision. It implements a Deep Learning model to classify 4 distinct types of rice leaf diseases, helping farmers identify crop issues early and minimize agricultural losses.

## 🛠️ Tech Stack & Tools
* **Language:** Python
* **Libraries:** TensorFlow, Keras, NumPy, OpenCV, Matplotlib, Seaborn
* **Environment:** Jupyter Notebook

## 📊 Dataset & Preprocessing
* **Image Augmentation:** Applied rotation, zooming, flipping, and shearing to artificially expand the dataset and prevent overfitting.
* **Image Resizing:** Standardized all images to a uniform resolution for optimized training speed and consistency.

## 🧠 Model Architecture & Methodology
* Developed a custom **Convolutional Neural Network (CNN)** architecture to extract spatial features from the leaf images.
* Implemented Max-Pooling layers for spatial reduction and Dropout layers to control regularization.
* Optimized using the **Adam optimizer** and Sparse Categorical Cross-Entropy loss function.

## 🚀 Key Results
* Successfully classified the diseases with high precision.
* Achieved a validation accuracy of **89.99%**.
