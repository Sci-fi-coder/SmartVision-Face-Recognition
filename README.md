# SmartVision – Real-Time Face Recognition System

SmartVision is a real-time face detection and recognition system built using OpenCV and the LBPH (Local Binary Patterns Histogram) classifier. The system captures facial data, trains a recognition model, and performs live webcam-based identification.

---

## 🚀 Features

- Real-time face detection using Haar Cascade classifier
- Face recognition using LBPH algorithm
- Multi-user support
- Confidence score display
- Configurable system parameters
- Lightweight and fast execution

---

## 🛠 Tech Stack

- Python
- OpenCV
- OpenCV Contrib (LBPH)
- NumPy
- Pillow

---

## 📂 Project Workflow

### 1️⃣ Capture Face Data

```bash
python src/face_taker.py
```

- Captures 120 images per user
- Stores images locally
- Updates `names.json` with user IDs
- Press `ESC` to exit early

---

### 2️⃣ Train the Model

```bash
python src/face_trainer.py
```

- Trains the LBPH model
- Generates `trainer.yml`
- Displays number of faces trained

---

### 3️⃣ Run Real-Time Recognition

```bash
python src/face_recognizer.py
```

- Opens webcam
- Detects and recognizes faces in real time
- Displays name and confidence score
- Press `ESC` to exit

---

## ⚙️ Configuration

All configurable parameters are located in:

```
src/settings/settings.py
```

You can modify:

- Camera resolution
- Detection parameters
- Training parameters
- Confidence threshold

---

## 📈 Future Improvements

- Upgrade to deep learning-based face embeddings
- Add mask detection support
- Deploy as a web application
- Improve low-light robustness

---

## 📄 License

This project is licensed under the MIT License.
