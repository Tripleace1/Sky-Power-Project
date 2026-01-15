# Sky-Power-Project
SkyPower-UAV

Low-Cost Autonomous UAV for Power Transmission Line Monitoring Using Computer Vision and Embedded AI

1. Overview

SkyPower-UAV is a low-cost, autonomous unmanned aerial vehicle system designed for power transmission line monitoring in underserved and infrastructure-constrained regions. The system integrates computer vision, embedded systems, and autonomous navigation to detect structural anomalies, vegetation encroachment, and component faults along transmission corridors.

Conventional ground-based inspection methods are slow, risky, and economically inefficient, while existing aerial inspection solutions remain expensive and inaccessible. SkyPower-UAV addresses this gap by combining cost-effective hardware, onboard intelligence, and scalable software architecture to enable reliable and repeatable inspections.

2. Problem Statement

Power transmission infrastructure in developing regions suffers from:

Limited inspection frequency

High operational costs

Safety risks to maintenance personnel

Delayed fault detection leading to outages and losses

There is a need for an affordable, autonomous, and intelligent aerial inspection system capable of operating in challenging environments with minimal human intervention.

3. System Architecture

The SkyPower-UAV system is composed of four tightly coupled layers:

• Aerial Platform Layer

Multirotor UAV frame

Brushless DC motors and ESCs

Lithium-based power system

• Navigation and Control Layer

Pixhawk flight controller

GPS and IMU sensors

Autonomous waypoint execution via Mission Planner

• Perception and Intelligence Layer

Onboard camera system

Computer vision models for fault detection

Embedded AI inference pipeline

• Ground and Data Layer

Mission planning and telemetry

Data storage and post-processing

Visualization and analysis tools

(System block diagram to be added in /docs)

4. Hardware Components

Pixhawk Flight Controller

GPS Module

IMU (Accelerometer + Gyroscope)

High-resolution camera module

Brushless motors and ESCs

Power distribution board

LiPo battery

The hardware configuration prioritizes modularity, cost reduction, and field serviceability.

5. Software Stack

Flight Control: PX4 / ArduPilot

Mission Planning: Mission Planner

Programming Languages: Python, C/C++

Computer Vision: OpenCV, deep learning models

Embedded Processing: Companion computer or edge device

Data Analysis: Python-based pipelines

6. Key Features

Autonomous waypoint-based inspection missions

Vision-based detection of transmission line anomalies

Low-cost hardware architecture suitable for local deployment

Modular design for sensor and model upgrades

Scalable framework for future AI integration

7. Results and Demonstration

Initial experimental evaluations demonstrate:

Stable autonomous flight along predefined transmission corridors

Successful acquisition of inspection imagery

Feasibility of onboard or near-edge computer vision processing

(Flight logs, sample images, and detection outputs to be added)

8. Research Relevance

This project supports ongoing research in:

UAV-based infrastructure monitoring

Embedded artificial intelligence

Power system reliability and maintenance

Autonomous navigation in constrained environments

The system architecture aligns with IEEE research directions in smart grids, autonomous systems, and AI-assisted inspection.

9. Future Work

Planned enhancements include:

Real-time onboard fault classification

GPS-denied navigation using visual-inertial methods

LiDAR integration for 3D corridor mapping

Edge-AI optimization for low-power inference

Cloud-based inspection analytics dashboard

10. License

This project is intended for research and academic use.
Licensing details will be updated as development progresses.
