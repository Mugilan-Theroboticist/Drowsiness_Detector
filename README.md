# Drowsiness Detector 😴🚗

An AI-based Drowsiness Detection System built using Python, OpenCV, Dlib, and Computer Vision techniques to detect eye closure and alert the user when drowsiness is detected.

This project helps improve driver safety by continuously monitoring eye movements through a webcam and triggering an alarm when the eyes remain closed for a certain duration.

---

## Features ✨

* Real-time face detection
* Eye landmark detection using Dlib
* Eye Aspect Ratio (EAR) calculation
* Detects prolonged eye closure
* Audio alarm alert system
* Live webcam monitoring
* Lightweight and fast performance

---

## Technologies Used 🛠️

* Python
* OpenCV
* Dlib
* imutils
* SciPy
* Computer Vision

---

## How It Works ⚡

The system detects facial landmarks and tracks the eyes using the 68-point facial landmark predictor.

It calculates the **Eye Aspect Ratio (EAR)**:

* If the eyes remain closed for multiple consecutive frames,
* The system identifies it as drowsiness,
* Then triggers an alarm sound and displays a warning message.

---

## Installation 🚀

### 1. Clone the Repository

```bash id="5s1t7y"
git clone https://github.com/Mugilan-Theroboticist/Drowsiness_Detector
cd drowsiness_detector
```

---

### 2. Install Required Libraries

```bash id="68p4pd"
pip install opencv-python dlib imutils scipy
```

---

### 3. Download Shape Predictor File

Download the file:

```bash id="pc8sxq"
shape_predictor_68_face_landmarks.dat
```

Place it inside the project folder.

You can download it from the official dlib model source.

---

## Project Structure 📂

```bash id="j3gkn1"
drowsiness_detector/
│
├── main.py
├── shape_predictor_68_face_landmarks.dat
└── README.md
```

---

## Run the Project ▶️

```bash id="udqwr4"
python main.py
```

Press `q` to quit the application.

---

## Output 🖥️

The webcam window displays:

* Face detection
* Eye contours
* Drowsiness warning text
* Alarm sound when drowsiness is detected

---

## Eye Aspect Ratio (EAR) 📊

The project uses the Eye Aspect Ratio formula to determine whether the eyes are open or closed.

When EAR falls below a threshold for several consecutive frames, drowsiness is detected.

The EAR formula used is:

EAR = \frac{|p_2-p_6| + |p_3-p_5|}{2|p_1-p_4|}

---

## Applications 🌍

* Driver Safety Systems
* Smart Vehicle Monitoring
* Industrial Worker Monitoring
* AI Surveillance Systems
* Computer Vision Learning Projects

---

## Future Improvements 🚀

* Add yawning detection
* Add mobile notification alerts
* Add deep learning-based face analysis
* Improve night-time detection
* Add Raspberry Pi support
* Integrate with smart vehicles

---

## Author 👨‍💻

Developed by Mugilan
Robotics & AI Enthusiast 🤖
