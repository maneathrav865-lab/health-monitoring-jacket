Health Monitoring Jacket for Continuous Patient Health Tracking

Project Overview

The Health Monitoring Jacket is a wearable system designed to continuously monitor important health parameters of a patient in real time. The system helps doctors, caregivers, and patients track health conditions without frequent hospital visits.

This project uses low-cost sensors and microcontrollers to measure body temperature, heart rate, SpO₂ (oxygen level), and ECG signals. The collected data is displayed on screens and can also be transmitted to a mobile phone using Bluetooth.

The project supports Sustainable Development Goal (SDG 3): Good Health and Well-Being by providing an affordable healthcare monitoring solution.

---

Problem Statement

Traditional health monitoring systems have several limitations:

- Hospital monitoring equipment is expensive and bulky.
- Continuous monitoring is difficult outside hospitals.
- Elderly people and patients cannot visit hospitals frequently.
- Most wearable devices monitor only one or two health parameters.

Because of these issues, there is a need for a low-cost wearable system that can monitor multiple vital signs continuously.

---

Proposed Solution

The Health Monitoring Jacket provides a portable and affordable solution that can:

- Monitor temperature, heart rate, SpO₂, and ECG
- Display real-time data
- Send data wirelessly to a mobile device
- Use rechargeable batteries for sustainable operation

---

System Architecture

Input Sensors

- DS18B20 Sensor – Measures body temperature
- MAX30100 Sensor – Measures heart rate and SpO₂
- AD8232 Sensor – Captures ECG signals

Processing Unit

- Arduino Uno – Processes temperature, heart rate, and SpO₂ data
- Arduino Nano – Processes ECG signals and handles communication

Output Display

- I2C LCD Display – Shows temperature, heart rate, and SpO₂ values
- OLED Display – Displays real-time ECG waveform

Wireless Communication

- Bluetooth Module – Sends health data to a mobile phone for monitoring.

---

Features

- Continuous real-time health monitoring
- Wearable and portable system
- Wireless Bluetooth connectivity
- Multiple health parameters monitoring
- Affordable and low-cost design

---

Sustainability Aspects

- Uses rechargeable batteries to reduce energy waste
- Uses low-cost electronic components
- Reduces hospital visits and healthcare costs

---

Applications

- Remote patient health monitoring
- Elderly care and home healthcare
- Fitness and sports monitoring
- Hospital pre-check and ward monitoring

---

Social Impact

- Improves healthcare access in rural and remote areas
- Enables early detection of health problems
- Reduces hospital workload
- Promotes preventive healthcare and health awareness

---

Team Details

Team Name: Health_Spark
Institute: D.K.T.E Society’s Textile and Engineering Institute
Department: Electrical Engineering

---

Technologies Used

- Arduino Uno
- Arduino Nano
- DS18B20 Temperature Sensor
- MAX30100 Pulse Oximeter Sensor
- AD8232 ECG Sensor
- Bluetooth Module
- I2C LCD Display
- OLED Display

---

Future Improvements

- Mobile app for real-time monitoring
- Cloud data storage for medical records
- Emergency alert system for critical health conditions
- Integration with hospital monitoring systems
