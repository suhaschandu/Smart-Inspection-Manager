# 🛡️ Smart Safety Inspector: Tactical HUD
**Industrial-Grade Workplace Safety & Hazard Monitoring System**

![Dashboard Preview](https://img.shields.io/badge/UI-Tactical_HUD-red)
![Target](https://img.shields.io/badge/Hardware-Windows_Edge-blue)
![Logic](https://img.shields.io/badge/Safety_Logic-3--Tier_Risk-orange)

The **Smart Safety Inspector** is a high-performance computer vision solution designed for real-time safety compliance monitoring on Windows-based workstations and edge devices. Featuring a state-of-the-art "Tactical HUD" interface, the system detects PPE violations, fire hazards, and unauthorized personnel in industrial environments.

---

## 🚀 Core Features
*   **Tactical Surveillance HUD**: A high-engagement, dark-mode dashboard providing real-time visual overlays and threat assessments.
*   **3-Tier Safety Logic**:
    *   🟢 **SAFE**: Full PPE compliance.
    *   🟡 **WARNING**: Minor violations (e.g., missing gloves).
    *   🔴 **CRITICAL**: Major hazards (Fire, Smoke, or Multiple PPE failures).
*   **Boundary-Aware Intelligence**: Smart detection logic that ignores "missing boots" if a worker's feet are off-camera.
*   **Windows Native Performance**: Optimized for Windows environments using local GPU acceleration and high-efficiency MJPEG streaming.
*   **Zero-Latency Normalization**: Uses normalized coordinate systems to ensure perfect UI rendering across any camera resolution.

---

## 🛠️ Technical Stack
*   **Inference**: YOLOv8 (Ultralytics)
*   **Backend**: FastAPI / Python 3.10+
*   **Frontend**: Vanilla JS / Canvas API (High Performance)
*   **Streaming**: WebSocket-based telemetry & MJPEG Video Feed
*   **Environment**: Optimized for Windows 10/11

---

*   Make sure the training is run atleast once since the trained model weights are not available in this repo

## 📦 Quick Start

### 1. Setup Environment
Ensure you have Python 3.10+ installed and the dependencies from `requirements.txt`.
```powershell
pip install -r requirements.txt
```

### 2. Development (Simulation Mode)
Run the inspector using the provided test dataset to verify logic and UI.
```powershell
python src/api/main.py --mode test
```

### 3. Production (Live Camera)
Run with a live camera feed (USB).
```powershell
python src/api/main.py --mode camera --source 0
```

---

## 📁 Repository Structure
*   `src/api/`: FastAPI server and WebSocket logic.
*   `src/inference/`: YOLO detection and 3-Tier Safety Logic Engine.
*   `ui/`: Dashboard assets (HTML/CSS/JS).
*   `data/`: Sample datasets and test images.
*   `models/`: Pre-trained YOLO weights.

---
**Developed by Sitaram suhas chandu, Amrutha Kakumani, Tharun kumar molapally**  
*Hardening Workplace Safety on Windows Edge.*
