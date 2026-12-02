## About me 👋
I am Rahul, a computer science undergraduate from TIET, Patiala. My major interest is cybersecurity/networksecurity. I also build full stack applications and work on ML projects.

---

## 🛠️ Technical Skills

### Languages

![C](https://img.shields.io/badge/C-00599C?style=flat\&logo=c\&logoColor=white)
![C++](https://img.shields.io/badge/C%2B%2B-00599C?style=flat\&logo=cplusplus\&logoColor=white)
![Python](https://img.shields.io/badge/Python-3776AB?style=flat\&logo=python\&logoColor=white)
![Java](https://img.shields.io/badge/Java-ED8B00?style=flat\&logo=openjdk\&logoColor=white)
![JavaScript](https://img.shields.io/badge/JavaScript-F7DF1E?style=flat\&logo=javascript\&logoColor=black)

### Web Technologies

![HTML5](https://img.shields.io/badge/HTML5-E34F26?style=flat\&logo=html5\&logoColor=white)
![CSS3](https://img.shields.io/badge/CSS3-1572B6?style=flat\&logo=css3\&logoColor=white)

### Frameworks & Runtimes

![React](https://img.shields.io/badge/React-20232A?style=flat\&logo=react\&logoColor=61DAFB)
![Node.js](https://img.shields.io/badge/Node.js-339933?style=flat\&logo=node.js\&logoColor=white)
![Express.js](https://img.shields.io/badge/Express.js-000000?style=flat\&logo=express\&logoColor=white)
![Spring Boot](https://img.shields.io/badge/Spring%20Boot-6DB33F?style=flat\&logo=springboot\&logoColor=white)
![FastAPI](https://img.shields.io/badge/FastAPI-009688?style=flat\&logo=fastapi\&logoColor=white)
![Mongoose](https://img.shields.io/badge/Mongoose-880000?style=flat\&logo=mongoose\&logoColor=white)

### Databases

![MySQL](https://img.shields.io/badge/MySQL-4479A1?style=flat\&logo=mysql\&logoColor=white)
![MongoDB](https://img.shields.io/badge/MongoDB-47A248?style=flat\&logo=mongodb\&logoColor=white)

### Tools & Software

![Git](https://img.shields.io/badge/Git-F05032?style=flat\&logo=git\&logoColor=white)
![GitHub](https://img.shields.io/badge/GitHub-181717?style=flat\&logo=github\&logoColor=white)
![VS Code](https://img.shields.io/badge/VS%20Code-007ACC?style=flat\&logo=visual-studio-code\&logoColor=white)
![VirtualBox](https://img.shields.io/badge/VirtualBox-183A61?style=flat\&logo=virtualbox\&logoColor=white)
![CVAT](https://img.shields.io/badge/CVAT-5C5CFF?style=flat\&logoColor=white)

### Cybersecurity & OS

![Kali Linux](https://img.shields.io/badge/Kali%20Linux-557C94?style=flat\&logo=kalilinux\&logoColor=white)
![Linux](https://img.shields.io/badge/Linux-FCC624?style=flat\&logo=linux\&logoColor=black)
![Wireshark](https://img.shields.io/badge/Wireshark-1679A7?style=flat\&logo=wireshark\&logoColor=white)
![Nmap](https://img.shields.io/badge/Nmap-4682B4?style=flat\&logoColor=white)
![Metasploit](https://img.shields.io/badge/Metasploit-2596CD?style=flat\&logoColor=white)

---

## 🚀 Highlighted Projects

### 🛡️ AURA-IoMT — Explainable KAN Digital Twin for Zero-Day IDS
An intrinsically explainable Behavioral Digital Twin and zero-day intrusion detection system for Internet of Medical Things (IoMT) networks.

**Tech:** Python • PyTorch • Kolmogorov-Arnold Networks (KAN) • FastAPI • Scikit-Learn • Matplotlib

- Implemented a custom `KANLinear` layer in PyTorch using Cox-de Boor cubic B-splines to build a semi-supervised Digital Twin autoencoder (`1,404` parameters) trained exclusively on benign patient vitals and network telemetry.
- Built a FastAPI inference backend and real-time Clinical SOC dashboard with per-feature reconstruction residual attribution and learned B-spline visualizations, achieving 99.25% accuracy and 1.000 ROC-AUC on a 25,000-sample synthetic cyber-physical IoMT benchmark.

💻 **Repository:** [https://github.com/Rahularo123/kan-implemented-ids-digital-twin](https://github.com/Rahularo123/kan-implemented-ids-digital-twin)

---

### 🎟️ Joy Events — Conference Registration & Operations Platform
A full-stack onsite conference registration, badge printing, privilege redemption, and CME tracking platform.

**Tech:** Java 21 • Spring Boot • Spring Data JPA • H2 Database • OpenPDF • ZXing • WebRTC • Bootstrap 5

- Engineered a multi-module Spring Boot backend (10 controllers, 11 services, 13 JPA entities) supporting bulk CSV delegate onboarding, 4×6 thermal badge calibration and PDF generation with ZXing QR codes, and dynamic A4 CME certificates.
- Built a mobile QR counter scanner with anti-passback validation and Web Audio feedback, live auditorium occupancy and CME credit tracking, WebRTC webcam attendance capture, scanning matrix exports, and an E-Poster gallery.

💻 **Repository:** [https://github.com/Rahularo123/conference-event-management](https://github.com/Rahularo123/conference-event-management)

---

### 🔍 Structural Defect Detection using YOLOv8
An object detection model developed to recognize structural anomalies from image datasets.

**Tech:** Python • YOLOv8 • CVAT • Google Colab

- Independently annotated a custom dataset of 834 images with bounding-box labels across four structural defect categories: crack, spalling, exposed rebar, and algae.
- Trained a YOLOv8m object detection model for 100 epochs, achieving 90.7% mAP@50, 85.1% precision, and 84.6% recall on the validation set.

💻 **Repository:** [https://github.com/Rahularo123/ObjectDetection-civil](https://github.com/Rahularo123/ObjectDetection-civil)

---

### 🔐 PhishGuard — AI-Powered Phishing URL Detector
A full-stack MERN and Python ML threat-intelligence web app that evaluates suspicious URLs in real time with explainable security flags.

**Tech:** React • Node.js • Express • MongoDB Atlas • Python • Flask • Scikit-Learn • Google Safe Browsing API

- Built a hybrid detection pipeline combining a `RandomForestClassifier` trained on 26 URL lexical/TLD features with live Google Safe Browsing API v4 lookups, IDN Punycode (`xn--`) and mixed-script homoglyph detection, and Levenshtein brand-impersonation checks across 50+ targeted domains.
- Implemented concurrent RDAP domain-age verification and live SSL/TLS handshake certificate forensics (`ThreadPoolExecutor`) behind an Express + JWT-authenticated REST API and a React dashboard with risk scoring, severity flags, and scan history.

💻 **Repository:** [https://github.com/Rahularo123/phishing-url-detector](https://github.com/Rahularo123/phishing-url-detector)
