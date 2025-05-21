# Test Results

## 1. INTRODUCTION

### 1.1 Version Control

| Version No | Description of Changes | Date          |
|------------|------------------------|---------------|
| 1.0        | First Version          | March 23, 2025 |

---

### 1.2 Overview

This test plan was prepared to evaluate the functionality and accuracy of the waste separation system developed within the scope of the Resort project. The project covers data collection, classification, recording and interface display processes.

---

### 1.3 Scope

This document outlines the test strategy for the software and hardware components of the Intelligent Recycling System including image classification, sensor-actuator interactions, waste sorting mechanisms, and performance under real-world conditions.

---

### 1.4 Terminology

| Acronym | Definition |
|--------|------------|
| YO     | YOLOv11 Detection |
| RPi    | Raspberry Pi Controller |
| ARD    | Arduino Sensors & Actuators |
| WM     | Waste Sorting Mechanism |
| UX     | User Experience |
| PERF   | Performance & Scalability |
| SEC    | Security & Privacy |
| ROI    | Return on Investment & Market Acceptance |

---

## 2. FEATURES TO BE TESTED

### 2.1 YOLOv11 Waste Detection (YO)

- Test the accuracy and consistency of YOLOv11 model to detect waste types.

### 2.2 Raspberry Pi Control System (RPi)

- Test if the Raspberry Pi runs inference correctly and controls connected components.

### 2.3 Arduino Sensors & Actuators (ARD)

- Test if Arduino collects sensor data (metal, proximity) and controls motors, servos.