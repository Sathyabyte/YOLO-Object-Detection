# 🎯 YOLOv3 Real-Time Object Detection

A real-time object detection project using **YOLOv3**, **OpenCV**, and the **COCO dataset classes**.

The project uses a pretrained YOLOv3 model with OpenCV's DNN module to detect and identify multiple objects through a webcam in real time.

---

## ✨ Features

- 🎥 Real-time webcam object detection
- 🎯 YOLOv3 object detection
- 📦 Bounding boxes around detected objects
- 🏷️ Object class labels with confidence scores
- 🖥️ CPU-based inference using OpenCV DNN
- 🌍 Detection of objects from the COCO dataset classes

---

## 🧠 How It Works

The application follows this pipeline:

```text
Webcam
   ↓
Capture Video Frame
   ↓
Convert Frame to Input Blob
   ↓
YOLOv3 Model
   ↓
Process Detection Outputs
   ↓
Calculate Detection Confidence
   ↓
Draw Bounding Boxes
   ↓
Display Object Labels
```

The YOLOv3 model is loaded using its configuration file and pretrained weights. Each webcam frame is resized into a `416 × 416` input blob before being passed through the network.

The model's output is processed to identify detected objects and their bounding boxes.

---

## 📂 Project Structure

```text
YOLO-Object-Detection/
│
├── yolo_object_detection.py
├── yolov3.cfg
├── coco.names
├── README.md
├── requirements.txt
└── .gitignore
```

> **Note:** `yolov3.weights` is not included in this repository because the model weight file is very large. It must be downloaded separately and placed in the project folder.

---

## 🛠️ Technologies Used

- 🐍 Python
- 👁️ OpenCV
- 🔢 NumPy
- 🎯 YOLOv3
- 🧠 OpenCV DNN Module
- 📦 COCO Dataset Classes

---

## 🚀 Installation

### 1. Clone the repository

```bash
git clone https://github.com/Sathyabyte/YOLO-Object-Detection.git
```

### 2. Navigate to the project directory

```bash
cd YOLO-Object-Detection
```

### 3. Install dependencies

```bash
pip install -r requirements.txt
```

---

## 📥 YOLOv3 Model Weights

The project requires the pretrained `yolov3.weights` file to run.

Download the official YOLOv3 pretrained weights from the original YOLO project and place the downloaded file directly inside the project folder.

The expected structure is:

```text
YOLO-Object-Detection/
│
├── yolo_object_detection.py
├── yolov3.cfg
├── yolov3.weights
├── coco.names
├── README.md
├── requirements.txt
└── .gitignore
```

The code expects the weights file to be named:

```text
yolov3.weights
```

and the configuration file to be named:

```text
yolov3.cfg
```

---

## ▶️ Running the Project

After installing the dependencies and placing `yolov3.weights` in the project folder, run:

```bash
python yolo_object_detection.py
```

The webcam will open and the model will begin detecting objects in real time.

Press:

```text
Q
```

to exit the application.

---

## 🎯 Detection Process

For every webcam frame, the program:

1. Captures the current frame.
2. Converts the frame into a YOLO-compatible input blob.
3. Passes the blob through the YOLOv3 network.
4. Processes the model's detection outputs.
5. Identifies the predicted object class.
6. Calculates the detection confidence.
7. Draws a bounding box around detected objects.
8. Displays the object label and confidence score.

---

## 📌 Model

This project uses a **pretrained YOLOv3 model** configured to detect objects from the **COCO dataset**.

The project does **not train YOLOv3 from scratch**. Instead, it demonstrates the integration of a pretrained object detection model with OpenCV for real-time webcam inference.

---

## 📚 Learning Objectives

Through this project, I practiced:

- Understanding object detection
- Working with YOLOv3
- Using OpenCV's DNN module
- Loading pretrained deep learning models
- Processing neural network outputs
- Working with bounding box coordinates
- Calculating detection confidence
- Performing real-time computer vision with a webcam
- Running deep learning inference on the CPU

---

## 👩‍💻 Author

**Sathya (Sathyabyte)**

BCA (Hons) Data Science & AI/ML Student

GitHub: [@Sathyabyte](https://github.com/Sathyabyte)