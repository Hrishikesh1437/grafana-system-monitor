# 🖥️ System Performance Monitoring Dashboard (Grafana + Prometheus)

This project sets up a **Grafana Dashboard** powered by **Prometheus** and **Node Exporter** using **Docker Compose**.  
It provides real-time visualization of **CPU usage**, **memory**, **disk**, and **network statistics** for your system.

---

## 🚀 Features

- Fully containerized monitoring stack  
- **Grafana dashboard** accessible at:  
  [`http://localhost:3000/d/adxhq5j/system_dashboard`](http://localhost:3000/d/adxhq5j/system_dashboard?orgId=1&from=now-15m&to=now&timezone=browser)  
- Metrics collected by **Node Exporter**  
- **Prometheus** scrapes and stores time-series metrics  
- **Grafana** visualizes system performance in real time  

---

## 🧱 Tech Stack

- **Grafana** – Dashboard visualization  
- **Prometheus** – Metrics storage and query engine  
- **Node Exporter** – System metrics exporter  
- **Docker & Docker Compose**

---

## ⚙️ Project Structure

grafana-system-monitor/
│
├── docker-compose.yml # Docker setup for Grafana, Prometheus, Node Exporter
├── prometheus.yml # Prometheus configuration file
├── README.md # Project documentation
└── data/ # (optional) Grafana & Prometheus persistent data volumes

yaml
Copy code

---

## 🐳 Setup Instructions

### 1️⃣ Prerequisites

Ensure you have installed:
- [Docker](https://www.docker.com/get-started)
- [Docker Compose](https://docs.docker.com/compose/install/)

---

### 2️⃣ Clone the Repository

```bash
git clone <your-repo-url>
cd grafana-system-monitor
3️⃣ Start the Stack
Run:

bash
Copy code
docker compose up -d
This will start:

Grafana → http://localhost:3000

Prometheus → http://localhost:9090

Node Exporter → http://localhost:9100

4️⃣ Access the Dashboard
Open Grafana in your browser:

arduino
Copy code
http://localhost:3000
Default login:

Username: admin

Password: admin (you’ll be prompted to change it on first login)

Then open your custom dashboard at:
👉 http://localhost:3000/d/adxhq5j/system_dashboard

5️⃣ Stop the Containers
To stop all running containers:

bash
Copy code
docker compose down
To remove all data volumes (for a clean reset):

bash
Copy code
docker compose down -v
📊 Default Metrics Visualized
Metric	Description
🧠 CPU Usage	Tracks CPU utilization percentage
💾 Memory Usage	Monitors system memory (used/free)
🗃️ Disk I/O	Shows read/write rates
🌐 Network Traffic	Monitors transmitted & received data

🧰 Troubleshooting
Error: Prometheus connection refused
👉 Make sure Prometheus is running on port 9090 and accessible:

bash
Copy code
docker ps
Grafana dashboards not showing data
👉 Check prometheus.yml scrape configs and verify Node Exporter metrics at:

bash
Copy code
http://localhost:9100/metrics
📄 License
This project is open-source and available under the MIT License.

👨‍💻 Author
Hrishikesh
Built for learning and monitoring real-time system metrics using Grafana, Prometheus, and Node Exporter.