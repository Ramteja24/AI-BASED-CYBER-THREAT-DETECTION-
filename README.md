# AI-Based Cyber Threat Detection System

\<p align="center">
&#x20; \<img src="assets/cyber-security-banner.gif" alt="AI Cyber Threat Detection" width="100%" />
\</p>

\<p align="center">
&#x20; AI-powered network security monitoring and intelligent threat detection.
\</p>

\<p align="center">   ![Python]\([https://img.shields.io/badge/Python-3776AB?style=flat-square&logo=python&logoColor=white](https://img.shields.io/badge/Python-3776AB?style=flat-square\&logo=python\&logoColor=white))   ![React]\([https://img.shields.io/badge/React-20232A?style=flat-square&logo=react&logoColor=61DAFB](https://img.shields.io/badge/React-20232A?style=flat-square\&logo=react\&logoColor=61DAFB))   ![Node.js]\([https://img.shields.io/badge/Node.js-339933?style=flat-square&logo=nodedotjs&logoColor=white](https://img.shields.io/badge/Node.js-339933?style=flat-square\&logo=nodedotjs\&logoColor=white))   ![MongoDB]\([https://img.shields.io/badge/MongoDB-47A248?style=flat-square&logo=mongodb&logoColor=white](https://img.shields.io/badge/MongoDB-47A248?style=flat-square\&logo=mongodb\&logoColor=white))   ![Machine Learning]\([https://img.shields.io/badge/Machine_Learning-FF6F00?style=flat-square](https://img.shields.io/badge/Machine_Learning-FF6F00?style=flat-square)) \</p>

## Overview

An AI-powered cybersecurity system designed to analyze network activities, detect suspicious behavior, and identify potential cyber threats using Machine Learning and Deep Learning techniques.

The system focuses on detecting attacks such as Brute Force, SQL Injection (SQLi), and Cross-Site Scripting (XSS), with a web-based dashboard for monitoring and threat visualization.

Developed as part of the Final Year Software Development Project (SDP).

## Key Features

- AI/ML-based threat detection and classification.
- Detection of Brute Force, SQL Injection, and XSS attacks.
- LSTM-based behavioral analysis.
- Suspicious activity monitoring and threat logging.
- Web-based dashboard with real-time visualizations.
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

| Component       | Technologies                     |
| --------------- | -------------------------------- |
| Frontend        | React.js                         |
| Backend         | Node.js, Express.js              |
| AI/ML           | Python, TensorFlow, Scikit-learn |
| Data Processing | Pandas, NumPy                    |
| Database        | MongoDB Atlas                    |
| Deployment      | Render                           |

## Dataset

- NSL-KDD
- CICIDS2017
- Custom security log data

Data preprocessing includes normalization, feature extraction, and dataset balancing.

## Results

- Successfully tested SQL Injection and XSS detection.
- Implemented LSTM-based detection for suspicious activity.
- Achieved an S Grade in final-year project evaluation.
- Developed a dashboard for security monitoring and threat visualization.

## Dashboard Preview

\<p align="center">
&#x20; \<img src="assets/dashboard-overview\.png" alt="Security Dashboard" width="90%" />
\</p>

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
