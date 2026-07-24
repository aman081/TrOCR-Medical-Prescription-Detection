# Handwritten Prescription OCR Using YOLO Detection and Curriculum-Trained TrOCR

> **An automated deep learning pipeline for extracting medicine names from complex, handwritten clinical prescriptions.**[cite: 1]

---

## 📖 Project Overview

The accurate digitization of handwritten medical prescriptions is a critical step in modernizing clinical informatics and reducing dispensation errors.[cite: 1] This project tackles the unique challenges of medical OCR—including highly cursive handwriting, domain-specific vocabulary, and complex document layouts—by utilizing a dedicated text detection stage and advanced Transformer-based recognition methodologies.[cite: 1]

---

## ✨ Key Features

* **YOLO-Based Text Localization:** Utilizes a fine-tuned YOLOv11s model to mathematically isolate handwritten medicine names from noisy document backgrounds.[cite: 1]
* **Transformer-Based OCR (TrOCR):** Bypasses traditional CNN-RNN architectures for a pure vision-language transformer approach to better capture complex cursive geometries.[cite: 1]
* **Dual Training Methodologies:** Implements both a sequential curriculum training framework and a concurrent mixed training approach (interleaved batches) to overcome severe data scarcity and mitigate catastrophic forgetting.[cite: 1]
* **Levenshtein Dictionary Correction:** Employs a post-processing module to silently correct minor character-level OCR errors against a master pharmaceutical dictionary.[cite: 1]

---

## 🧠 System Architecture

### 1. Detection Phase (YOLOv11s)
The raw prescription image is processed by YOLOv11s, acting as a layout analyzer.[cite: 1] It detects regions corresponding to specific drug names and extracts them as isolated cropped images, filtering out irrelevant printed text and logos.[cite: 1]

### 2. Recognition Phase (TrOCR)
The pipeline explores two distinct training strategies for the isolated text crops:
* **Methodology 1 (Sequential Training):** A two-phase theoretical framework involving supervised pre-training on 30,000 synthetic images, followed by exclusive fine-tuning on real-world crops.[cite: 1]
* **Methodology 2 (Mixed Training):** A programmatic implementation that interleaves batches of synthetic and real data during training.[cite: 1] This concurrently optimizes the model for real-world nuances while retaining generalized cursive representations.[cite: 1]

---

## 📊 Datasets

The project utilizes a hybrid dataset approach:
* **Synthetic Dataset:** 30,000 programmatically generated images of pharmaceutical names with applied degradations (whole-word slant, Gaussian noise, blur, and JPEG artifacts) to simulate real-world scanning conditions.[cite: 1]
* **Real-World Dataset:** The Bangladeshi Doctors' Handwritten Prescription Dataset, containing authentic crops of physician handwriting.[cite: 1]

---

## 🏆 Performance & Results

### YOLOv11s ROI Detection
| Metric | Score |
| :--- | :--- |
| **mAP@50** | 82.33%[cite: 1] |
| **Precision** | 83.63%[cite: 1] |
| **Recall** | 75.13%[cite: 1] |

### TrOCR Recognition Pipelines
| Methodology | Character Error Rate (CER) | Exact Match Accuracy |
| :--- | :--- | :--- |
| **Methodology 1 (Sequential)** | 3.95%[cite: 1] | 90.51%[cite: 1] |
| **Methodology 2 (Mixed)** | 2.31%[cite: 1] | 96.92%[cite: 1] |

---

## 👥 Contributors

* **Jaya Kumari** (2023UGCS005)[cite: 1]
* **Aman Kumar** (2023UGCS081)[cite: 1]
* **Satyam Kumar** (2023UGCS104)[cite: 1]

**Supervisor:** Dr. Amit Majumder, Assistant Professor, Department of Computer Science and Engineering, National Institute of Technology Jamshedpur.[cite: 1]