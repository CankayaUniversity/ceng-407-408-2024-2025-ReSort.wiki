# ÇANKAYA UNIVERSITY
## FACULTY OF ENGINEERING
### COMPUTER ENGINEERING DEPARTMENT

### Test Plan, Test Design Specifications and Test Cases
*Version 1*

### CENG 408  
*Innovative System Design and Development II*

## INTELLIGENT RECYCLING SYSTEM

*[Ahmet Eren Bostan] 202011018*  
*[Ömer Elmas] 202011209*  
*[Emre Can Erkul] 202011007*  
*[Fırat Can Ağa] 202011080*  
*[Fatih Cumhur Öğütçü] 2020xxxxxx*  

*Advisor: [Abdül Kadir Görür]*

---

## Table of Contents
1. INTRODUCTION  
   1.1 Version Control  
   1.2 Overview  
   1.3 Scope  
   1.4 Terminology  
2. FEATURES TO BE TESTED  
   2.1 YOLOv11 Waste Detection (YO)  
   2.2 Raspberry Pi Control System (RPi)  
   2.3 Arduino Sensors & Actuators (ARD)  
   2.4 Waste Sorting Mechanism (WM)  
   2.5 User Experience (UX)  
   2.6 Performance & Scalability (PERF)  
   2.7 Security & Privacy (SEC)  
   2.8 ROI & Market Acceptance (ROI)  
3. FEATURES NOT TO BE TESTED  
4. ITEM PASS/FAIL CRITERIA  
   4.1 Exit Criteria  
5. REFERENCES  
6. TEST DESIGN SPECIFICATIONS  
   6.1 YOLOv11 Waste Detection (YO)  
   6.2 Raspberry Pi Control System (RPi)  
   6.3 Arduino Sensors & Actuators (ARD)  
   6.4 Waste Sorting Mechanism (WM)  
   6.5 User Experience (UX)  
   6.6 Performance & Scalability (PERF)  
   6.7 Security & Privacy (SEC)  
   6.8 ROI & Market Acceptance (ROI)  
7. Detailed Test Cases  

---

## INTRODUCTION

### Version Control
| Version No | Description of Changes | Date |
|------------|------------------------|------|
| 1.0        | First Version           | March 23, 2025 |

---

### Overview
The Intelligent Recycling System is an embedded solution utilizing machine learning (YOLOv11), Raspberry Pi, Arduino-based sensors, and actuators to classify and separate waste into categories such as plastic, metal, paper, organic, and glass.

---

### Scope
This document outlines the test strategy for the software and hardware components of the Intelligent Recycling System including image classification, sensor-actuator interactions, waste sorting mechanisms, and performance under real-world conditions.

---