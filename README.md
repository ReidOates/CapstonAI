# 🚗 Vehicle Classification using Transfer Learning (MobileNetV2 vs EfficientNetB0)

## 📌 Overview

This project is a Computer Vision capstone project that compares the performance of **MobileNetV2** and **EfficientNetB0** using Transfer Learning for vehicle image classification.

The objective is to identify the best-performing model while maintaining efficient computation. Both models are trained using TensorFlow/Keras with fine-tuning techniques and evaluated using multiple classification metrics.

---

## 📷 Vehicle Classes

The dataset contains seven categories:

- Auto Rickshaws
- Bikes
- Cars
- Motorcycles
- Planes
- Ships
- Trains

Total classes: **7**

---

## 📊 Dataset

Source:

Kaggle Vehicle Classification Dataset

Dataset Structure

```
Vehicles/
│
├── Auto Rickshaws/
├── Bikes/
├── Cars/
├── Motorcycles/
├── Planes/
├── Ships/
└── Trains/
```

Total Images

| Class | Images |
|--------|--------|
| Auto Rickshaws | 800 |
| Bikes | 800 |
| Cars | 790 |
| Motorcycles | 800 |
| Planes | 797 |
| Ships | 800 |
| Trains | 800 |

Total Images : **5,587**

---

## 🧠 Models

Two transfer learning architectures are compared:

### MobileNetV2

- ImageNet Pretrained
- Feature Extraction
- Fine-Tuning
- Adam Optimizer
- Categorical Crossentropy

### EfficientNetB0

- ImageNet Pretrained
- Feature Extraction
- Fine-Tuning
- Adam Optimizer
- Categorical Crossentropy

---

## ⚙️ Technologies

- Python 3.13
- TensorFlow
- Keras
- NumPy
- Matplotlib
- Scikit-learn
- OpenCV
- Jupyter Notebook

---

## 📁 Project Structure

```
CapstoneAI/

│
├── Vehicles/
│
├── Vehicle_Classification.ipynb
│
├── mobilenet_vehicle.keras
├── efficientnet_vehicle.keras
│
├── requirements.txt
├── README.md
└── .gitignore
```

---

## 🚀 Installation

Clone repository

```bash
git clone https://github.com/ReidOates/CapstoneAI.git
```

Enter project

```bash
cd CapstoneAI
```

Create Virtual Environment

```bash
python -m venv venv
```

Activate

Windows

```bash
venv\Scripts\activate
```

Linux / Mac

```bash
source venv/bin/activate
```

Install dependencies

```bash
pip install tensorflow keras numpy matplotlib pandas scikit-learn opencv-python pillow jupyter notebook seaborn
```

---

## ▶️ Run

Start Jupyter Notebook

```bash
jupyter notebook
```

Open

```
Vehicle_Classification.ipynb
```

Run all cells sequentially.

---

## 🔄 Pipeline

```
Dataset
      │
      ▼
Preprocessing
      │
      ▼
Data Augmentation
      │
      ▼
Train / Validation Split
      │
      ▼
Transfer Learning
      │
      ├── MobileNetV2
      └── EfficientNetB0
             │
             ▼
Feature Extraction
             │
             ▼
Fine-Tuning
             │
             ▼
Evaluation
             │
             ▼
Prediction
```

---

## 📈 Evaluation Metrics

- Accuracy
- Loss
- Precision
- Recall
- F1-Score
- Classification Report
- Confusion Matrix

---

## 📊 Final Results

| Model | Accuracy | Loss |
|---------|----------|------|
| MobileNetV2 | **99.66%** | **0.0107** |
| EfficientNetB0 | **99.71%** | **0.0205** |

EfficientNetB0 achieved the highest classification accuracy, while MobileNetV2 produced a lower loss and offered a lighter architecture suitable for resource-constrained devices.

---

## 🔍 Sample Prediction

Input

```
Ship (99).jpg
```

Prediction

```
Ships
```

Confidence

```
99.98%
```

---

Input

```
Motorcycle (123).jpg
```

Prediction

```
Motorcycles
```

Confidence

```
99.42%
```

---

Input

```
Car (538).jpg
```

Prediction

```
Cars
```

Confidence

```
99.73%
```

---

## 🎓 Capstone Information

Course

Artificial Intelligence

Topic

Computer Vision

Project

Vehicle Image Classification using Transfer Learning

Compared Architectures

- MobileNetV2
- EfficientNetB0

---

## 📚 References

- TensorFlow Documentation
- Keras Documentation
- MobileNetV2 Paper
- EfficientNet Paper
- Kaggle Vehicle Dataset

---

## 👨‍💻 Author

Muhammad Emil Mushthopa

Informatics Engineering

Universitas Bale Bandung

2026