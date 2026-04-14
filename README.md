# Freesky Guardian Angle – Prototype Drone with AI Vision

## Overview
Freesky Guardian Angle is a **prototype drone project** designed to explore **real-time AI vision** using an ESP32-CAM and YOLO object detection.  
The project demonstrates the integration of **hardware tinkering, networking, and AI processing** in a compact system. It serves as a **proof-of-concept** for potential applications in monitoring or security, such as patrolling small areas or assisting in object/activity detection.

> ⚠️ This is a prototype and **not a fully deployed system**.

---

## Features
- **Hardware modification:** Replaced stock drone camera with ESP32-CAM for flexible video capture  
- **Real-time video streaming:** Video transmitted over UDP to a ground station  
- **AI-based object detection:** YOLO model runs on laptop to detect objects in live video feed  
- **Prototype demonstration:** Combines drone mobility with AI vision for monitoring applications  
- **Safe and controlled testing:** Manual flight ensures safe operation during development  

---

## Prototype Setup

### Hardware
- **Drone:** Syma X5SW, chosen for its affordability and modifiability  
- **Camera:** ESP32-CAM module, mounted in place of the original camera  
- **Flight mode:** Manual control during testing  
- **Power management:** Standard 500mah LiPo drone battery  

### Software
- **Video Streaming:** UDP protocol for low-latency transmission of live video  
- **Video Reassembly:** Python script on ground station reconstructs video frames from UDP packets  
- **AI Detection:** YOLO object detection model applied on reassembled video feed in real-time  
- **Output:** Detected objects displayed on the laptop screen with bounding boxes and confidence scores  

---

## Workflow
1. ESP32-CAM captures live video feed from the drone  
2. Video frames are transmitted over **UDP** to the ground station  
3. Python program on laptop **reassembles video frames** for processing  
4. YOLO object detection is run **live** on the incoming frames  
5. Detected objects are displayed visually and optionally logged for analysis  

> This setup allows testing AI-based monitoring without fully autonomous drone flight.

---

## Challenges & Learning
- **Hardware integration:** Successfully replaced the stock camera with ESP32-CAM and maintained flight stability  
- **Low-latency streaming:** Learned to transmit video efficiently using UDP while minimizing packet loss and delays  
- **Real-time AI processing:** Implemented YOLO detection pipeline that can handle live drone video feed  
- **System design:** Explored combining hardware, networking, and AI for mobile sensing applications  
- **Limitations:** Manual flight and lack of autonomous behavior; processing offloaded to ground station due to ESP32-CAM limitations  

---

## Potential Applications
- Campus or small-area patrolling with object detection  
- Monitoring for specific objects or activities in controlled environments  
- Prototype for research in **mobile AI vision systems**  

---

## Media
*(Add screenshots, GIFs, or short demo videos showing YOLO detection on live drone feed)*

---

## Notes
This is a **prototype project** meant to demonstrate skills in:  
- Hardware modification and integration  
- Real-time video streaming over network protocols  
- Applying AI models (YOLO) to live video feeds  
- Building proof-of-concept systems combining mobility and AI  

It is **not a deployed security or surveillance system**.