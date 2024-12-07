
# ReSort Project - Software Requirements Specification (SRS)

[ReSort-SRS.pdf](https://github.com/user-attachments/files/18048291/ReSort-SRS.pdf)

---
# 1. INTRODUCTION

## 1.1 Purpose
This document describes the specifications for the **ReSort** project, an intelligent recycling system designed to automate the sorting of recyclable materials using IoT devices, sensors, and machine learning algorithms. The purpose of this document is to define the system requirements for developers and stakeholders and to ensure alignment with project goals, including increased recycling efficiency and reduced waste misclassification.

This document also aims to highlight the environmental benefits of the **ReSort** system, such as reducing landfill dependency and minimizing resource wastage by promoting efficient recycling processes. Furthermore, the system aims to foster environmental awareness among users by providing insightful data on their recycling habits and encouraging sustainable practices. These objectives align with global efforts to combat climate change and promote a circular economy.

## 1.2 Scope of Project
**ReSort** aims to transform traditional waste sorting by implementing a smart, automated system. The project includes sensor and machine learning integration to accurately classify waste into predefined categories (e.g., plastic, metal, organic). It is designed for individual households, municipal recycling centers, and industrial users. The project aims not only to classify waste but also to increase recycling awareness of users. In addition, the system is planned to have an educational aspect. The system provides real-time feedback and analytics, offering environmental and operational benefits, including:

- Reduced human error in sorting.
- Increased recycling rates through accurate classification.
- Scalable deployment across urban and rural settings.

## 1.3 Glossary

- **IoT (Internet of Things)**: Devices connected via the internet for data collection and communication.
- **Machine Learning**: Algorithms enabling the system to classify waste more accurately over time.
- **Sensors**: Devices that measure specific waste properties, such as material type, weight, and shape.
- **User Interface (UI)**: Dashboard or app where users interact with the system.
- **Real-Time Feedback**: Instant notifications or results provided to users based on their interactions with the system.

## 1.4 References
1. Krizhevsky, A., et al. *ImageNet classification with deep convolutional neural networks*.
2. Redmon, J., & Farhadi, A. *YOLOv3: An incremental improvement*.
3. Al Mamun, M., et al. *IoT-based waste management system*.

## 1.5 Overview of the Document
The document is divided into high-level descriptions (Overall Description) and detailed technical specifications (Requirements Specification). These sections cater to stakeholders and technical teams, ensuring all aspects of **ReSort's** design and functionality are clearly defined.

---

# 2. OVERALL DESCRIPTION

## 2.1 Product Perspective
The **ReSort Intelligent Recycling System** is a comprehensive solution designed to revolutionize waste management through automation and intelligence. The system integrates IoT devices, machine learning algorithms, and a user-friendly interface to enhance recycling processes. **ReSort** replaces or complements traditional manual sorting systems by providing a scalable, accurate, and efficient method of waste classification.

### Key Components:
1. **IoT Sensors and Cameras**:
   - Measure material properties (weight, dimensions, material type).
   - Capture images of waste for visual classification.
   - **Examples**:
     - Weight sensors for organic vs. non-organic separation.
     - Cameras for identifying plastics vs. metals.

2. **Machine Learning Algorithms**:
   - Utilize advanced models (e.g., YOLO, CNN) for image-based classification.
   - Continuously improve through retraining using collected data.
   - Classify waste into categories such as plastic, metal, glass, and organic waste with >90% accuracy.

3. **Cloud-Based Analytics**:
   - Store historical waste data for trend analysis and reporting.
   - Use predictive analytics to forecast waste generation patterns.

4. **User Interfaces**:
   - **Mobile Application**: Offers real-time feedback on waste sorting, progress tracking, and recycling tips.
   - **Web Dashboard**: Allows municipalities or administrators to view system performance, manage devices, and generate reports.

### Key Benefits:
- Reduces manual sorting effort and human error.
- Increases recycling rates by automating accurate waste classification.
- Provides users with actionable feedback and progress insights.

## 2.1.1 Development Methodology
The development of the **ReSort Intelligent Recycling System** will follow the Agile Scrum methodology, ensuring iterative progress and adaptability to evolving requirements. Scrum is chosen due to its flexibility and emphasis on regular feedback, which is essential for aligning the system’s functionality with user needs and technological advancements.

### Key Elements of the Methodology:
1. **Sprint Planning**:
   - Development will occur in 2-week sprints, with clear objectives set at the start of each sprint.
   - Deliverables will include functional prototypes for waste classification, IoT integration, and UI components.

2. **Daily Standups**:
   - The development team will conduct short daily meetings to discuss progress, identify blockers, and adjust tasks as needed.

3. **Incremental Delivery**:
   - Features such as real-time waste feedback, classification accuracy tracking, and report generation will be developed and delivered incrementally, ensuring regular testing and feedback.

4. **Backlog Management**:
   - The product backlog will prioritize high-impact features, including sensor integration, machine learning algorithms, and user feedback mechanisms.
   - Low-priority features (e.g., multi-language support, advanced analytics) will be addressed after the core functionalities are implemented.
### 5. User Testing:
- Regular feedback will be gathered from pilot users, including households and municipal operators, during sprint reviews.
- Insights from testing will inform refinements to the system's UI, classification algorithms, and data reporting tools.

### 6. Continuous Integration and Deployment (CI/CD):
- Automated pipelines will be established to ensure rapid integration of new code and features.
- Regular deployment to staging environments will allow early detection of bugs or performance bottlenecks.

### 7. Energy Optimization Analytics:
- The system provides analytics on energy consumption patterns of IoT devices.
- Administrators can use these insights to optimize device usage and reduce overall energy costs.

---

## Tools and Technologies:
- **Project Management**: Jira or Trello for sprint planning and backlog management.
- **Version Control**: GitHub for source code management and collaboration.
- **Collaboration**: Slack or Microsoft Teams for real-time communication.
- **CI/CD Tools**: Jenkins, CircleCI, or GitHub Actions for automated testing and deployment.

---

## Advantages of Scrum for ReSort:
- **Adaptability**: Quick iterations enable adjustments to system requirements based on user feedback or technical discoveries.
- **Transparency**: Regular sprint reviews ensure stakeholders are aware of project progress and challenges.
- **Efficiency**: Continuous testing and integration minimize downtime and ensure the delivery of a high-quality product.
- **Early Identification and Mitigation of Risks**: Through regular sprint reviews and retrospectives, potential risks, such as integration challenges with IoT devices or delays in machine learning model training, are identified early and addressed proactively.

---

## 2.2 User Characteristics

### 2.2.1 Primary User Groups:
1. **Household Users**:
   - Individuals aiming to improve personal recycling habits using automated systems.
   - No technical expertise required; simple, guided interfaces ensure ease of use.

2. **Municipal Operators**:
   - Professionals managing large-scale recycling processes in cities or towns.
   - Moderate technical knowledge needed for system monitoring and basic troubleshooting.

3. **Recycling Facility Administrators**:
   - Technical experts responsible for configuring and maintaining the system's hardware and software components.
   - Require experience in IoT device management, machine learning model deployment, and data analysis.

4. **Educational Institutions**:
   - Schools, universities, and research institutions aiming to educate students about sustainable waste management practices. 
   - The system can be used as a teaching tool in environmental science courses, providing hands-on experience with smart recycling technologies.

5. **Event Organizers**:
   - Organizers of large-scale events (e.g., festivals, sports events) looking to manage waste effectively.
   - **ReSort** can be temporarily deployed to sort and recycle waste generated during events.

---

### User Needs and Preferences:
1. **Household Users**:
   - Real-time classification results and easy-to-understand recycling tips.
   - Monthly and yearly reports summarizing personal recycling impact.

2. **Municipal Operators**:
   - Performance metrics of all IoT-enabled bins and recycling units.
   - Ability to generate compliance reports for government regulations.
## 3. REQUIREMENTS SPECIFICATION

### 3.1 External Interface Requirements

1. **User Interfaces**:
   - Web app with interactive dashboards.
   - Mobile app for real-time notifications.

2. **Hardware Interfaces**:
   - Weight sensors, ultrasonic detectors, and cameras integrated with IoT devices (e.g., Raspberry Pi).

3. **Software Interfaces**:
   - Integration with cloud platforms for storage and AI processing.

4. **Communication Interfaces**:
   - Data transmitted via MQTT protocol over Wi-Fi.

---

### 3.2 Functional Requirements

#### 3.2.1 Sensor Malfunction Detection and Resolution:

**Use Case**:
- Detect Sensor Malfunction.
- Log Error.
- Review and Resolve Issue.

**Diagram**: *(Placeholder for diagram to be added later.)*

---

## 2.3 Assumptions and Dependencies

### 1. System Assumptions:
- Reliable internet connectivity is available for real-time data transmission between IoT devices and cloud storage.
- All deployed sensors and cameras are maintained and calibrated periodically.
- End-users have access to a smartphone or web-enabled device for using the **ReSort** interface.
- Machine learning models used for waste classification assume a diverse and representative dataset is available for training and testing. The accuracy of classifications depends on the quality of these datasets.

### 2. External Dependencies:
- **Cloud Storage**: The system relies on third-party cloud platforms for data storage and processing.
- **Power Supply**: Continuous power supply is necessary for IoT devices to function effectively.

---

### 2.2 User Characteristics (Continued)

#### 3. Administrators:
- Centralized system management for all connected IoT devices.
- Alerts and error reporting for quick resolution of system issues.

#### 4. Educational Institutions:
- Ability to tailor recycling scenarios and classifications to align with specific environmental science curriculums or research objectives.
- Tools to monitor and evaluate the impact of different waste sorting methods during practical lessons.
- Capability to export recycling data for academic analysis or reports.
- A plug-and-play system that can be easily deployed in classrooms or labs without technical expertise.

#### 5. Event Organizers:
- A lightweight and easily transportable system that can be installed and removed quickly at event venues.
- Ability to manage large amounts of waste generated during events with real-time sorting and notifications for bin replacements.
- Summary reports showing the amount of waste sorted, recycled, and overall environmental impact for post-event reviews.
- A simple interface for temporary staff to monitor and manage the system without extensive training.

---

### User Needs and Preferences (Additional Notes):
- **Government Policies**: Compliance with local waste management regulations will affect system deployment and functionality.

