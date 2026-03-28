🚀 AI-Based Spacecraft Health Monitoring & Anomaly Detection System

📌 Overview

This project presents a real-time spacecraft health monitoring system powered by Artificial Intelligence.
It analyzes telemetry data from spacecraft sensors to detect anomalies, assess risk levels, and provide intelligent decision support through an interactive dashboard.

The system simulates a mission control environment, enabling engineers to monitor spacecraft conditions and respond to critical situations effectively.

---

🎯 Objectives

- Detect anomalies in spacecraft telemetry data in real time
- Classify system risk levels (LOW / MEDIUM / HIGH)
- Provide AI-driven decision support for critical situations
- Visualize system health using an interactive dashboard

---

⚙️ Features

- 📡 Real-time telemetry data simulation
- 🧠 AI-based anomaly detection using Isolation Forest
- 🚨 Risk classification (Normal, Warning, Critical)
- 📊 Interactive data visualization using Plotly
- 🖥️ Streamlit dashboard (Mission Control UI)
- 🎯 AI Decision Panel with recommended actions

---

🧠 Methodology

- Data preprocessing and cleaning of telemetry data
- Application of Isolation Forest (Unsupervised Learning)
- Detection of anomalies based on abnormal data patterns
- Risk level assignment based on anomaly intensity
- Decision engine generates system actions

---

🛠️ Tech Stack

- Python
- Streamlit
- Plotly
- Pandas
- NumPy
- Scikit-learn

---

Project Structure
space_ai_system/
│
├── dashboard/              # Streamlit UI components
├── data/                   # Raw / processed telemetry data
├── models/                 # ML models (Isolation Forest, etc.)
├── utils/                  # Helper functions
│
├── final_output.csv        # Final processed dataset
├── main.py                 # Main execution file
│
├── docs/                   # Documentation / report files
├── test/                   # Testing files
├── backup/                 # Backup files
│
└── dashboard.py            # Main Streamlit dashboard

---

▶️ How to Run the Project

1. Install dependencies:
   pip install -r requirements.txt

2. Run the dashboard:
   streamlit run dashboard.py

3. Open in browser:
   http://localhost:8501

---

📊 Output & Results

- Successfully detected anomalies in spacecraft telemetry data
- Identified 22 anomalies from ~1000 data points
- Real-time visualization of sensor data
- AI-generated risk levels and decisions
- Dynamic dashboard updates with anomaly highlights

---

🖥️ Dashboard Highlights

- Live sensor graphs (Temperature, Voltage, Pressure)
- Anomalies highlighted in red
- System status indicator (Normal / Warning / Critical)
- Remaining Useful Life (RUL) prediction
- AI Decision Panel for action recommendations

---

🔮 Future Enhancements

- Integration with real satellite telemetry data
- Implementation of Deep Learning models (LSTM, Autoencoders)
- Reinforcement Learning for autonomous decision-making
- Cloud deployment for live monitoring
- Alert system (Email/SMS notifications)

---

🙌 Acknowledgment

This project was developed as part of an academic initiative to explore the application of AI in space systems and real-time monitoring.

---

⭐ Conclusion

This system demonstrates how AI can be effectively used for real-time anomaly detection and intelligent decision support in spacecraft systems, contributing towards safer and more autonomous space missions.
