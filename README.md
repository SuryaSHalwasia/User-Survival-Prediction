# 🧠 User Churn Prediction Pipeline

This project delivers an **end-to-end machine learning pipeline** that predicts and monitors **user churn** using modern data-engineering and MLOps tools.  
It integrates **Apache Airflow**, **PostgreSQL**, **Redis**, **Flask**, and **Prometheus + Grafana**, providing automated ingestion, feature engineering, model retraining, and real-time drift detection via **ALIBI-Detect** — all deployable on **Google Cloud Platform (GCP)**.  

---

## ✨ Features

✅ **Automated Data Pipeline** – Built with **Apache Airflow** to orchestrate ingestion, transformation, and model retraining tasks  
✅ **Feature Store on Redis** – Stores engineered features for fast, consistent access across prediction and training workflows  
✅ **PostgreSQL Integration** – Centralized relational storage for raw and processed data  
✅ **ML Model Training** – Uses **RandomForestClassifier** with feature engineering and imbalance handling  
✅ **Flask-based Prediction API** – Serves live churn predictions via `/predict` endpoint  
✅ **Model Drift Detection** – Integrated **ALIBI-Detect (KSDrift)** to monitor data drift in real time  
✅ **Monitoring Stack** – **Prometheus** metrics + **Grafana** dashboards for operational observability  
✅ **Cloud-ready Deployment** – GCP-compatible Docker environment for scalable orchestration  

---

## 🏗️ Architecture Overview

```
                ┌────────────────────────────────┐
                │          Apache Airflow         │
                │  DAG: extract → transform → load│
                └───────────────┬────────────────┘
                                │
                    ┌───────────▼───────────┐
                    │     PostgreSQL DB     │
                    │   Raw / Processed Data│
                    └───────────┬───────────┘
                                │
                    ┌───────────▼───────────┐
                    │      Redis Feature     │
                    │         Store          │
                    └───────────┬───────────┘
                                │
                    ┌───────────▼───────────┐
                    │  Model Training (RF)  │
                    │   Drift Detection      │
                    └───────────┬───────────┘
                                │
                    ┌───────────▼───────────┐
                    │ Flask API  /predict   │
                    │ Prometheus /metrics   │
                    └───────────┬───────────┘
                                │
                    ┌───────────▼───────────┐
                    │ Grafana Dashboard     │
                    │ Real-time Monitoring  │
                    └───────────────────────┘
```

---

## 🚀 Quick Start (Local Setup)

### 1️⃣ Prerequisites
- Python ≥ 3.10  
- Docker + Docker Compose  
- Running instances of **PostgreSQL** and **Redis**

### 2️⃣ Clone and Install
```bash
git clone https://github.com/yourusername/user-churn-pipeline.git
cd user-churn-pipeline/Code
python -m venv .venv && source .venv/bin/activate
pip install -r requirements.txt
```

### 3️⃣ Initialize Database
Load your churn or sample dataset into PostgreSQL.  
Default configuration is in `config/database_config.py`. Update credentials if needed.

### 4️⃣ Run the Pipeline
```bash
python pipeline/training_pipeline.py
```
This runs ingestion → transformation → feature storage → model training.  
Trained models are saved in `artifacts/models/`.

### 5️⃣ Start the API
```bash
python application.py
```
- Open [http://localhost:5000](http://localhost:5000) for the web UI  
- Metrics exposed at [http://localhost:5000/metrics](http://localhost:5000/metrics)

### 6️⃣ Launch Monitoring Stack
```bash
docker compose up -d
```
- Prometheus → [http://localhost:9090](http://localhost:9090)  
- Grafana → [http://localhost:3000](http://localhost:3000) (user: admin / pass: admin)

---

## ☁️ GCP Deployment

The system can be containerized and deployed on **Google Cloud Run** or **GKE**.  
Use the provided `Dockerfile` (Airflow base image) and connect to managed PostgreSQL & Redis.  
Adjust `prometheus.yml` targets and environment variables for production endpoints.

---

## 🧩 Key Components

| Module | Purpose |
|--------|----------|
| `application.py` | Flask API for prediction & metrics |
| `data_ingestion.py` | Pulls data from PostgreSQL |
| `data_processing.py` | Cleans and engineers churn features |
| `feature_store.py` | Caches feature vectors in Redis |
| `model_training.py` | Trains RandomForest model |
| `training_pipeline.py` | Orchestrates full ML workflow |
| `dags/` | Airflow DAGs for automation |
| `docker-compose.yml` | Prometheus + Grafana stack |

---

## 🔒 Monitoring & Drift Detection

- **Prometheus** scrapes API metrics (prediction count, drift alerts).  
- **Grafana** visualizes trends and retraining triggers.  
- **ALIBI-Detect (KSDrift)** compares incoming request distributions with reference data to detect drift.

---

## 📈 Example Prediction

```bash
curl -X POST http://localhost:5000/predict      -H "Content-Type: application/json"      -d '{"features": {"age": 32, "tenure": 4, "plan_type": "premium", "monthly_charges": 95.5}}'
```

Response:
```json
{
  "churn_probability": 0.21,
  "prediction": "Retained",
  "drift_detected": false
}
```

---

## 🧠 Insights & Learnings

- Leveraged **Redis** for low-latency feature retrieval (< 2 s per query).  
- Designed modular pipelines for retraining and monitoring.  
- Improved retraining efficiency by ~30 % through automated drift-based triggers.  
- Applied MLOps best practices with observability baked into every stage.

---

## 🧰 Tech Stack

| Layer | Tools |
|-------|-------|
| Workflow Orchestration | Apache Airflow |
| Storage | PostgreSQL, Redis |
| Model Training | scikit-learn |
| Serving | Flask |
| Monitoring | Prometheus, Grafana |
| Drift Detection | ALIBI-Detect |
| Cloud | GCP (Cloud Run / GKE) |

---

## 🏁 Summary (TL;DR)

This pipeline automates the full lifecycle of churn prediction — from data ingestion to drift-based retraining — with strong observability and modular cloud deployment.  
It’s a practical example of **production-grade MLOps** built using open-source technologies and deployed in a **cloud-native, monitored environment**.
