# 🎥 Smart Attendance System (Python + OpenCV)

A simple **Smart Attendance System** built using **Python and OpenCV**.
This program uses your **webcam to detect faces** and automatically **marks attendance with a greeting and entry time**.

This project is great for beginners who want to learn **Computer Vision with Python**.

---

## 🚀 Features

✔ Real-time face detection using webcam
✔ Automatic attendance marking when a face is detected
✔ Greeting message based on time of day
✔ Displays entry time (In Time)
✔ Shows number of people detected in the frame
✔ Lightweight and beginner friendly

---

## 🛠 Technologies Used

* Python
* OpenCV
* Haar Cascade Face Detection
* Computer Vision

---

## 📂 Project Structure

```
Smart-Attendance-System
│
├── att_sys.py
└── README.md
```

---

## ⚙️ Installation

1️⃣ Install **Python (3.x recommended)**

2️⃣ Install required library:

```
pip install opencv-python
```

---

## ▶️ How to Run

1️⃣ Download or clone the repository

```
[git clone https://github.com/ravigautam7739/Smart-Attendance-System.git](https://github.com/ravigautam7739/Smart-Attendance-System)
```

2️⃣ Open the project folder

```
cd Smart-Attendance-System
```

3️⃣ Run the Python script

```
python att_sys.py
```

4️⃣ Your webcam will open and detect faces automatically.

Press **Q** to exit the program.

---

## 🧠 How It Works

1. The program starts the webcam using OpenCV.
2. It loads the **Haar Cascade face detection model**.
3. Each frame from the webcam is converted to **grayscale**.
4. Faces are detected in real time.
5. When a face appears:

   * Attendance is marked once
   * Greeting message is shown
   * Entry time is displayed on screen

---

## 💻 Example Output

```
Good Morning, Ravi Gautam
In Time: 09:32 AM
People Detected: 1
```

---

## 🔮 Future Improvements

* Face recognition for multiple users
* Save attendance to CSV file
* Database integration
* GUI interface
* Cloud attendance tracking

---

## ⭐ Support

If you found this project helpful, consider giving it a **star ⭐ on GitHub**.

---

## 📱 Follow for More Projects

I regularly post **Python / AI projects and source code** on social media.

Stay tuned for more 🚀
