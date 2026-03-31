# 🩺 MedSight AI – Smart Chest X-ray Analysis System

MedSight AI is an end-to-end deep learning system for automated chest X-ray analysis, combining advanced AI techniques for accurate and interpretable medical image diagnosis.

---

## 🚀 Features

✔ Detects multiple thoracic conditions:

* Opacity
* Consolidation
* Fibrosis
* Mass
* Other

✔ Localizes abnormalities with bounding boxes (YOLO)

✔ Grad-CAM heatmaps for explainability

✔ Supports multiple image formats:

* `.png`, `.jpg`
* `.dcm` (DICOM medical images)

✔ Automated AI-generated medical report

✔ Interactive UI using Gradio

---

## 🧠 Model Architecture

| Module         | Model                         |
| -------------- | ----------------------------- |
| Classification | EfficientNet-B0 (Torchvision) |
| Detection      | YOLO (Ultralytics)            |
| Explainability | Grad-CAM                      |
| UI             | Gradio                        |

---

## 📁 Project Structure

```
MedSight-AI/
│── app.py
│── requirements.txt
│── efficientnet_best.pt
│── yolo_best.pt
│
├── src/
│   ├── train_classification.py
│   ├── train_yolo.py
│   ├── gradcam_example.py
│   ├── run_full_pipeline.py
│
├── data/
├── plots/
├── runs/
```

---

## ⚙️ Installation (Local Setup)

### 1. Clone the repository

```
git clone https://github.com/himanshukalwar555/MedSight-AI.git
cd MedSight-AI
```

### 2. Create virtual environment

```
python -m venv .venv
```

Activate environment:

* Windows:

```
.venv\Scripts\activate
```

* Linux/Mac:

```
source .venv/bin/activate
```

### 3. Install dependencies

```
pip install -r requirements.txt
```

### 4. Add model weights

Place these files in root directory:

* `efficientnet_best.pt`
* `yolo_best.pt`

### 5. Run the application

```
python app.py
```

Open in browser:

```

```

---

## 🖼️ How to Use

1. Upload a chest X-ray image
2. Adjust Grad-CAM opacity (optional)
3. Click **Run Analysis**

View results:

* 📊 Classification probabilities
* 🎯 YOLO detections
* 🔥 Grad-CAM heatmap
* 🧾 Generated medical report

---

## 📊 Performance

### Classification Model

* F1 Score: ~0.81
* Sensitivity: ~0.86
* AUC-ROC: ~0.89

### Detection Model

* mAP@0.5: ~0.37
* Precision: ~0.59
* Recall: ~0.33

---

## 🏥 DICOM Support

* VOI LUT normalization
* Handles MONOCHROME1 / MONOCHROME2
* Converts to RGB for model inference

---

## ☁️ Deployment

This project can be deployed using:

* Gradio
* Hugging Face Spaces

### Steps:

1. Create a Hugging Face Space (Gradio)
2. Upload:

   * `app.py`
   * `requirements.txt`
   * `.pt` files
3. Click Deploy 🚀

---

## ⚠️ Disclaimer

This project is for educational and research purposes only.
It is not a substitute for professional medical diagnosis.

---

## 🔮 Future Improvements

* PDF report export
* Improved Grad-CAM (class-specific)
* PACS-style DICOM viewer
* Model calibration
* Clinical validation
* Faster GPU deployment

---

## 👨‍💻 Author

**Himanshu Kalwar**
AI/ML Developer – MedSight AI

---

## ⭐ Contribute

* Fork the repository
* Raise issues
* Submit pull requests

---

## 📜 License

MIT License
