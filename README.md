# 🧠 Facial Recognition-Based Smart Attendance System

## 📘 Overview
This project aims to build a **Facial Recognition-based Student Attendance System** with robust security and reliability.  
The system ensures attendance is marked **only when students are physically present in class**, using **AI-based face recognition, liveness detection, and geolocation validation**.  
It prevents spoofing attempts (e.g., photos, videos) and false location marking.

The goal is to demonstrate a **working end-to-end system** locally on a laptop with an average GPU (like GTX 1050 Ti) or on **Google Colab** for model training.  
The web dashboard (for teachers/hosts) is built using **React.js**, while the backend runs on **FastAPI** with a PostgreSQL database.

---

## 🚀 Project Goals
- Build a **cross-platform facial recognition attendance system**.
- Ensure **real-time face recognition** and **spoof-proof validation**.
- Use **geolocation fencing** to prevent remote attendance marking.
- Design a **beautiful and interactive dashboard** for the host.
- Maintain high performance even on **local, low-resource systems**.

---

## 🧩 Key Features
| Feature | Description |
|----------|-------------|
| 🎯 **Accurate Facial Recognition** | Uses ArcFace/FaceNet for robust embedding generation. |
| 🔒 **Anti-Spoofing System** | Detects fake attempts (printed photos or screens). |
| 🌍 **Geolocation Verification** | Ensures student is physically near classroom. |
| 🧠 **Liveness Detection** | Validates depth/blink to confirm real face. |
| ⚙️ **Local Deployment** | Runs fully offline on local laptop or PC. |
| 📊 **React.js Dashboard** | For professors to manage sessions and attendance. |
| 🗃️ **PostgreSQL + Supabase** | For secure and structured data storage. |

---

## 🧰 Tech Stack Summary

### 🔙 Backend
- **FastAPI** – High-performance async backend framework.
- **Python** – Core language for AI integration.
- **PostgreSQL / Supabase** – Database for user data, embeddings, and attendance logs.
- **OpenCV / Dlib / InsightFace** – For image preprocessing, embedding extraction, and recognition.
- **PyTorch / TensorFlow** – Deep learning inference backend.
- **Geopy / Haversine** – Location verification libraries.

### 🧠 AI Components
- **ArcFace / FaceNet** for facial embeddings.
- **SilentFace / MiniFASNet** for anti-spoofing.
- **MTCNN / RetinaFace** for face detection and alignment.

### 💻 Frontend (Host Dashboard)
- **React.js + Tailwind CSS** – For fast, modern, and responsive UI.
- **Framer Motion** – For animations and transitions.
- **Axios** – For secure API requests to the backend.
- **Vite** – For faster React development and builds.

---

## 📐 System Architecture Overview

The system consists of three main components:

### 1. Student Module (Camera Interface)
- Live camera capture for attendance marking.
- Sends face image + GPS location to backend.
- Performs liveness validation via AI model.
- Returns success/failure and confirmation message.

### 2. Backend (FastAPI)
- Handles all logic for:
  - Face detection and recognition.
  - Liveness check.
  - Geolocation validation.
  - Attendance logging.
- Manages session lifecycle (start/stop attendance window).
- Stores embeddings securely in database.

### 3. Teacher Dashboard (React.js)
- Allows host to start/stop attendance session.
- Displays real-time attendance list.
- Provides analytics and reports per session.
- Smooth, interactive, and animated dashboard for presentation/demo.

---

## 🧠 AI & Machine Learning Details

| Task | Model | Description |
|------|--------|-------------|
| Face Detection | MTCNN / RetinaFace | Detects and aligns faces with high accuracy. |
| Face Recognition | ArcFace / FaceNet | Generates unique embeddings for each face. |
| Liveness Detection | SilentFace / MiniFASNet | Detects fake/spoof faces via CNN. |
| Geolocation Verification | Custom logic (Haversine Distance) | Ensures user is near the classroom. |

### Datasets
- [VGGFace2](https://www.robots.ox.ac.uk/~vgg/data/vgg_face2/)
- [MS1M-ArcFace](https://github.com/deepinsight/insightface/wiki/Dataset-Zoo)
- [CelebA-Spoof](https://github.com/Davidzhangyuanhan/CelebA-Spoof)

Train or fine-tune models in **Google Colab**, then export and load them in the local backend.

---

## 🔐 Security and Validation Flow

1. **Liveness Detection:** CNN checks blinking/head motion.
2. **Face Recognition:** ArcFace compares embeddings.
3. **Geo-Verification:** Validates student location proximity.
4. **Session Key Check:** Only valid when teacher’s session is active.
5. **HTTPS + JWT:** All communication secured with tokens.

---

## ⚙️ Local Setup Guide (Windows 10 / 11)

### Prerequisites
- Python 3.10+  
- Node.js + npm  
- PostgreSQL / Supabase  
- Git  
- VS Code (recommended)

### Steps
1. **Clone Repository**
   ```bash
   git clone https://github.com/<your-repo>/facial-recognition-attendance.git
   cd facial-recognition-attendance
   ```

2. **Backend Setup**
   ```bash
   cd backend
   python -m venv venv
   venv\Scripts\activate
   pip install -r requirements.txt
   uvicorn app.main:app --reload
   ```

3. **Frontend Setup (React.js Dashboard)**
   ```bash
   cd ../frontend
   npm install
   npm run dev
   ```

4. **Database Setup**
   - Create PostgreSQL DB (local or Supabase).
   - Run `database/init_db.sql`.
   - Add `.env` file in backend with:
     ```env
     DATABASE_URL=postgresql://username:password@localhost:5432/attendance_db
     SECRET_KEY=your-secret-key
     ```

5. **Run System**
   - Backend: http://127.0.0.1:8000  
   - Dashboard: http://localhost:5173  

---

## 🧱 Folder Structure

```
facial-recognition-attendance/
├── backend/
│   ├── app/
│   │   ├── api/
│   │   │   ├── attendance.py
│   │   │   ├── enrollment.py
│   │   │   ├── session.py
│   │   ├── core/
│   │   │   ├── face_recognition.py
│   │   │   ├── liveness_detection.py
│   │   │   ├── geo_verification.py
│   │   ├── main.py
│   ├── requirements.txt
├── frontend/
│   ├── src/
│   │   ├── components/
│   │   ├── pages/
│   │   ├── assets/
│   │   ├── App.jsx
│   ├── package.json
├── database/
│   ├── init_db.sql
│   ├── schemas.sql
├── README.md
```

---

## 🧭 API Overview

### `/api/enroll`
- Registers a student.
- Input: student image(s), ID.
- Output: Enrollment success message.

### `/api/mark-attendance`
- Verifies identity + location.
- Input: image, GPS coordinates.
- Output: Success/Failure response.

### `/api/session/start` and `/api/session/stop`
- Controlled by teacher dashboard.
- Marks the valid time window for attendance.

---

## 🧩 Dashboard UI Features

| Page | Description |
|------|--------------|
| 🏠 **Dashboard** | Shows active sessions and summary. |
| 🎓 **Class View** | Displays list of students and attendance status. |
| 🧍 **Add Student** | Register new student faces. |
| 📊 **Analytics** | Visualize class stats with graphs. |

Built using **React + TailwindCSS + Framer Motion** for smooth, elegant transitions.

---

## 📊 Performance Goals

| Metric | Target |
|--------|---------|
| Face Match Accuracy | ≥ 98% |
| Liveness Accuracy | ≥ 95% |
| Avg Response Time | ≤ 1.5 sec |
| System Latency | ≤ 500 ms local |

---

## 📚 References
- [FaceNet Paper – Google Research](https://arxiv.org/abs/1503.03832)
- [ArcFace Paper](https://arxiv.org/abs/1801.07698)
- [MTCNN Face Detection](https://kpzhang93.github.io/MTCNN_face_detection_alignment/)
- [Supabase Docs](https://supabase.io/docs)
- [FastAPI Docs](https://fastapi.tiangolo.com/)

---
