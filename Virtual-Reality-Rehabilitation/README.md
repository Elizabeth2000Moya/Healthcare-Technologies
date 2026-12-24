<p align="center">
  <img src="https://raw.githubusercontent.com/Elizabeth2000Moya/Elizabeth2000Moya/main/virtual_reality.png" width="70%" alt="Virtual Reality for Rehabilitation">
</p>

<h1 align="center">Virtual Reality for Rehabilitation</h1>

<p align="center">
  Virtual Reality · Human Motion Tracking · Neurorehabilitation
</p>

<p align="center">
  <img src="https://img.shields.io/badge/Healthcare_Technologies-0078D4?style=for-the-badge">
  <img src="https://img.shields.io/badge/Virtual_Reality-173B60?style=for-the-badge">
  <img src="https://img.shields.io/badge/Motion_Tracking-173B60?style=for-the-badge">
</p>

---

## Project Overview

This academic engineering project investigates the application of immersive Virtual Reality (VR) technologies to motor rehabilitation, particularly for patients with motor impairments following a stroke.

The research focuses on a rehabilitation system designed at the Human Movement Analysis Laboratory of the Juan Bruno Zayas Alfonso General Hospital in Santiago de Cuba.

The system combines Microsoft Kinect motion tracking with Google Cardboard stereoscopic visualization, providing a low-cost technological approach to motor rehabilitation.

### Project Objectives

- Investigate virtual reality applications in neurorehabilitation.
- Analyze human motion tracking and biomechanical parameters.
- Study personalized rehabilitation exercises for upper and lower limbs.
- Analyze automatic therapy monitoring and audiovisual feedback.
- Identify technical, ergonomic and economic limitations.

### Rehabilitation Exercises

The rehabilitation system supports three customizable exercise paradigms.

| Exercise | Description | Target |
|---|---|---|
| Standing Object Avoidance | Avoiding virtual objects through full-body movements. | Lower limbs, balance and coordination |
| Seated Horizontal | Intercepting virtual targets in the horizontal plane. | Upper limbs |
| Seated Frontal | Intercepting virtual targets in the frontal plane with increased complexity. | Upper limbs |

### Therapy Configuration

Rehabilitation sessions are organized into three stages:

- Warm-up
- Active training
- Relaxation

The rehabilitation specialist can customize:

- Exercise duration.
- Object movement speed.
- Distance between virtual objects.
- Movement direction.
- Exercise difficulty.

The standing object avoidance exercise uses a 3 × 3 spatial matrix to configure nine possible object trajectories.

<p align="center">
  <img src="./images/therapy_configuration.png" width="65%" alt="Therapy Configuration">
  <img src="./images/movement_directions.png" width="25%" alt="Movement Directions">
</p>

<p align="center">
  <i>Therapy configuration interface and spatial movement directions.</i>
</p>

---

## Hardware & Software

### Hardware

![Microsoft Kinect](https://img.shields.io/badge/Microsoft_Kinect-107C10?style=for-the-badge)
![Google Cardboard](https://img.shields.io/badge/Google_Cardboard-4285F4?style=for-the-badge)
![Wi-Fi](https://img.shields.io/badge/WiFi-0078D4?style=for-the-badge)

### Microsoft Kinect

The Microsoft Kinect sensor provides contactless human motion tracking through RGB imaging, infrared depth sensing and skeletal tracking.

<p align="center">
  <img src="./kinect_sensor.png" width="85%" alt="Microsoft Kinect Hardware Components">
</p>

<p align="center">
  <i>Microsoft Kinect sensor and its main hardware components.</i>
</p>
| Parameter | Specification |
|---|---|
| RGB camera resolution | 640 × 480 pixels |
| Frame rate | 30 FPS |
| Horizontal field of view | 57° |
| Vertical field of view | 43° |
| Depth range | 1.2–3.5 m |
| Physical tilt range | ±27° |
| Skeletal tracking | 20 body joints |
| Communication | USB |

### Human Motion Tracking

The Kinect sensor tracks 20 anatomical points, allowing the system to analyze body movements without requiring handheld controllers or wearable motion sensors.

<p align="center">
  <img src="./skeletal_trackin.png" width="43%" alt="Skeletal Tracking">
  <img src="./coordinate_system.png" width="48%" alt="Kinect Coordinate System">
</p>

<p align="center">
  <i>Human skeletal tracking and Kinect three-dimensional coordinate system.</i>
</p>

### Google Cardboard

Google Cardboard provides a low-cost immersive virtual reality experience through a smartphone and stereoscopic lenses.

Stereoscopic visualization generates separate images for each eye, creating the perception of three-dimensional depth.

<p align="center">
  <img src="./stereoscopic_vision.png" width="85%" alt="Stereoscopic Vision">
</p>

<p align="center">
  <i>Stereoscopic visualization of a virtual reality environment.</i>
</p>

### Additional Hardware

| Component | Function |
|---|---|
| Android smartphone | Virtual environment visualization |
| Gyroscope | Orientation tracking |
| Computer | Data processing and therapy supervision |
| Wi-Fi interface | Wireless communication |
| Google Cardboard lenses | Stereoscopic visualization |

### Software

![Windows](https://img.shields.io/badge/Windows-0078D4?style=for-the-badge)
![Android](https://img.shields.io/badge/Android-3DDC84?style=for-the-badge&logo=android&logoColor=white)
![Microsoft Access](https://img.shields.io/badge/Microsoft_Access-A4373A?style=for-the-badge)
![Google Cardboard SDK](https://img.shields.io/badge/Google_Cardboard_SDK-4285F4?style=for-the-badge)

| Software | Application |
|---|---|
| Microsoft Windows | Server application |
| Android | Mobile client application |
| Google Cardboard SDK | Stereoscopic visualization |
| Microsoft Access | Database management |
| PDF Reports | Rehabilitation session reporting |
| CSV Export | Data export for statistical analysis |

---

## Results
---

## Results

The monitoring system was successfully developed and tested, achieving satisfactory results during interactive virtual reality rehabilitation exercises.

The system successfully captured, monitored, and processed user movement data in real time while the user interacted with the virtual environment.

### Main Achievements

- Real-time human motion tracking.
- Acquisition and processing of user movement data.
- Automatic monitoring of rehabilitation exercises.
- Analysis of user performance during gameplay.
- Audiovisual feedback within the virtual environment.

### Experimental Demonstration

The following images illustrate the experimental setup using Microsoft Kinect and Google Cardboard, as well as the virtual rehabilitation environment developed in Unity.

<p align="center">
  <img src="./experimental_setup.png" width="48%" alt="Experimental Setup">
  <img src="./virtual_environment.png" width="48%" alt="Virtual Environment">
</p>

<p align="center">
  <i>Experimental setup and virtual rehabilitation environment. AI-restored illustrations based on the original project images.</i>
</p>

### Video Demonstrations

Video demonstrations of the system are available on my LinkedIn profile.

<p align="center">
  <a href="https://www.linkedin.com/in/elizabeth-moya-rodr%C3%ADguez-5a05ab294">
    <img src="https://img.shields.io/badge/View_on_LinkedIn-0077B5?style=for-the-badge&logo=linkedin&logoColor=white" alt="LinkedIn">
  </a>
</p>
---

[← Back to Healthcare Technologies](../README.md)
