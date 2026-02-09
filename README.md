# IoT MQTT and Cloud Hacking Analysis (Week 10)

## 📌 Project Overview
This repository documents **Week 10 – Task P**, which focuses on setting up an IoT environment using the MQTT protocol, capturing and analyzing MQTT traffic, performing security scanning using Nmap, and conducting cloud footprinting.  
The project demonstrates common IoT and cloud security weaknesses and provides mitigation strategies based on real traffic analysis.

---

## 🎯 Objectives
- Set up an MQTT-based IoT system
- Capture and analyze MQTT traffic using Wireshark
- Identify MQTT message types and protocol behavior
- Detect security weaknesses in MQTT communication
- Perform Nmap scanning on an MQTT broker
- Conduct basic cloud footprinting (AWS)
- Reflect on learning outcomes in IoT and cloud security

---

## 🛠 Tools & Technologies Used
- **Kali Linux** (MQTT Broker)
- **Windows 10** (MQTT Subscriber/Client)
- **Mosquitto MQTT Broker**
- **Wireshark** – Network traffic analysis
- **Nmap** – Service and vulnerability scanning
- **Whois & SSL Scanning** – Cloud footprinting
- **AWS (Amazon Web Services)** – Cloud provider analysis

---

## 🧩 Section A: IoT and Cloud Hacking

### 🔹 MQTT Broker Setup
- Kali Linux VM configured as an MQTT broker
- Mosquitto installed and configured
- Windows 10 VM configured as MQTT subscriber
- Successful publisher–subscriber communication established

### 🔹 MQTT Traffic Capture
- Wireshark used to capture MQTT traffic on port **1883**
- Traffic analyzed during publisher and subscriber communication
- Screenshots captured as evidence

---

## 🔍 MQTT Message Analysis
The following MQTT message types were identified in the Wireshark captures:

- **CONNECT** – Client initiates connection with the broker
- **SUBSCRIBE** – Client subscribes to a topic (e.g., `test/topic`)
- **SUBACK** – Broker acknowledges subscription
- **PINGREQ / PINGRESP** – Keep-alive messages
- **PUBLISH** – Message delivery (topic-based)

### Key Observations
- MQTT version: **3.1.1**
- QoS Level observed: **0 (At most once delivery)**
- Communication was transmitted in **plaintext**

---

## ⚠ Security Breaches Identified
- MQTT traffic sent over **port 1883 (unencrypted)**
- Topics and payloads visible in cleartext
- No authentication enforced on the broker
- QoS 0 used, risking message loss and data inconsistency

### 🔐 Mitigation Strategies
- Use **MQTT over SSL/TLS (port 8883)**
- Enforce username/password authentication
- Implement authorization controls for topics
- Use higher QoS levels (QoS 1 or 2)

---

## 🔎 Task T2: Nmap Scan on MQTT Broker
- Nmap command used:

- Wireshark captured scan-related traffic
- Open and unsecured MQTT port detected
- Indicators of potential attack activity observed

---

## ☁ Task A3: Cloud Footprinting (AWS)
- Whois and SSL certificate analysis performed
- AWS infrastructure details identified
- SSL configuration analyzed for weaknesses

### Security Insights
- Helps narrow attack surface
- Identifies exposed services
- Highlights importance of SSL/TLS security

---

## 📁 Repository Structure
IoT-MQTT-Cloud-Hacking-Analysis/
│
├── README.md
├── report/
│ └── Week10_IoT_MQTT_Cloud_Report.pdf
├── pcaps/
│ └── mqtt_capture.pcapng
├── screenshots/
│ └── wireshark_analysis/
└── references/


---

## 📘 Evidence of Learning
- Strong understanding of MQTT publish–subscribe model
- Practical experience with Wireshark traffic filtering
- Improved skills in Nmap scanning and interpretation
- Enhanced awareness of IoT and cloud security risks
- Importance of documentation and forensic evidence

---

## 🧠 Reflection (Task C1)
This project provided hands-on exposure to IoT and cloud security challenges.  
It strengthened my understanding of MQTT protocol behavior, traffic analysis, and vulnerability identification, preparing me for real-world cybersecurity roles involving IoT and cloud environments.

---

## ⚠ Disclaimer
This project is created **strictly for educational and academic purposes**.  
All systems, configurations, and scenarios are used in a controlled lab environment.
