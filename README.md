# 🚀 Airflow (Docker) – Quick Setup

# 📦 1. Prerequisites

- Docker (with Docker Compose) installed
- Git repository initialized

---

# ⚡ 2. Quick Start

## 🧱 Step 1: Create Project Structure

### Bash (Git Bash / WSL)

```bash
mkdir -p dags logs plugins config
```

### PowerShell

```powershell
mkdir dags, logs, plugins, config
```

---

## ⚙️ Step 2: Get Airflow Docker Template

```bash
curl -LfO https://airflow.apache.org/docs/apache-airflow/stable/docker-compose.yaml
```

---

## 🔧 Step 3: Create / Append `.env`

### Bash (append, not overwrite)

```bash
echo "AIRFLOW_UID=$(id -u)" >> .env
echo "AIRFLOW_PROJ_DIR=." >> .env
```

### PowerShell (append)

```powershell
Add-Content .env "AIRFLOW_UID=50000"
Add-Content .env "AIRFLOW_PROJ_DIR=."
```

💡 **Note:**

- Linux/WSL → use `id -u`
- Windows → set fixed value `50000`

---

## 🔌 Step 4: Configure Volume Mount

Update `docker-compose.yaml`

```yaml
environment:
  PYTHONPATH: /opt/airflow/project

volumes:
  - ${AIRFLOW_PROJ_DIR:-.}/dags:/opt/airflow/dags
  - ${AIRFLOW_PROJ_DIR:-.}/logs:/opt/airflow/logs
  - ${AIRFLOW_PROJ_DIR:-.}/plugins:/opt/airflow/plugins
  - ${AIRFLOW_PROJ_DIR:-.}/config:/opt/airflow/config
  - ${AIRFLOW_PROJ_DIR:-.}:/opt/airflow/project
```

👉 The last mount is critical to allow Airflow to access your project code.

Disable example DAGs:

```yaml
AIRFLOW__CORE__LOAD_EXAMPLES: "false"
```

---

## 🏗️ Step 5: Initialize Airflow

```bash
docker compose up airflow-init
```

---

## ▶️ Step 6: Start Airflow

```bash
docker compose up -d
```

---

## 🌐 Step 7: Access UI

```
http://localhost:8080
```

```
username: airflow
password: airflow
```

---

## 🧪 Step 8: Create Minimal DAG (EmptyOperator)

Create file:

```bash
dags/test_dag.py
```

```python
from airflow import DAG
from airflow.operators.empty import EmptyOperator
from datetime import datetime, timedelta

default_args = {
    "owner": "rangson",
    "depends_on_past": False,
    "email_on_failure": False,
    "email_on_retry": False,
    "retries": 1,
    "retry_delay": timedelta(minutes=3),
}

with DAG(
    dag_id="test_pipeline",
    default_args=default_args,
    description="testing on first setup DAG on repo",
    start_date=datetime(2024, 1, 1),
    schedule=None,
    catchup=False,
    tags=["test"],
) as dag:

    start = EmptyOperator(task_id="start")
    end = EmptyOperator(task_id="end")

    start >> end
```

---

## ▶️ Step 9: Trigger DAG

- Open Airflow UI
- Enable DAG
- Click ▶️ Run

---

# 🔥 3. Next Step (Production Upgrade)

## 📦 Install Dependencies

Create `requirements.txt`

```
pandas
pyarrow
python-dotenv
```

Create `Dockerfile`

```dockerfile
FROM apache/airflow:3.1.8

# If there are packages that require compilation, uncomment below:
# USER root
# RUN apt-get update && apt-get install -y --no-install-recommends \
#     build-essential \
#     && apt-get clean \
#     && rm -rf /var/lib/apt/lists/*

USER airflow

COPY requirements.txt /requirements.txt
RUN pip install --no-cache-dir -r /requirements.txt
```

Update `docker-compose.yaml`

Replace `image:` with `build:` in Airflow service:

```yaml
x-airflow-common: &airflow-common
  build: .
  # image: apache/airflow:2.9.0  ❌ remove or comment this
```

Rebuild and start:

```bash
docker compose build
docker compose up -d
```

👉 Now dependencies are installed directly into the Airflow image.

---

## 🧱 Recommended Enhancements

- ✅ Use `.env` for configuration (project_id, dataset, credentials)
- ✅ Make pipeline idempotent (safe to rerun)
- ✅ Add logging and error handling
- ✅ Configure retry policies in DAG

---

# 🎯 Summary

```
1. mkdir structure
2. curl docker-compose
3. setup .env
4. mount volume
5. airflow-init
6. docker up
7. create DAG
8. run
```

---

## More Enhancements

- Separate DAG environments → dev / staging / prod
- Add data quality checks before loading

---

## 🚀 Advanced (Next Level)

- Airflow + Kafka (hybrid batch + streaming pipeline)
- CI/CD for DAG deployment
- Custom Operators (instead of BashOperator)

---
