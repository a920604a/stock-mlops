

# Predicción de Precios de Acciones con MLOps


[繁體中文版](./readme_zh.md)
## 🎯 Proyecto del Curso

### Objetivo

El objetivo de este proyecto es aplicar todo lo aprendido en el curso para construir un sistema de aprendizaje automático de extremo a extremo con un flujo de trabajo MLOps completo.

---

## 📍 Enunciado del Problema

Este proyecto tiene como objetivo construir un sistema de predicción de precios de acciones sostenible y mantenible, implementando el ciclo de vida completo de MLOps, que incluye recopilación de datos, ingeniería de características, entrenamiento de modelos, seguimiento de experimentos, inferencia en tiempo real, despliegue y monitoreo.

Los usuarios pueden consultar precios de acciones predichos y gráficos de tendencias históricas a través de una interfaz web. Los desarrolladores pueden volver a entrenar modelos periódicamente, seguir experimentos, monitorear el rendimiento y la deriva de datos, y activar el reentrenamiento automático.

---

## 🧰 Tecnologías Utilizadas

| Categoría                   | Herramientas y Marcos de Trabajo                                                |
| -------------------------- | ----------------------------------------------------------------- |
| **Nube / Infraestructura**          | Docker Compose (ampliable a EC2), MinIO, PostgreSQL, ClickHouse |
| **Pipeline de ML**            | FastAPI, Scikit-learn, Pandas, MLflow                             |
| **Orquestación de Flujos** | Prefect 2                                                         |
| **Monitoreo**             | Evidently + Prometheus + Grafana                                  |
| **CI/CD**                  | GitHub Actions                                                    |
| **Pruebas**                | pytest (pruebas unitarias e de integración)                                 |
| **Formato / Hooks**     | black, pre-commit, flake8                                         |
| **IaC**                    | Docker Compose + Volume + Network (ampliable a Terraform)       |

---

## 🏗️ Estructura del Proyecto

```
.
├── backend/                  # Backend con API, lógica de ML, flujos de trabajo
│   ├── api/                  # Rutas de FastAPI (entrenar, predecir)
│   ├── src/                  # Ingeniería de características, entrenamiento/inferencia del modelo
│   ├── monitor/              # Lógica de monitoreo usando Evidently
│   ├── tasks/                # Tareas asíncronas de Celery
│   ├── workflows/            # Flujos ETL y de entrenamiento de Prefect
│   └── tests/                # Pruebas unitarias y de integración
├── frontend/                 # Frontend (Vite + React)
├── data/, db/, pgdata/       # Carpetas de inicialización de datos y BD
├── monitor/                  # Configuraciones de Prometheus y Grafana
├── Dockerfile.*, docker-compose.yml
├── Makefile, setup.md, implementation_log.md
├── .github/                  # Configuración de GitHub Actions
│   └── workflows/            # Flujo de trabajo CI/CD de GitHub Actions
├── .pre-commit-config.yaml   # Configuración de Pre-commit
├── README.md
```

---

## 🔁 Ciclo de Vida del Modelo

1. Los pipelines de ETL y entrenamiento se activan regularmente a través de Prefect
2. Los resultados del entrenamiento se registran en MLflow y se registran como modelos con versión
3. FastAPI sirve las APIs `/predict` y `/train` (con soporte de Celery)
4. Evidently exporta métricas de deriva del modelo a Prometheus
5. Los paneles de Grafana visualizan la precisión de predicción, métricas de deriva y métricas del sistema

---

## 🖥️ Arquitectura del Sistema (Mermaid)

```mermaid
graph TD
  %% ------------------- User / Frontend -------------------
  U[User Browser] -->|HTTP/WS Requests| NG[Nginx<br>Static + Reverse Proxy]

  subgraph Nginx_Proxy["Nginx Proxy"]
    NG -->|/api/predict| UP1
    NG -->|/api/train| UP2
    NG -->|/api/| UP3
    NG -->|/ws| W
    NG -->|Static files<br>/index.html, /js, /css...| Static[React Build]
  end

  %% ------------------- Upstream Pools -------------------
  subgraph Upstream_Pools["Upstream Pools"]
    direction TB
    UP1["backend_predict<br>70% to backend1<br>30% to backend2"]
    UP2["backend_train<br>30% to backend1<br>70% to backend2"]
    UP3["backend_api<br>1:1 to backend1, backend2"]
  end

  %% ------------------- Backend Containers -------------------
  subgraph Backend_API["Backend API multiple containers"]
    B1[backend1:8000]
    B2[backend2:8000]
  end

  UP1 --> B1
  UP1 --> B2
  UP2 --> B1
  UP2 --> B2
  UP3 --> B1
  UP3 --> B2

  %% ------------------- Data / ETL -------------------
  subgraph Data_ETL["Data and ETL"]
    P[Prefect Workflow<br>backend/src/workflows] -->|ETL processing| D1[(raw_db<br>PostgreSQL)]
    P -->|Cleaned data| D2[(OLAP<br>ClickHouse)]
  end

  B1 -->|Query cleaned data| D2
  B2 -->|Query cleaned data| D2
  B1 -->|Push task| E[Redis]
  B2 -->|Push task| E

  %% ------------------- Model Training -------------------
  subgraph Model_Training["Model Training & MLflow"]
    L[Celery Worker] -->|Read cleaned data| D2
    L -->|Execute training| G[Model training logic]
    G -->|Model version management| H[MLflow Registry]
    G -->|Update model metadata| D3[(mlflow-db<br>PostgreSQL)]
    H -->|Model Artifact| S[(MinIO<br>Model storage)]
    H --> D4[(mlflow internal DB<br>PostgreSQL)]
  end

  %% ------------------- Monitoring -------------------
  subgraph Monitoring["Monitoring & Real-time Push"]
    W[ws_monitor<br>Kafka Consumer + WebSocket]
    Q[metrics_publisher<br>Fetch & send to Kafka every 5s]
    N1[Kafka - prediction topic] -->|Prediction result| W
    N2[Kafka - metrics topic]
    Q --> N2
    N2 -->|Metrics| W
    J[Prometheus]
    J -->|Historical data| K[Grafana Dashboard]
  end

  %% ------------------- Async Queue -------------------
  subgraph Async_Tasks["Async Task Queue"]
    E --> |Execute| L
  end

  %% ------------------- Styles -------------------
  classDef frontend fill:#FFD966,stroke:#333,stroke-width:2px;
  classDef nginx fill:#FFB347,stroke:#333,stroke-width:2px;
  classDef upstream fill:#85C1E9,stroke:#333,stroke-width:2px;
  classDef backend fill:#ABEBC6,stroke:#333,stroke-width:2px;
  classDef db fill:#F9E79F,stroke:#333,stroke-width:2px;
  classDef cache fill:#F5B7B1,stroke:#333,stroke-width:2px;
  classDef mlflow fill:#D7BDE2,stroke:#333,stroke-width:2px;
  classDef monitoring fill:#FAD7A0,stroke:#333,stroke-width:2px;
  classDef prom fill:#D5F5E3,stroke:#333,stroke-width:2px;

  class U frontend
  class NG,Static nginx
  class UP1,UP2,UP3 upstream
  class B1,B2 backend
  class D1,D2,D3,D4,S db
  class E,L,M cache
  class G,H mlflow
  class W,Q,N1,N2 monitoring
  class J,K prom


```

- Diagrama visual de los servicios de Docker Compose
```mermaid
graph TD
  subgraph Users
    A[Browser]
  end

  subgraph Frontend
    B[Vite + React]
  end

  subgraph Backend
    C[FastAPI API]
    D[Model Training / Inference]
    E[Celery Worker]
    F[Prefect Flows]
  end

  subgraph Storage
    G[PostgreSQL as raw_db]
    H[ClickHouse as cleaned data]
    I[MinIO as Model Artifacts]
    J[MLflow as Tracking DB]
  end

  subgraph Monitoring
    K[Prometheus]
    L[Grafana]
    M[Evidently]
  end

  subgraph Messaging
    N[Kafka]
    O[Redis]
  end

  subgraph CI/CD
    P[GitHub Actions]
  end

  A --> B
  B --> C
  C --> D
  D --> E
  E --> G
  E --> H
  D --> J
  D --> I
  F --> G
  F --> H
  M --> K
  K --> L
  D --> N
  M --> N
  E --> O
  P -->|CI/CD| C

```

---

## 📈 Lista de Verificación de Evaluación

### ✅ Definición del Problema

* ✔️ Ámbito bien definido: predicción de acciones + ciclo de vida del modelo

### ☁️ Infraestructura

* ✔️ Configuración de Docker Compose con múltiples servicios
* ✔️ Amigable con IaC (MinIO, volúmenes de DB, Prometheus)

### 🔬 Seguimiento de Experimentos

* ✔️ MLflow para registrar experimentos y versionar modelos
  - [aquí](backend/src/model_training/train.py)

### 📅 Orquestación de Flujos de Trabajo

* ✔️ Prefect 2 para flujos de ETL y entrenamiento
   - [aquí](./backend/workflows/etl_core.py)

### 🚀 Despliegue del Modelo

* ✔️ FastAPI para inferencia del modelo (API contenerizada)

### 📊 Monitoreo

* ✔️ Evidently + Prometheus + Grafana para monitoreo de datos/modelo
    - [docker-compose.monitor.yml](./docker-compose.monitor.yml)
    - [docker-compose.kafka.yml](./docker-compose.kafka.yml)

* [Webhook a Discord](./.github/workflows/cd-deploy.yml)

### 🔁 Reproducibilidad

* ✔️ Makefile + setup.md + requirements + Docker para una configuración consistente
    ```
    make dev-setup
    ```

### 🧪 Mejores Prácticas

* [x] Pruebas unitarias
    - [código de pruebas unitarias de entrenamiento](./backend/tests/test_train.py)
    - [código de pruebas unitarias de predicción](./backend/tests/test_predict.py)
* [x] Pruebas de integración
    - [código de pruebas de API de predicción](backend/integraton-test/test_predict_api.py)
    - [código de pruebas de API de entrenamiento](backend/integraton-test/test_train_api.py)
* [x] Formateo de código (black, flake8)
    - [consultar pre-commit-config.yaml](.pre-commit-config.yaml)
* [x] Automatización con Makefile
    - [consultar Makefile](./Makefile)
* [x] Hooks de Pre-commit
    - [consultar pre-commit-config.yaml](.pre-commit-config.yaml)
* [x] GitHub Actions para CI
    - [consultar .github/workflows/ci-tests.yml](.github/workflows/ci-tests.yml)
    - [consultar .github/workflows/cd-deploy.yml](.github/workflows/cd-deploy.yml)

---

## ⚙️ Guía de Instalación

```bash
# Crear entorno virtual
python -m venv .venv
source .venv/bin/activate
pip install -r backend/requirements.txt

# Iniciar todos los servicios
docker compose up --build

# Ejecutar flujo de trabajo de Prefect o entrenamiento único
make train
make workflow
```

---

## 📊 Conjunto de Datos

Datos históricos de acciones de los mercados de TW y EE. UU. (por ejemplo, 2330.TW, AAPL, TSM):

* Fuente: Yahoo Finance
* Transformado mediante ETL y almacenado en formato Parquet (consultar `workflows/parquet/`)

---

## 🔗 Recursos Útiles

* [Documentación de MLFlow](https://mlflow.org/)
* [Documentación de Evidently AI](https://docs.evidentlyai.com/)
* [Documentación de Prefect 2](https://docs.prefect.io/)
* [Paneles de Grafana](https://grafana.com/grafana/dashboards)

---

## 📜 Licencia

Licencia MIT.
