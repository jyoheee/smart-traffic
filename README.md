# Smart Traffic Management System
## Guntur & Vijayawada, Andhra Pradesh - SIH 2025

---

## Project Structure

```
smart-traffic-v2/
    app.py                      Flask dashboard server
    requirements.txt            All dependencies
    README.md                   This file
    src/
        signal_logic.py         Core signal intelligence (100s cap, AP rules)
        simulator.py            AP traffic simulator (fallback when no camera)
        youtube_detector.py     Real-time detector (video / YouTube / webcam)
        wait_time_estimator.py  Waiting time calculator from vehicle counts
    templates/
        dashboard.html          Live web dashboard
```

---

## Signal Logic Rules

  Emergency vehicle    ->  100s green immediately   (GGH Ambulance / Police)
  Bikes > 50% of lane  ->  Green x 0.52 (reduced)  (2-wheelers clear fast)
  Buses/Trucks > 35%   ->  Green x 1.40 (extended) (heavy vehicles need time)
  Mixed traffic        ->  15s + 2.8s per vehicle   (proportional)
  Hard cap             ->  Maximum 100 seconds      (AP junction norm)

---

## Wait Time Formula

  Saturation flow (vehicles cleared per second):
    Bikes / Autos : 0.50/s   Cars  : 0.38/s
    Buses         : 0.22/s   Trucks: 0.18/s

  Clearance Time = (bikes/0.50) + (cars/0.38) + (buses/0.22) + (trucks/0.18)
  Green Time     = Clearance + 3s startup + 2s buffer  (max 100s)
  Wait vehicle N = 3s + (N-1) x (green_time / total_vehicles)

---

## ONE-TIME SETUP

  conda create -n traffic_env python=3.10 -y
  conda activate traffic_env
  pip install flask ultralytics opencv-python yt-dlp numpy

---

## HOW TO RUN

1. Dashboard only (simulation):
   python app.py
   Open: http://localhost:5000

2. Dashboard + real video (open 2 terminals):
   Terminal 1: python app.py
   Terminal 2: python src/youtube_detector.py --url "C:\path\to\traffic.mp4" --lane 1

3. Wait time estimator - quick test:
   python src/wait_time_estimator.py --test

4. Wait time on image:
   python src/wait_time_estimator.py --image "C:\path\to\traffic.jpg"

5. Wait time on video:
   python src/wait_time_estimator.py --video "C:\path\to\traffic.mp4"

6. Wait time on webcam:
   python src/wait_time_estimator.py --webcam

7. YouTube video:
   python src/youtube_detector.py --url "https://youtube.com/watch?v=XXXX" --lane 1

---

## AP Lane Mapping

  Lane 1 - Brodipet      - Amaravati Rd  - 55% bikes, college/residential
  Lane 2 - Benz Circle   - MG Road       - 35% bikes, APSRTC buses heavy
  Lane 3 - NH-16         - Vijayawada    - 27% trucks, intercity lorries
  Lane 4 - Lakshmipuram  - Besant Rd     - 58% bikes, market/autos

---

## API Endpoints

  http://localhost:5000                  Live dashboard
  http://localhost:5000/api/snapshot     Current lane states (JSON)
  http://localhost:5000/api/stats        Summary statistics (JSON)
  http://localhost:5000/api/signal_log   Last 20 signal decisions (JSON)
  http://localhost:5000/api/status       LIVE or SIM mode (JSON)

---

## Common Errors

  ModuleNotFoundError  ->  pip install flask ultralytics opencv-python yt-dlp
  Video not opening    ->  Check file path, use double backslash on Windows
  Vehicles 0 detected  ->  Try: python src/youtube_detector.py --conf 0.10
  Port 5000 in use     ->  Change port: app.run(port=5001) in app.py

---

## Dataset Reference

  MoRTH Road Transport Yearbook - AP 2-wheeler share 68%: data.gov.in
  IRC:93 Indian Roads Congress  - signal timing standards
  Road profiles - Guntur Municipal Corporation road classification
