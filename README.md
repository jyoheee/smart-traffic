# Smart Traffic Management System

## 📝 Project Description
This project is an intelligent traffic management system designed to optimize traffic signal timings in real time for road junctions. By analyzing live feeds, the system detects vehicle types (bikes, cars, buses, trucks) and dynamically calculates the optimal green light duration and estimated wait times. It also incorporates specific smart overrides, such as immediately granting a green light to emergency vehicles like ambulances and police cars.

---

## 🛠️ Tech Stack & Why We Used It

* **Python 3.10**: Chosen as the core programming language for its robust ecosystem in AI, computer vision, and data processing.
* **Flask**: A lightweight, fast web framework used to host the live traffic dashboard server and provide real-time API endpoints.
* **Ultralytics (YOLO)**: Used for high-speed, highly accurate real-time vehicle detection and classification.
* **OpenCV (`opencv-python`)**: Handles essential computer vision tasks, such as reading video streams, processing image frames, and interfacing with webcams.
* **yt-dlp**: Allows the system to efficiently stream and analyze live traffic footage directly from YouTube URLs.
* **NumPy**: Powers the underlying mathematical and matrix operations required for rapid traffic calculations.




