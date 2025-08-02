
# 🎵 Music Director Image Classifier – Deep Learning Project

## 📌 Overview

This deep learning project classifies images of music directors using Convolutional Neural Networks (CNNs) implemented in TensorFlow and Keras. It involves image preprocessing, model training, and prediction.

---

## 🎯 Objective

To recognize and classify images of different music directors using a custom-trained CNN model.

---

## 🖼️ Dataset

- A custom dataset of music director images categorized into folders by class (e.g., A.R. Rahman, Ilayaraja, Anirudh, etc.)
- Directory structure expected for training:
  ```
  dataset/
  ├── AR_Rahman/
  ├── Ilayaraja/
  ├── Anirudh/
  └── ...
  ```

---

## 🔍 Workflow

### 1. Image Preprocessing
- Image resizing, scaling, and grayscale conversion using OpenCV
- Data augmentation techniques using Keras

### 2. Model Building
- Built CNN architecture using Keras Sequential API
- Used layers like Conv2D, MaxPooling2D, Flatten, Dense

### 3. Training & Evaluation
- Split dataset into training and validation sets
- Visualized accuracy and loss trends using matplotlib

### 4. Prediction
- Load model and classify test images

---

## ✅ Results

- Achieved good classification accuracy on validation images
- Demonstrated real-time prediction on unseen images

---

## 🛠️ Technologies Used

- Python (Jupyter Notebook)
- Libraries:
  - OpenCV (`cv2`)
  - NumPy
  - TensorFlow / Keras
  - Matplotlib

---

## 📁 Repository Structure

```
music-director-classification/
│
├── MusicDirector_ImageProcessing.ipynb  # Main notebook
├── README.md                            # Project documentation
└── requirements.txt                     # Python dependencies
```

---

## 🚀 How to Run

1. Install dependencies:
   ```bash
   pip install -r requirements.txt
   ```

2. Run the notebook:
   ```bash
   jupyter notebook MusicDirector_ImageProcessing.ipynb
   ```

3. Provide appropriate image paths to test classification.

---

## 📬 Contact

- 📧 your-email@example.com
- 💼 LinkedIn: [Your LinkedIn](https://linkedin.com/in/yourprofile)
- 🧑‍💻 GitHub: [Your GitHub](https://github.com/yourusername)

---

## ⚠️ Disclaimer

This is a demonstration project built on a custom dataset for learning purposes.

---
