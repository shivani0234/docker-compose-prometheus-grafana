# 📊 Prometheus + Grafana Monitoring Stack (Docker Compose)

This project demonstrates how to build a **local monitoring and observability stack** using **Prometheus** and **Grafana** with Docker Compose.

It collects metrics from a FastAPI application and visualizes them in Grafana dashboards.

---

## 🚀 Tech Stack

* Prometheus – Metrics collection and monitoring
* Grafana – Data visualization and dashboards
* Docker Compose – Container orchestration
* FastAPI – Sample Python application generating metrics

---

## 📂 Project Structure

```
docker-compose-prometheus-grafana
│
├── docker-compose.yml
├── prometheus
│   └── prometheus.yml
├── grafana
│   └── provisioning
└── README.md
```

---

## 🏗 Architecture

<img width="1536" height="1024" alt="Docker Compose with Prometheus and Grafana" src="https://github.com/user-attachments/assets/5fca044e-7946-4d81-a125-434a43afbf46" />


```
FastAPI Application
        │
        ▼
Prometheus (Metrics Scraping)
        │
        ▼
Grafana (Dashboard Visualization)
```

---

## ⚙️ Setup & Run

###  Start the monitoring stack

```bash
docker compose up -d
```

###  Verify running containers

```bash
docker ps
```

---

## 🌐 Access Services

| Service     | URL                   |
| ----------- | --------------------- |
| Prometheus  | http://localhost:9090 |
| Grafana     | http://localhost:3000 |
| FastAPI App | http://localhost:8000 |

Grafana login:

```
username: admin
password: admin
```

---

## 📈 Example Metrics

Prometheus collects metrics such as:

* HTTP request rate
* API response time
* CPU usage
* Memory usage

These metrics are visualized using Grafana dashboards.

---

## 📊 Grafana Dashboard

The dashboard displays:

* Request Rate
* Average Response Time
* CPU Usage
* Memory Usage

---

## 🔍 Prometheus Targets

Check targets:

```
http://localhost:9090/targets
```

You should see:

```
fastapi-app  UP
```

---

## 📚 Learning Outcomes

This project helps understand:

* Monitoring architecture
* Prometheus metrics scraping
* Grafana dashboard visualization
* Docker-based observability stack

---

## 🛠 Future Improvements

* Add Alertmanager for alerting
* Add Node Exporter for system metrics
* Add cAdvisor for container monitoring
* Deploy the stack on Kubernetes

---

## 👩‍💻 Author

Shivani Kumari

GitHub: https://github.com/shivani0234

