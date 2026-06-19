# Smart Traffic Management System


#Project Description
This project is an intelligent traffic management system designed to optimize traffic signal timings in real time for junctions. By analyzing live feeds , the system detects vehicle types (bikes, cars, buses, trucks) and dynamically calculates the optimal green light duration and estimated wait times. It also incorporates specific smart overrides, such as immediately granting a green light to emergency vehicles like ambulances and police cars.

#Tech Stack
Python 3.10
Flask: A lightweight web framework used to host the live traffic dashboard server and provide real-time API endpoints.
Ultralytics (YOLO): Used for high-speed, accurate real-time vehicle detection and classification.
OpenCV (opencv-python): Handles computer vision tasks like reading video streams, processing image frames, and interfacing with webcams.
yt-dlp: Allows the system to stream and analyze live traffic footage directly from YouTube URLs.
NumPy: Powers the underlying mathematical and matrix operations required for fast traffic calculations.

