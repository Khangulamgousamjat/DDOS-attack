# DDoS Attack Detection and Prevention System

### Machine Learning-Based Network Intrusion Detection and Prevention

An intelligent cybersecurity application designed to detect, classify, monitor, and demonstrate the mitigation of Distributed Denial-of-Service (DDoS) attacks using Machine Learning algorithms.

The platform integrates multiple classification models with interactive security dashboards to analyze network traffic, identify potential threats, monitor attack activity, and demonstrate mitigation workflows.

---

## 1. Project Overview

Distributed Denial-of-Service (DDoS) attacks attempt to overwhelm a server or network with excessive traffic, making services unavailable to legitimate users.

Traditional detection approaches may struggle to identify different attack patterns efficiently. This project uses Machine Learning algorithms to analyze network traffic characteristics, detect abnormal behavior, and classify different types of DDoS attacks.

The system combines a Python-based detection engine with Flask and Streamlit interfaces to provide an interactive network security monitoring environment.

## 2. Project Objectives

- Detect abnormal network traffic using Machine Learning.
- Identify and classify different types of DDoS attacks.
- Monitor network traffic and potential security threats.
- Compare multiple Machine Learning classification algorithms.
- Display attack information through interactive dashboards.
- Demonstrate IP blocking and threat mitigation workflows.
- Provide an authenticated security monitoring interface.

## 3. Key Features

### 3.1 Machine Learning-Based Detection

The system integrates four Machine Learning algorithms:

- Random Forest Classifier
- Decision Tree Classifier
- Logistic Regression
- Support Vector Machine (SVM)

Users can switch between available models to evaluate their classification performance.

### 3.2 Multi-Class DDoS Attack Classification

The detection engine supports the following traffic classifications:

| Class | Description |
|---|---|
| Normal | Legitimate network traffic |
| SYN Flood | SYN flood attack |
| UDP Flood | UDP flood attack |
| HTTP Flood | HTTP flood attack |
| DNS Amplification | DNS amplification attack |

### 3.3 Security Monitoring Dashboard

The dashboard provides:

- Network traffic monitoring
- Packets-per-second statistics
- Bandwidth consumption
- Threat classification
- Anomaly scores
- Detected IP information
- Attack monitoring indicators

### 3.4 Attack Simulation

The platform includes controlled attack simulation options to demonstrate detection behavior.

Supported scenarios:

- Normal Traffic
- SYN Flood
- UDP Flood
- HTTP Flood
- DNS Amplification

### 3.5 Threat Mitigation Interface

The application provides mitigation demonstration controls:

- Automated mitigation workflow
- IP blocking
- IP whitelisting
- Blocked IP monitoring
- Attack statistics
- Mitigation status tracking

**Note:** The current implementation demonstrates mitigation through application-level simulation and IP blocklist management. It is not a production network firewall or an actual network-level DDoS protection service.

### 3.6 Model Performance Evaluation

The system evaluates Machine Learning algorithms using:

- Accuracy
- Precision
- Recall
- F1-Score
- Confusion Matrix

### 3.7 Authentication Gateway

The application includes an operator login interface to restrict dashboard access.

Current demonstration credentials:

| Field | Value |
|---|---|
| Username | admin |
| Password | admin |

The default credentials are intended for demonstration purposes only. Secure authentication and password management should be implemented before production deployment.

---

## 4. System Architecture

The application follows a modular architecture:

```text
                 NETWORK TRAFFIC DATA
                          |
                          v
                 DATA PREPROCESSING
                          |
                          v
                  FEATURE EXTRACTION
                          |
                          v
               MACHINE LEARNING ENGINE
                          |
             +------------+------------+
             |            |            |
             v            v            v
          Random       Decision     Logistic
          Forest        Tree       Regression
             |            |            |
             +------------+------------+
                          |
                          v
                   SVM CLASSIFIER
                          |
                          v
                 THREAT CLASSIFICATION
                          |
               +----------+----------+
               |                     |
               v                     v
         NORMAL TRAFFIC         DDOS DETECTED
                                     |
                                     v
                              THREAT MONITOR
                                     |
                                     v
                             MITIGATION DEMO
                                     |
                                     v
                             SECURITY DASHBOARD
```

---

## 5. Technology Stack

| Category | Technologies |
|---|---|
| Programming Language | Python |
| Machine Learning | Scikit-learn |
| Data Processing | Pandas, NumPy |
| Backend Framework | Flask |
| Dashboard Framework | Streamlit |
| Data Visualization | Matplotlib |
| Model Serialization | Joblib |
| Frontend | HTML, CSS, JavaScript |
| Version Control | Git and GitHub |

---

## 6. Project Structure

```text
DDoS-Attack-Detection/
│
├── app.py
├── streamlit_app.py
├── models.py
├── requirements.txt
├── Procfile
├── runtime.txt
├── SETUP.md
├── README.md
├── LICENSE
│
├── data/
│   └── sample_ddos.csv
│
├── static/
│
├── templates/
│   ├── login.html
│   ├── index.html
│   └── dashboard.html
│
├── utils/
│   └── features.py
│
├── ddos_model.pkl
├── ddos_model_dt.pkl
├── ddos_model_lr.pkl
├── ddos_model_rf.pkl
└── ddos_model_svm.pkl
```

---

## 7. Installation and Setup

### Prerequisites

Ensure that the following tools are installed:

- Python 3.12 or compatible version
- pip
- Git
- Visual Studio Code or another code editor

### Step 1: Clone the Repository

```bash
git clone https://github.com/Khangulamgousamjat/DDOS-attack.git
```

### Step 2: Navigate to the Project Directory

```bash
cd DDOS-attack
```

### Step 3: Create a Virtual Environment

```bash
python -m venv venv
```

### Step 4: Activate the Virtual Environment

**Windows:**

```bash
venv\Scripts\activate
```

**Linux / macOS:**

```bash
source venv/bin/activate
```

### Step 5: Install Dependencies

```bash
pip install -r requirements.txt
```

---

## 8. Running the Application

The project provides two application interfaces.

### Option 1: Flask Application

Run the Flask application:

```bash
python app.py
```

Open the following address in your browser:

```text
http://localhost:5000
```

### Option 2: Streamlit Security Dashboard

Run the Streamlit application:

```bash
streamlit run streamlit_app.py
```

The application will provide a local URL, usually:

```text
http://localhost:8501
```

---

## 9. Machine Learning Algorithms

| Algorithm | Purpose |
|---|---|
| Random Forest | Ensemble-based traffic classification |
| Decision Tree | Rule-based classification |
| Logistic Regression | Statistical classification |
| Support Vector Machine | Classification using decision boundaries |

The application supports model training, loading saved models, switching the active classifier, and comparing evaluation metrics.

---

## 10. Security Considerations

This project is designed primarily for academic, educational, and demonstration purposes.

Before production deployment, consider implementing:

- Secure authentication and password hashing
- Environment-based secret management
- HTTPS encryption
- Input validation
- Rate limiting
- Secure session management
- Proper authorization
- Production-grade firewall integration
- Security logging and monitoring

Development credentials and sensitive configuration values should never be exposed in a public deployment.

---

## 11. Potential Applications

- Cybersecurity education
- Network intrusion detection research
- Machine Learning experimentation
- Security monitoring demonstrations
- DDoS attack classification research
- Network security awareness

---

## 12. Future Enhancements

- Live network packet capture and analysis
- Integration with production firewall systems
- Advanced anomaly detection
- Deep Learning-based attack classification
- Threat intelligence integration
- Automated security notifications
- Historical attack analytics
- Enhanced authentication and access control
- Distributed network monitoring

---

## 13. Disclaimer

This project is developed for educational, academic, and authorized cybersecurity research purposes.

The included attack scenarios are simulation-based. The current mitigation functionality demonstrates application-level blocking workflows and does not provide guaranteed protection against real-world DDoS attacks.

Use this application only in environments where you have appropriate authorization.

---

## 14. Developer Information

**Developer:** Khan Gulamous Amjat

**GitHub:** [Khangulamgousamjat](https://github.com/Khangulamgousamjat)

**Project Repository:** [DDoS Attack Detection and Prevention](https://github.com/Khangulamgousamjat/DDOS-attack)

---

**DDoS Attack Detection and Prevention System**

Developed using Python, Machine Learning, and Cybersecurity Technologies.
