# 🏙️ Smart Municipal AI

**AI-Powered Urban Infrastructure & Civic Hazard Detection System**

[![Python](https://img.shields.io/badge/Python-3.10%2B-blue?style=for-the-badge&logo=python&logoColor=white)](https://www.python.org/)
[![FastAPI](https://img.shields.io/badge/FastAPI-009688?style=for-the-badge&logo=fastapi&logoColor=white)](https://fastapi.tiangolo.com/)
[![YOLO26n](https://img.shields.io/badge/Model-YOLO26n-FF6F00?style=for-the-badge)](https://github.com/ultralytics/ultralytics)
[![Status](https://img.shields.io/badge/Status-Full--Scale%20Production-success?style=for-the-badge)]()

---

## 📖 Overview

Every day, thousands of citizens walk and commute across city streets, encountering critical civic hazards such as **potholes, damaged streetlights, open drainages, and overflowing garbage**. Reporting these issues manually is slow, unstandardized, and often lacks urgency prioritization.

**Smart Municipal AI** bridges the gap between citizens and municipal authorities. Citizens simply snap and upload a photo of a street hazard on the platform. Our computer vision pipeline automatically detects the flaw, renders an annotated visual output, assesses the **severity and danger level**, and routes actionable intelligence directly to the Municipal Corporation for rapid resolution.

---

## 🚀 Project Journey: From Hackathon to Full-Scale System

* **Phase 1 — Hackathon Prototype:** Originally conceptualized and built as a rapid MVP during a hackathon to prove how crowdsourced smartphone imagery paired with real-time object detection could modernize civic grievance redressal.
* **Phase 2 — Full-Scale Expansion:** Following the hackathon, the architecture was completely overhauled and expanded into a full-scale, modular system—incorporating custom multi-class datasets, dedicated AI microservices (`ai-services`), automated severity scoring, trained model weights, and a responsive citizen-facing web interface (`frontend`).

---

## ✨ Key Features

* **Multi-Hazard Computer Vision Detection:** Accurately identifies multiple urban infrastructure issues including damaged streetlights, open drainages, garbage accumulation, and road surface flaws.
* **Severity & Danger Assessment:** Evaluates bounding-box scale, hazard type, and contextual risk to classify incidents by urgency (e.g., *Low, Moderate, High, Critical/Dangerous*).
* **Visual Verification:** Returns processed images with clear bounding boxes, confidence scores, and hazard labels for instant visual verification.
* **Municipal Corporation Action Pipeline:** Packages detection metadata, severity ratings, and visual proof into structured reports ready for civic dispatch teams.
* **Included Training & Testing Datasets:** Comes bundled with structured sample datasets for reproducible model training, validation, and benchmarking.

---

## 🛠️ Tech Stack

| Layer | Technologies Used |
| :--- | :--- |
| **Deep Learning & Vision** | **YOLO26n** (`yolo26n.pt`), PyTorch, OpenCV, Ultralytics |
| **Backend & AI Services** | **FastAPI**, Uvicorn, Pydantic, Python |
| **Frontend Interface** | HTML5, CSS3, JavaScript / React (located in `/frontend`) |
| **Data & Model Management** | Custom Annotated Datasets (YOLO format), Git LFS (`.gitattributes`) |

---

## 📂 Repository Structure

```text
Smart-Municipal-AI/
├── ai-services/               # FastAPI backend, inference pipelines & severity logic
├── frontend/                  # Citizen upload portal & municipal dashboard UI
├── damaged_lights_dataset/    # Training & testing images/labels for broken lights
├── drainage_dataset/          # Training & testing images/labels for open drainages
├── garbage_dataset/           # Training & testing images/labels for uneven/overflowing garbage
├── streetlight_dataset/       # Supplemental streetlight detection dataset
├── runs/                      # YOLO training logs, validation metrics & prediction outputs
├── weights/                   # Fine-tuned custom model checkpoints (.pt)
├── yolo26n.pt                 # Base YOLO26n pretrained weights
├── .gitattributes             # Git LFS tracking configuration for large model files
└── .gitignore                 # Ignored cache, environment & temporary files
```

---

## ⚙️ Getting Started

### 1. Clone the Repository
```bash
git clone [https://github.com/](https://github.com/)<your-username>/<your-repo-name>.git
cd <your-repo-name>
```

### 2. Set Up the Backend (`ai-services`)
```bash
cd ai-services
python -m venv venv
source venv/bin/activate        # On Windows: venv\Scripts\activate
pip install fastapi uvicorn ultralytics opencv-python pillow python-multipart
```

Start the FastAPI server:
```bash
uvicorn main:app --reload --host 0.0.0.0 --port 8000
```
Once running, access the interactive API docs at `http://localhost:8000/docs`.

### 3. Launch the Frontend (`frontend`)
Navigate to the `frontend` directory and launch your client interface:
```bash
cd ../frontend
# If using Node/React:
npm install && npm run dev

# Or if using static HTML/JS, open index.html directly in your browser
```

---

## 🧠 Model Training & Datasets

This repository includes dedicated sample datasets (`damaged_lights_dataset`, `drainage_dataset`, `garbage_dataset`, and `streetlight_dataset`) so contributors can retrain or fine-tune models right out of the box.

To run custom training using `yolo26n.pt`:
```bash
yolo detect train data=path/to/data.yaml model=yolo26n.pt epochs=50 imgsz=640 project=runs
```
Trained checkpoints are stored in `weights/` and training artifacts are logged under `runs/`.

---

## 🔮 Future Roadmap

- [ ] **Automated Geotagging (EXIF + GPS):** Extract exact street coordinates automatically from citizen uploads.
- [ ] **Duplicate Incident Clustering:** Merge multiple citizen reports within a 10-meter radius into a single municipal ticket.
- [ ] **Live SLA Tracking:** Real-time status updates for citizens from *"Reported"* to *"Resolved"* with before-and-after verification.

---

## 🤝 Contributing

Contributions, dataset additions, and model optimizations are welcome! Feel free to open an issue or submit a pull request.
