# 🌿 CropDoctor AI — Smart Crop & Plant Disease Detection

[![Group Project](https://img.shields.io/badge/Project-Group%20Academic%20Project-blueviolet.svg)](#-team--collaborators)
[![Python Version](https://img.shields.io/badge/python-3.10%2B-blue.svg)](https://www.python.org/)
[![Framework](https://img.shields.io/badge/framework-Flask-green.svg)](https://flask.palletsprojects.com/)
[![Computer Vision](https://img.shields.io/badge/YOLO-v11-orange.svg)](https://docs.ultralytics.com/)
[![Database](https://img.shields.io/badge/database-SQLite-lightgrey.svg)](https://www.sqlite.org/)

**CropDoctor** is an AI-powered agricultural group project designed to detect, diagnose, and treat plant diseases early. Powered by a **YOLO11 (Ultralytics)** deep learning model, CropDoctor analyzes leaf photos across **45 plant disease classes**, providing confidence scores, bounding box visual annotations, severity metrics, and targeted treatment & prevention plans.

---

## 👥 Team & Collaborators

This software was designed and developed as a collaborative group project by:

| Team Member | Role | GitHub Profile |
| :--- | :--- | :--- |
| **Kasturi Manna** | Project Developer & ML Contributor | [@kasturimanna](https://github.com/kasturimanna) |
| **Shagufta** | Project Developer & Full-Stack Contributor | [@codebyshagufta](https://github.com/codebyshagufta) |
| **Sahina Khatoon** | Project Developer & Full-Stack Contributor | [ @Sahinademon
 ](https://github.com/Sahinademon) |

---

## ✨ Features

- 🔍 **Real-Time Disease Detection**: Classifies 45 distinct plant health states across 12 major crop species (Wheat, Rice, Tomato, Potato, Apple, Corn, Grape, Cotton, Banana, Pepper, Bean, Soybean).
- 🎯 **Bounding Box Visualizations**: Automatically draws bounding box overlays and confidence scores onto leaf scans using OpenCV.
- 📊 **Disease Severity Assessment**: Calculates surface area damage and classifies severity into **Healthy**, **Low**, **Medium**, **High**, or **Critical**.
- 💊 **Actionable Recommendations**: Knowledge base mapping every disease to specific symptoms, causes, biological/chemical treatments, and preventive practices.
- 🛡️ **Role-Based Authentication**: Built-in user registration, login, session management, and `bcrypt` password hashing.
- 📈 **Admin Analytics Dashboard**: System statistics, disease distribution pie charts, monthly scan volume trends, and accuracy progression tracking.
- 📄 **Diagnostic PDF Reports**: Printable report generation with scan history ID, user metadata, and treatment recommendations.
- 🏋️ **Automated Model Training**: Built-in dataset sampling and YOLO fine-tuning pipeline (`train_model.py`).

---

## 🛠️ Technology Stack

| Layer | Technology Used |
| :--- | :--- |
| **Machine Learning** | PyTorch, Ultralytics YOLO11, OpenCV (`opencv-python`) |
| **Backend API** | Python 3, Flask, SQLite3, Bcrypt, PyYAML, Werkzeug |
| **Frontend UI** | HTML5, Modern CSS3 (Glassmorphism), Vanilla JavaScript |
| **Tooling & IDE** | VS Code Launch Configs, Build Tasks & Settings |

---

## 📂 Project Directory Structure

```
CropDoctor Detection/
├── CropDoctor/                   # Main Web Application
│   ├── app.py                    # Flask server, REST APIs & YOLO inference engine
│   ├── recommendations.py        # 45-class agricultural treatment & prevention database
│   ├── train_model.py            # Dataset sampling & YOLO model training script
│   ├── database.db               # SQLite database (Users & Scan History)
│   ├── requirements.txt          # Python dependencies
│   ├── yolo11n.pt                # Base YOLO11 nano model weights
│   ├── models/                   # Fine-tuned model weights (best.pt)
│   ├── static/                   # Static assets, CSS/JS, and upload storage
│   └── templates/
│       └── index.html            # Single-Page Application (SPA) frontend
├── PlantDataset_YOLO11/          # Training & validation dataset (YOLO format)
│   ├── data.yaml                 # 45 class mappings & dataset configuration
│   ├── train/                    # Training images & labels
│   └── val/                      # Validation images & labels
├── .vscode/                      # VS Code debug launches, tasks & performance settings
└── README.md                     # Project documentation
```

---

## 🌾 Supported Crop & Disease Classes (45 Total)

| Crop | Supported Diseases / Health States |
| :--- | :--- |
| 🍎 **Apple** | Apple Scab, Black Rot, Cedar Apple Rust, Healthy |
| 🍌 **Banana** | Cordana, Sigatoka, Healthy |
| 🫘 **Bean** | Angular Leaf Spot, Rust, Healthy |
| 🌽 **Corn** | Cercospora Leaf Spot, Common Rust, Northern Leaf Blight, Healthy |
| 🪵 **Cotton** | Bacterial Blight, Curl Virus, Fusarium Wilt, Healthy |
| 🍇 **Grape** | Black Rot, Esca, Leaf Blight, Healthy |
| 🫑 **Pepper** | Bacterial Spot, Healthy |
| 🥔 **Potato** | Early Blight, Late Blight, Healthy |
| 🌾 **Rice** | Bacterial Leaf Blight, Brown Spot, Leaf Smut |
| 🫛 **Soybean** | Healthy |
| 🍅 **Tomato** | Bacterial Spot, Early Blight, Late Blight, Leaf Mold, Mosaic Virus, Septoria Leaf Spot, Spider Mites, Target Spot, Yellow Leaf Curl, Healthy |
| 🌾 **Wheat** | Brown Rust, Septoria, Yellow Rust, Healthy |

---

## 🚀 Quick Start Guide

### 1. Prerequisites
- Python 3.10 or higher
- Git

### 2. Installation Steps

1. **Clone or navigate to the project directory**:
   ```bash
   cd "CropDoctor Detection/CropDoctor"
   ```

2. **Activate the Virtual Environment**:
   - **macOS / Linux**:
     ```bash
     source .venv/bin/activate
     ```
   - **Windows**:
     ```cmd
     .venv\Scripts\activate
     ```

3. **Install Dependencies** (if needed):
   ```bash
   pip install -r requirements.txt
   ```

4. **Run the Flask Web Application**:
   ```bash
   python app.py
   ```

5. **Access the Web App**:
   Open your browser and navigate to: **`http://localhost:8000`**

---

## 🔑 Default Credentials

| Account | Email | Password | Role |
| :--- | :--- | :--- | :--- |
| **Admin** | `admin@cropdoctor.ai` | `admin123` | Administrator |
| **User** | Register new account via UI | Custom | Standard User |

---

## 🏋️ Fine-Tuning the Model

To train or fine-tune the YOLO model on custom leaf dataset images:

```bash
cd CropDoctor
python train_model.py
```
*This script automatically samples images from `PlantDataset_YOLO11`, creates a balanced training subset, runs 5 training epochs, and saves the updated weights to `models/best.pt`.*

---

## 💡 VS Code Integration

This repository includes pre-configured `.vscode` settings for an enhanced developer experience:

- 🚀 **Run Web App**: Mapped to default Build Task (`Cmd+Shift+B` / `Ctrl+Shift+B`).
- 🐞 **Debugger**: Pre-configured launch profiles for Flask debugging and model training.
- ⚡ **Indexing Exclusions**: Large dataset folders are excluded from VS Code search watchers to keep the IDE fast.

---

## 📝 License

Distributed under the MIT License. See `LICENSE` for more information.
