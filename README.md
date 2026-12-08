# -Road-Hazard-Detection-Risk-Prioritization-and-Predictive-Maintenance-System
An IoT-enabled smart road monitoring system that uses AI-based computer vision and GPS tracking to detect road hazards in real time, calculate risk scores, prioritize maintenance, and support predictive road infrastructure management.
# An IoT-Enabled Real-Time Road Hazard Detection, Risk Prioritization and Predictive Maintenance System

## Problem Statement

Road infrastructure faces several problems, including potholes, road cracks, waterlogging and damaged road surfaces. These hazards create safety risks for drivers, pedestrians and other road users. Traditional road monitoring methods often depend on manual inspections and citizen complaints, which can delay hazard identification and maintenance activities. Furthermore, authorities face difficulties in determining which road hazards require immediate attention when multiple issues are reported. The absence of integrated real-time monitoring, risk-based prioritization and historical maintenance analysis makes efficient road management challenging.

## Description

The proposed IoT-Enabled Real-Time Road Hazard Detection, Risk Prioritization and Predictive Maintenance System is designed to improve road safety and infrastructure management through the integration of Internet of Things (IoT), Artificial Intelligence (AI), GPS technology and data analytics.

The system uses an IoT-enabled camera setup to capture road images while a vehicle travels along different road sections. AI-based computer vision techniques are used to identify road hazards such as potholes, cracks and damaged road surfaces. GPS technology records the geographical coordinates of detected hazards, allowing their locations to be visualized on an interactive map.

A risk assessment engine calculates a risk score between 0 and 100 by considering factors such as hazard severity, traffic density, road user exposure, location importance and hazard recurrence. Based on the calculated score, hazards are categorized into Low, Medium, High and Critical risk levels.

The detected information is stored in a centralized database and presented through a web-based monitoring dashboard. Citizens can also report road hazards, while authorities can monitor reports, prioritize maintenance activities and track repair progress.

By analyzing historical hazard records and recurring road damage, the system aims to support predictive maintenance and help authorities move from reactive road repairs towards proactive, data-driven road infrastructure management.

## Key Features

- **IoT-Based Road Monitoring:** Uses an IoT-enabled camera system to collect road images and monitor road conditions.
- **AI-Based Hazard Detection:** Identifies potholes, cracks and damaged road surfaces using computer vision.
- **GPS-Based Location Tracking:** Captures the geographical coordinates of detected road hazards.
- **Dynamic Risk Scoring:** Calculates a risk score from 0 to 100 based on multiple risk assessment factors.
- **Risk-Based Prioritization:** Classifies road hazards into Low, Medium, High and Critical categories.
- **Real-Time Monitoring Dashboard:** Displays detected hazards, GPS locations and risk levels through an interactive map.
- **Citizen Reporting:** Enables citizens to submit road hazard reports with images and location information.
- **Maintenance and Recurrence Tracking:** Tracks repair status and identifies repeatedly occurring road hazards to support predictive maintenance.

## Technologies Used

- **Programming Language:** Python
- **Internet of Things (IoT):** ESP32-CAM
- **GPS Tracking:** GPS Module
- **Artificial Intelligence:** YOLO
- **Computer Vision:** OpenCV
- **Data Processing:** NumPy
- **Backend:** Flask
- **Frontend:** HTML, CSS, JavaScript
- **Map Integration:** Leaflet.js
- **Database:** MySQL
- **Edge Computing (Optional):** Raspberry Pi

## Tools Used

- Visual Studio Code
- Git and GitHub
- Google Colab
- Postman
- Arduino IDE
- Web Browser

## Team Members

| Name | Roll Number | Role |
|---|---|---|
| [Team Member 1] | [Roll Number] | Team Lead and Project Integration |
| [Team Member 2] | [Roll Number] | IoT and Hardware Development |
| [Team Member 3] | [Roll Number] | AI Model and Computer Vision |
| [Team Member 4] | [Roll Number] | Backend, Database and Frontend |

## How to Run

1. Clone the repository:

   ```bash
   git clone https://github.com/USERNAME/IoT-SmartRoad.git
   ```

2. Navigate to the project directory:

   ```bash
   cd IoT-SmartRoad
   ```

3. Install the required dependencies:

   ```bash
   pip install -r requirements.txt
   ```

4. Configure the database and environment variables.

5. Connect and configure the IoT camera and GPS hardware.

6. Start the backend application:

   ```bash
   python app.py
   ```

7. Open the application in your browser:

   ```text
   http://127.0.0.1:5000
   ```

**Note:** Detailed installation instructions, hardware configuration and execution steps will be updated as the project implementation progresses.
