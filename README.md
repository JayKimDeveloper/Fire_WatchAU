# FireWatch AU

**Real-time wildfire risk intelligence platform using satellite hotspots, weather data, Kafka streaming, machine learning, and Kubernetes.**

FireWatch AU is a portfolio project designed to simulate a production-style distributed system for wildfire monitoring in Australia. The system ingests satellite hotspot data and weather observations, enriches them into machine-learning-ready features, classifies wildfire risk, and exposes the results through APIs and dashboards.

> Project status: Planning completed. Implementation not started yet.

---

## 1. Project Overview

Australia is highly exposed to bushfire risk, and early detection depends on combining multiple data sources such as satellite thermal anomalies, weather conditions, wind patterns, vegetation, and historical fire behaviour.

This project explores how a modern backend and cloud-native architecture can be used to process wildfire-related data in near real time.

The goal is not to build an official emergency system, but to create a realistic engineering project that demonstrates:

- Event-driven backend architecture
- Real-time data ingestion and processing
- Data fusion from multiple external sources
- Machine learning model training and inference
- Kubernetes-based deployment
- Helm-based packaging
- Observability with metrics, logs, and dashboards
- Production-oriented documentation and engineering decisions

---

## 2. One-line Description

FireWatch AU combines NASA FIRMS satellite hotspot data and Australian weather data to classify wildfire risk using machine learning, then serves the results through a Kubernetes-based distributed system.

---

## 3. Key Objectives

The main objectives of this project are:

- Build an end-to-end real-time data pipeline
- Ingest satellite hotspot data from NASA FIRMS
- Ingest or simulate Australian weather observations
- Use Kafka to decouple ingestion, enrichment, classification, and API services
- Store time-series wildfire and weather data in PostgreSQL/TimescaleDB
- Train a baseline model and an XGBoost classifier for wildfire risk prediction
- Serve ML predictions through a FastAPI-based classifier service
- Provide a Spring Boot API for querying wildfire risk results
- Deploy the system locally with Docker Compose
- Prepare Kubernetes and Helm deployment manifests
- Document architecture decisions and trade-offs clearly

---

## 4. Planned System Architecture

```text
External Data Sources
├── NASA FIRMS API
│   └── Satellite hotspot data
│
├── Weather Data Source
│   ├── BOM-compatible weather data
│   └── Mock or sample weather data for local development
│
└── Optional Historical Fire Dataset
    └── Used for model training and evaluation

                 ↓

Kafka Event Pipeline
├── hotspots.raw
├── weather.raw
├── hotspots.enriched
├── hotspots.classified
└── risk.alerts

                 ↓

Core Services
├── ingestion-nasa
│   └── Collects hotspot data from NASA FIRMS
│
├── ingestion-weather
│   └── Collects or simulates weather observations
│
├── data-enricher
│   └── Combines hotspot data with nearest weather observations
│
├── ml-classifier
│   └── Runs wildfire risk prediction using trained ML models
│
├── risk-analyzer
│   └── Applies final risk scoring and alert generation logic
│
└── api-server
    └── Provides REST APIs for querying hotspots, alerts, and risk summaries

                 ↓

Data and Observability
├── PostgreSQL / TimescaleDB
├── Redis
├── MLflow
├── Prometheus
├── Grafana
└── Loki
```

---

## 5. Planned Data Flow

```text
1. Data Ingestion
   NASA FIRMS API and weather data sources are polled periodically.

2. Raw Event Publishing
   Raw hotspot and weather events are published to Kafka topics.

3. Data Enrichment
   Hotspots are enriched with weather, time, geographic, and environmental features.

4. Machine Learning Classification
   The ML classifier predicts wildfire probability and risk category.

5. Risk Analysis
   Rule-based logic and ML results are combined to produce final risk alerts.

6. Storage
   Processed data is stored in PostgreSQL/TimescaleDB for querying and analysis.

7. API Access
   Spring Boot APIs expose recent hotspots, regional risk summaries, and alert data.

8. Monitoring
   Prometheus and Grafana track system health, Kafka lag, API latency, and ML inference metrics.
```

---

## 6. Main Features

### Planned MVP Features

- NASA FIRMS hotspot ingestion
- Weather data ingestion or mock weather generator
- Kafka-based event pipeline
- Data enrichment service
- PostgreSQL/TimescaleDB storage
- Basic rule-based risk scoring
- Random Forest baseline model
- XGBoost wildfire risk classifier
- FastAPI ML inference service
- Spring Boot REST API server
- Docker Compose local development environment
- Basic README and architecture documentation

### Planned Advanced Features

- Kubernetes manifests
- Helm chart for local/dev/prod deployment
- Redis caching layer
- Prometheus metrics
- Grafana dashboards
- k6 load testing
- MLflow experiment tracking
- Model retraining CronJob
- Basic model drift monitoring

### Possible Future Features

- Interactive wildfire risk map
- SHAP-based model explanation
- Historical incident replay
- Alert notification system
- A/B testing for ML models
- Shadow deployment for new models
- Automated model rollback

---

## 7. Technology Stack

| Area | Planned Technology |
|---|---|
| Backend API | Java, Spring Boot |
| ML Service | Python, FastAPI |
| Machine Learning | Random Forest, XGBoost, scikit-learn |
| Experiment Tracking | MLflow |
| Messaging | Apache Kafka |
| Database | PostgreSQL, TimescaleDB |
| Cache | Redis |
| Containerisation | Docker, Docker Compose |
| Orchestration | Kubernetes |
| Packaging | Helm |
| Monitoring | Prometheus, Grafana |
| Logging | Loki |
| Load Testing | k6 |
| CI/CD | GitHub Actions |

---

## 8. Machine Learning Plan

The machine learning component will focus on tabular wildfire risk classification rather than image analysis.

### Planned Input Features

Satellite hotspot features:

- Brightness temperature
- Fire Radiative Power, also known as FRP
- Confidence score
- Scan and track size
- Day or night indicator

Time-based features:

- Hour of day
- Day of year
- Season

Weather features:

- Temperature
- Humidity
- Wind speed
- Wind direction
- Fire weather index or simplified fire weather score

Geographic and environmental features:

- Latitude and longitude
- Elevation
- Region or state
- Vegetation type, if available

### Planned Models

The modelling process will start simple and become progressively more advanced:

```text
Rule-based baseline
        ↓
Random Forest baseline
        ↓
XGBoost classifier
        ↓
Model evaluation and comparison
```

### Evaluation Metrics

The model will be evaluated using:

- Precision
- Recall
- F1-score
- ROC-AUC
- Confusion matrix

For wildfire-related classification, recall is especially important because missing a real high-risk event is more serious than producing a small number of false positives.

---

## 9. API Design Draft

The API design may change during implementation.

### Hotspot APIs

```http
GET /api/v1/hotspots
GET /api/v1/hotspots/{id}
GET /api/v1/hotspots?state=VIC&risk=HIGH
```

### Risk Summary APIs

```http
GET /api/v1/regions/{state}/risk-summary
GET /api/v1/risk/summary?period=24h
```

### Alert APIs

```http
GET /api/v1/alerts/recent
GET /api/v1/alerts?risk=EXTREME
```

### System Metrics APIs

```http
GET /api/v1/metrics/pipeline
GET /api/v1/metrics/model
```

### Example Response

```json
{
  "state": "VIC",
  "period": "last_24h",
  "totalHotspots": 1240,
  "highRiskHotspots": 82,
  "extremeRiskHotspots": 12,
  "averageTemperature": 34.2,
  "averageHumidity": 21.5,
  "topRiskRegions": [
    "Mallee",
    "Gippsland",
    "Wimmera"
  ]
}
```

---

## 10. Repository Structure

```text
firewatch-au/
├── README.md
│
├── .github/
│   └── workflows/
│       ├── test.yml
│       ├── build-images.yml
│       └── helm-lint.yml
│
├── docs/
│   ├── architecture.md
│   ├── ml-models.md
│   ├── kubernetes.md
│   ├── helm-chart.md
│   ├── benchmarks.md
│   ├── api.md
│   └── adr/
│       ├── 001-why-kafka.md
│       ├── 002-partitioning-strategy.md
│       ├── 003-database-choice.md
│       └── 004-ml-model-selection.md
│
├── services/
│   ├── ingestion-nasa/
│   ├── ingestion-weather/
│   ├── data-enricher/
│   ├── ml-classifier/
│   ├── risk-analyzer/
│   └── api-server/
│
├── ml/
│   ├── notebooks/
│   │   ├── 01-eda.ipynb
│   │   ├── 02-feature-engineering.ipynb
│   │   └── 03-model-comparison.ipynb
│   ├── training/
│   ├── evaluation/
│   └── data/
│
├── helm/
│   └── firewatch/
│       ├── Chart.yaml
│       ├── values.yaml
│       ├── values-local.yaml
│       ├── values-dev.yaml
│       └── values-prod.yaml
│
├── k8s/
│   ├── namespaces/
│   ├── services/
│   └── monitoring/
│
├── docker/
│   └── docker-compose.yml
│
├── tests/
│   ├── unit/
│   ├── integration/
│   ├── e2e/
│   └── load/
│
└── scripts/
    ├── setup-local.sh
    ├── create-topics.sh
    ├── deploy-helm.sh
    └── run-benchmarks.sh
```

---

## 11. Local Development Plan

The project will first support local development with Docker Compose.

Planned local services:

- Kafka
- Zookeeper or KRaft-based Kafka mode
- PostgreSQL/TimescaleDB
- Redis
- MLflow
- Spring Boot API server
- FastAPI ML classifier
- Ingestion workers

Expected command:

```bash
docker compose -f docker/docker-compose.yml up -d
```

Kafka topics will be created with:

```bash
./scripts/create-topics.sh
```

The API server will be available at:

```text
http://localhost:8080
```

The ML classifier will be available at:

```text
http://localhost:8000
```

Grafana will be available at:

```text
http://localhost:3000
```

---

## 12. Kubernetes and Helm Plan

After the MVP is working locally, the system will be migrated to Kubernetes.

The Kubernetes deployment will include:

- Namespaces for service grouping
- Deployments for stateless services
- StatefulSets for Kafka and PostgreSQL
- ConfigMaps for environment-specific configuration
- Secrets for API keys and credentials
- Services for internal networking
- Ingress for external API access
- Horizontal Pod Autoscaler for selected services
- Resource requests and limits
- Liveness and readiness probes

Helm will be used to package the system into reusable deployment templates.

Planned Helm environments:

```text
values-local.yaml
values-dev.yaml
values-prod.yaml
```

Example Helm command:

```bash
helm upgrade --install firewatch ./helm/firewatch \
  -f ./helm/firewatch/values-local.yaml \
  --namespace firewatch \
  --create-namespace
```

---

## 13. Observability Plan

The project will include observability from both system and business perspectives.

### System Metrics

- API latency
- API error rate
- Kafka consumer lag
- Kafka topic throughput
- Database query latency
- Redis cache hit ratio
- Pod CPU and memory usage

### ML Metrics

- Model inference latency
- Prediction count
- Risk level distribution
- Model version
- Feature drift indicators
- Classification result distribution

### Business Metrics

- Number of hotspots processed
- Number of high-risk hotspots
- Number of extreme-risk alerts
- Average risk score by region
- Hotspots by state or territory

---

## 14. Engineering Decisions to Document

The project will include Architecture Decision Records, also known as ADRs.

Planned ADRs:

- Why Kafka was selected for event streaming
- Why PostgreSQL/TimescaleDB was selected for time-series storage
- Why XGBoost was selected for tabular wildfire risk classification
- Why FastAPI was selected for model serving
- Why Spring Boot was selected for backend APIs
- Why Kubernetes and Helm were used for deployment
- Why the MVP uses a simplified weather ingestion strategy
- Why image-based wildfire detection is excluded from the first version

---

## 15. Implementation Roadmap

### Phase 1: Foundation

- Create repository structure
- Prepare Docker Compose infrastructure
- Create Kafka topics
- Build initial NASA ingestion worker
- Store raw hotspot data

### Phase 2: Data Pipeline

- Add weather ingestion or mock weather generator
- Build data enrichment service
- Store enriched hotspot data
- Add Redis cache for recent weather data

### Phase 3: Machine Learning

- Prepare historical dataset
- Build rule-based baseline
- Train Random Forest baseline
- Train XGBoost classifier
- Track experiments with MLflow
- Build FastAPI classifier service

### Phase 4: API and Dashboard

- Build Spring Boot API server
- Add hotspot query APIs
- Add risk summary APIs
- Add alert APIs
- Optionally build a simple dashboard or map view

### Phase 5: Kubernetes and Helm

- Write Kubernetes manifests
- Add resource limits and probes
- Build Helm chart
- Add environment-specific values files
- Test local Kubernetes deployment

### Phase 6: Observability and Performance

- Add Prometheus metrics
- Build Grafana dashboards
- Add structured logging
- Run k6 load tests
- Document benchmark results

### Phase 7: Final Documentation

- Complete README
- Add architecture documentation
- Add ML documentation
- Add Kubernetes and Helm guides
- Add benchmark report
- Add interview notes and lessons learned

---

## 16. Success Criteria

The project will be considered successful if it demonstrates:

- A working end-to-end data pipeline
- Kafka-based asynchronous processing
- Meaningful data enrichment from multiple sources
- A trained and evaluated ML model
- Real-time or near-real-time ML inference
- Queryable wildfire risk results through REST APIs
- Clear system architecture documentation
- Local reproducibility with Docker Compose
- Kubernetes and Helm deployment readiness
- Observable system metrics and performance results

---

## 17. Portfolio Value

This project is designed to demonstrate skills relevant to roles such as:

- Backend Developer
- Java Developer
- Software Engineer
- Platform Engineer
- Cloud Engineer
- DevOps Engineer
- Data Engineer
- Machine Learning Engineer, entry-level or backend-focused

The project connects several important engineering areas:

```text
Backend Engineering
        +
Event-driven Architecture
        +
Machine Learning Operations
        +
Cloud-native Deployment
        +
Australian Public Safety Domain
```

---

## 18. Disclaimer

This project is for educational and portfolio purposes only. It is not an official wildfire detection, emergency response, or public safety system. Predictions and alerts generated by this project should not be used for real-world emergency decision-making.

---

## 19. Current Status

```text
Planning: Completed
Repository setup: Not started
Implementation: Not started
MVP: Not started
Kubernetes deployment: Planned
Documentation: In progress
```

---

## 20. Author

**YoungHyun Kim**

Master of Information Technology student based in Melbourne, Australia, with software engineering experience across backend development, mobile development, cloud systems, and applied machine learning.

