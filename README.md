# 🚗 Automatic Number Plate Recognition (ANPR) with YOLOv8

<div align="center">

[![YOLOv8](https://img.shields.io/badge/YOLOv8-Object%20Detection-blue.svg?style=for-the-badge)](https://ultralytics.com)
[![PyTorch](https://img.shields.io/badge/PyTorch-Deep%20Learning-EE4C2C.svg?style=for-the-badge&logo=pytorch)](https://pytorch.org)
[![OpenCV](https://img.shields.io/badge/OpenCV-Image%20Processing-5C3EE8.svg?style=for-the-badge)](https://opencv.org)
[![License: MIT](https://img.shields.io/badge/License-MIT-yellow.svg?style=for-the-badge)](LICENSE)

**An intelligent Automatic License Plate Recognition (ANPR) pipeline detecting and reading vehicle registration plates in high-speed video streams.**

</div>

---

## 📌 Project Overview

This repository provides an automated end-to-end computer vision solution for detecting vehicle license plates under varying lighting, angles, and distances. It powers:
- 🅿️ **Smart Parking Systems**: Automated gate access and occupancy tracking.
- 🛣️ **Electronic Toll Collection (ETC)**: Frictionless toll barrier management.
- 🚔 **Traffic Law Enforcement**: Stolen vehicle tracking and speed enforcement.

---

## ⚡ Key Highlights

- **🎯 Precision Localization**: Fine-tuned YOLOv8 model trained specifically on varied license plate form-factors.
- **🎥 Stream & Batch Processing**: Runs seamlessly on static photos, stored CCTV clips (`output_video.mp4`), or live camera inputs.
- **📊 Bounding Box Annotation**: Real-time rendering of plate coordinates with confidence scores.
- **🚀 Pre-Trained Weights**: Production-grade weights ready to deploy in `model/best.pt`.

---

## 🛠️ Quick Start

1. **Clone the Repository**:
   ```bash
   git clone https://github.com/<your-username>/car-number-plate-detection.git
   cd car-number-plate-detection
   ```

2. **Install Dependencies**:
   ```bash
   pip install -r requirements.txt
   ```

3. **Run Plate Detection**:
   ```bash
   python src/detect.py
   ```
   *Custom YOLO CLI inference:*
   ```bash
   yolo detect predict model=model/best.pt source=output_video.mp4 conf=0.5 save=True
   ```

---

## 📂 Project Structure

```text
car-number-plate-detection/
├── model/
│   └── best.pt               # Fine-tuned ANPR model weights
├── results/                  # Training graphs, precision-recall curves
├── src/
│   └── detect.py             # Detection and processing script
├── output_video.mp4          # Verification test video
├── requirements.txt          # Python package requirements
├── LICENSE                   # Apache 2.0 License
└── README.md
```

---

## 📄 License

Distributed under the **MIT License**. See [`LICENSE`](LICENSE) for details.
