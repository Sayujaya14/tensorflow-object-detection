# 🚀 Object Detection using TensorFlow (Colab)

## 📌 Overview
This project demonstrates object detection using a pre-trained TensorFlow model (SSD MobileNet).  
It detects objects in images and draws bounding boxes with labels.

---

## 🧠 Features
- Detects multiple objects in an image
- Uses pre-trained COCO dataset model
- Displays bounding boxes and labels
- Saves output images

---

## 🛠️ Tech Stack
- Python
- TensorFlow (v1 compatibility mode)
- NumPy
- PIL (Python Imaging Library)
- Matplotlib
- TensorFlow Object Detection API

---

## 📂 Project Structure
project/
│
├── notebook.ipynb
├── models/
├── test_images/
├── output_images/
└── README.md


---

## ⚙️ Setup Instructions (Google Colab)

### 1. Install Dependencies
```python
!pip install protobuf==3.20.3
!git clone https://github.com/tensorflow/models.git
%cd /content/models/research
!pip install tf_slim
!protoc object_detection/protos/*.proto --python_out=.
