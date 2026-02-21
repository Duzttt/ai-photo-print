# 🧠 AI Smart Photo Printing System (V1 - Home Edition)

An AI-powered smart home photo printing system with automatic enhancement, blur detection, smart cropping, and one-click printing.

---

## 🚀 Project Overview

This project aims to build an intelligent photo printing system that enhances and evaluates images automatically before printing.

### Core Features (V1)

- 📸 Image Upload
- ✨ Automatic Image Enhancement
- 🧠 Blur Detection (Prevent blurry prints)
- 🎯 Smart Auto-Crop (4R ratio)
- 🖨 One-click Local Printer Support (Windows)
- 📜 Print History Logging

---

## 🏗 System Architecture

Frontend (React - optional for V1)
        ↓
FastAPI Backend
        ↓
AI Image Engine (OpenCV + PyTorch optional)
        ↓
Windows Print API

---

## 🛠 Tech Stack

Backend:
- Python 3.10+
- FastAPI
- OpenCV
- Pillow
- NumPy

Optional GPU Acceleration:
- PyTorch (CUDA enabled)
- GTX 1650 supported

Printer Control:
- win32print (Windows API)

Database:
- SQLite

---

## 📂 Project Structure

ai-photo-print/
│
├── app/
│   ├── main.py                # FastAPI entry
│   ├── routes/
│   │   └── upload.py
│   ├── services/
│   │   ├── enhance.py
│   │   ├── blur_detect.py
│   │   ├── crop.py
│   │   └── printer.py
│   └── database/
│       └── db.py
│
├── static/
├── uploads/
├── processed/
├── requirements.txt
└── README.md

---

## ⚙️ Installation (Windows + GTX 1650)

### 1️⃣ Clone project

git clone <your-repo>
cd ai-photo-print

---

### 2️⃣ Create virtual environment

python -m venv venv
venv\Scripts\activate

---

### 3️⃣ Install dependencies

pip install -r requirements.txt

If using GPU (optional):

pip install torch torchvision --index-url https://download.pytorch.org/whl/cu118

---

### 4️⃣ Run Server

uvicorn app.main:app --reload

Open:
http://127.0.0.1:8000/docs

---

## 🧠 AI Modules

### 1️⃣ Image Enhancement

- Histogram equalization
- Brightness correction
- Noise reduction

File:
services/enhance.py

---

### 2️⃣ Blur Detection

Using Laplacian Variance:

If variance < threshold:
→ Reject or warn user

File:
services/blur_detect.py

---

### 3️⃣ Smart Crop (4R ratio)

Auto center crop with face priority (future upgrade).

File:
services/crop.py

---

### 4️⃣ Printer Module

Uses Windows win32print:

services/printer.py

---

## 📡 API Endpoints

### Upload & Process

POST /upload

Returns:
{
  "blur_score": 125.6,
  "status": "clear",
  "processed_image_path": "..."
}

---

### Print Image

POST /print

Body:
{
  "image_path": "processed/xxx.jpg"
}

---

## 🧪 Blur Detection Logic

variance = cv2.Laplacian(image, cv2.CV_64F).var()

Threshold:
- < 100 → blurry
- 100-300 → acceptable
- > 300 → sharp

---

## 🎯 V1 Development Milestone

- [x] Image upload
- [x] Auto enhancement
- [x] Blur detection
- [x] Auto crop 4R
- [x] Windows printer integration
- [ ] Basic frontend UI

---

## 📈 Future Upgrades (V2)

- Face detection auto-crop
- AI face beautification
- Kiosk mode
- Queue system
- QR pickup
- Cloud storage

---

## 🖥 Hardware Requirements

- Windows 10+
- GTX 1650 (optional GPU acceleration)
- Local printer connected

---

## 🔐 Security Notes

- Limit file size (max 10MB)
- Only allow jpg/png
- Sanitize file names

---

## 📜 License

MIT

---

## 👨‍💻 Author

Shan Le  
AI Smart Systems Project