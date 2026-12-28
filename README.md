
# AI-Based Cyber Threat Detection System

![Cybersecurity Banner](assets/cyber-security-banner.gif)

<p align="center">AI-powered network security monitoring and intelligent threat detection.</p>

![Python](https://img.shields.io/badge/Python-3776AB?style=flat-square&logo=python&logoColor=white)
![React](https://img.shields.io/badge/React-20232A?style=flat-square&logo=react&logoColor=61DAFB)
![Node.js](https://img.shields.io/badge/Node.js-339933?style=flat-square&logo=nodedotjs&logoColor=white)
![MongoDB](https://img.shields.io/badge/MongoDB-47A248?style=flat-square&logo=mongodb&logoColor=white)
![Machine Learning](https://img.shields.io/badge/Machine_Learning-FF6F00?style=flat-square)

## Overview

An AI-powered cybersecurity system designed to analyze network activities, detect suspicious behavior, and identify potential cyber threats using Machine Learning and Deep Learning techniques.

The system focuses on detecting Brute Force, SQL Injection (SQLi), and Cross-Site Scripting (XSS), with a web-based dashboard for threat monitoring and visualization.

Developed as part of the Final Year Software Development Project (SDP).

## Key Features

- AI/ML-based threat detection and classification.
- Brute Force, SQL Injection, and XSS detection.
- LSTM-based behavioral analysis.
- Suspicious activity monitoring and threat logging.
- Interactive security monitoring dashboard.
- Hybrid rule-based and machine learning detection.

## System Architecture

```mermaid
flowchart TD
    A[Network Traffic and Logs] --> B[Data Preprocessing]
    B --> C[AI / ML Detection Engine]
    C --> D[Threat Classification]
    D --> E[Alerts and Threat Logging]
    E --> F[Admin Dashboard]
    B <--> G[(MongoDB Atlas)]
    D <--> G
```

## Technology Stack

| Component | Technologies |
|---|---|
| Frontend | React.js |
| Backend | Node.js, Express.js |
| AI/ML | Python, TensorFlow, Scikit-learn |
| Data Processing | Pandas, NumPy |
| Database | MongoDB Atlas |
| Deployment | Render |

## Dataset

- NSL-KDD
- CICIDS2017
- Custom security log data

Preprocessing includes normalization, feature extraction, and dataset balancing.

## Results

- Successfully tested SQL Injection and XSS detection.
- Implemented LSTM-based suspicious activity detection.
- Achieved an S Grade in final-year project evaluation.
- Developed a dashboard for security monitoring and visualization.

## Dashboard Preview

![Security Dashboard](assets/dashboard-overview.png)

## Future Improvements

- Advanced anomaly detection.
- SIEM integration.
- Automated threat intelligence.
- Cloud-based deployment.
- IoT security monitoring.

## Contributors

- **Ramteja Reddy Boggala** — Project Lead, AI/ML and Backend
- **Vooranduru Sujan Venkat** — Cybersecurity
- **Devendra Shendkar** — Frontend Development

## License

MIT License
