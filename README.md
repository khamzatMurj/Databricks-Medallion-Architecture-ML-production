# 🏗️ Databricks Medallion Architecture for ML Production

<div align="center">

![Databricks](https://img.shields.io/badge/Databricks-FF3621?style=for-the-badge&logo=databricks&logoColor=white)
![Apache Spark](https://img.shields.io/badge/Apache%20Spark-E25A1C?style=for-the-badge&logo=apachespark&logoColor=white)
![Python](https://img.shields.io/badge/Python-3776AB?style=for-the-badge&logo=python&logoColor=white)
![Delta Lake](https://img.shields.io/badge/Delta%20Lake-00ADD8?style=for-the-badge&logo=delta&logoColor=white)
![MLflow](https://img.shields.io/badge/MLflow-0194E2?style=for-the-badge&logo=mlflow&logoColor=white)

[![License: MIT](https://img.shields.io/badge/License-MIT-yellow.svg)](https://opensource.org/licenses/MIT)
[![PRs Welcome](https://img.shields.io/badge/PRs-welcome-brightgreen.svg)](http://makeapullrequest.com)

**Production-ready Machine Learning pipeline implementing the Medallion Architecture on Databricks**

[Features](#-features) • [Architecture](#-architecture) • [Installation](#-installation) • [Usage](#-usage) • [Documentation](#-documentation)

</div>

---

## 📋 Table of Contents

- [Overview](#-overview)
- [Features](#-features)
- [Architecture](#-architecture)
- [Prerequisites](#-prerequisites)
- [Installation](#-installation)
- [Project Structure](#-project-structure)
- [Usage](#-usage)
- [Medallion Layers](#-medallion-layers)
- [ML Pipeline](#-ml-pipeline)
- [Monitoring & Logging](#-monitoring--logging)
- [Contributing](#-contributing)
- [License](#-license)
- [Contact](#-contact)

---

## 🌟 Overview

This project implements a **production-grade Machine Learning pipeline** using **Databricks** and the **Medallion Architecture** (Bronze, Silver, Gold layers). The architecture ensures data quality, scalability, and maintainability for ML workloads in production environments.

### Why Medallion Architecture?

The Medallion Architecture is a data design pattern used to logically organize data in a lakehouse, with the goal of incrementally improving the quality of data as it flows through each layer.

<div align="center">

```mermaid
graph LR
    A[Raw Data] --> B[Bronze Layer]
    B --> C[Silver Layer]
    C --> D[Gold Layer]
    D --> E[ML Models]
    E --> F[Production Serving]
    
    style B fill:#cd7f32
    style C fill:#c0c0c0
    style D fill:#ffd700
```

</div>

---

## ✨ Features

- 🏗️ **Medallion Architecture**: Bronze → Silver → Gold data layers
- 🔄 **Data Pipeline Orchestration**: Automated ETL workflows with Delta Live Tables
- 🤖 **ML Model Training**: End-to-end ML pipeline with MLflow tracking
- 📊 **Feature Engineering**: Scalable feature computation and storage
- 🔍 **Data Quality Checks**: Automated validation and data profiling
- 📈 **Model Monitoring**: Performance tracking and drift detection
- 🚀 **Production Deployment**: Model serving with REST API endpoints
- 🔐 **Security & Governance**: Unity Catalog integration for data lineage

---

## 🏛️ Architecture

<div align="center">

![Databricks Architecture](https://raw.githubusercontent.com/databricks/tech-talks/master/images/medallion-architecture.png)

</div>

### Data Flow

1. **Bronze Layer** (Raw Data Ingestion)
   - Ingests raw data from various sources
   - Maintains data lineage and audit trails
   - Minimal transformations, preserves original format

2. **Silver Layer** (Cleaned & Validated)
   - Data cleansing and standardization
   - Schema enforcement and type casting
   - Deduplication and data quality checks

3. **Gold Layer** (Business-Level Aggregates)
   - Feature engineering for ML
   - Business-ready datasets
   - Optimized for analytics and ML training

4. **ML Layer** (Model Training & Serving)
   - Model training and hyperparameter tuning
   - Model versioning with MLflow
   - Production model deployment

---

## 🔧 Prerequisites

Before you begin, ensure you have:

- ✅ Databricks workspace (AWS/Azure/GCP)
- ✅ Python 3.8+
- ✅ Databricks CLI installed
- ✅ Access to Delta Lake storage
- ✅ MLflow configured

### Technology Stack

<div align="center">

| Component | Technology |
|-----------|-----------|
| **Data Storage** | ![Delta Lake](https://img.shields.io/badge/Delta%20Lake-00ADD8?style=flat&logo=delta&logoColor=white) |
| **Processing** | ![Apache Spark](https://img.shields.io/badge/Apache%20Spark-E25A1C?style=flat&logo=apachespark&logoColor=white) |
| **ML Framework** | ![MLflow](https://img.shields.io/badge/MLflow-0194E2?style=flat&logo=mlflow&logoColor=white) ![scikit-learn](https://img.shields.io/badge/scikit--learn-F7931E?style=flat&logo=scikit-learn&logoColor=white) |
| **Orchestration** | ![Databricks](https://img.shields.io/badge/Databricks%20Workflows-FF3621?style=flat&logo=databricks&logoColor=white) |
| **Language** | ![Python](https://img.shields.io/badge/Python-3776AB?style=flat&logo=python&logoColor=white) |

</div>

---

## 📥 Installation

### 1. Clone the Repository

```bash
git clone https://github.com/khamzatMurj/Databricks-Medallion-Architecture-ML-production.git
cd Databricks-Medallion-Architecture-ML-production
```

### 2. Set Up Databricks Environment

```bash
# Install Databricks CLI
pip install databricks-cli

# Configure Databricks CLI
databricks configure --token
```

### 3. Install Dependencies

```bash
pip install -r requirements.txt
```

### 4. Configure Workspace

```bash
# Upload notebooks to Databricks workspace
databricks workspace import_dir ./Scripts /Workspace/Users/your-email@company.com/ml-production
```

---

## 📁 Project Structure

```
Databricks-Medallion-Architecture-ML-production/
├── 📂 Scripts/
│   ├── 🥉 01_bronze_ingestion.py       # Raw data ingestion
│   ├── 🥈 02_silver_transformation.py  # Data cleaning & validation
│   ├── 🥇 03_gold_aggregation.py       # Feature engineering
│   ├── 🤖 04_ml_training.py            # Model training
│   ├── 🚀 05_model_deployment.py       # Model serving
│   └── 📊 06_monitoring.py             # Performance monitoring
├── 📂 config/
│   ├── pipeline_config.yaml            # Pipeline configurations
│   └── model_config.yaml               # Model hyperparameters
├── 📂 tests/
│   ├── test_data_quality.py
│   └── test_model_performance.py
├── 📂 notebooks/
│   └── exploratory_analysis.ipynb
├── 📄 requirements.txt
├── 📄 README.md
└── 📄 LICENSE
```

---

## 🚀 Usage

### Running the Complete Pipeline

```python
# 1. Bronze Layer: Ingest raw data
%run ./Scripts/01_bronze_ingestion

# 2. Silver Layer: Clean and validate
%run ./Scripts/02_silver_transformation

# 3. Gold Layer: Feature engineering
%run ./Scripts/03_gold_aggregation

# 4. Train ML model
%run ./Scripts/04_ml_training

# 5. Deploy to production
%run ./Scripts/05_model_deployment
```

### Using Databricks Workflows

Create a workflow with the following tasks:

1. **Bronze Ingestion** → Dependencies: None
2. **Silver Transformation** → Dependencies: Bronze Ingestion
3. **Gold Aggregation** → Dependencies: Silver Transformation
4. **ML Training** → Dependencies: Gold Aggregation
5. **Model Deployment** → Dependencies: ML Training

---

## 🥉🥈🥇 Medallion Layers

### Bronze Layer (Raw)

```python
# Example: Ingest raw data
from pyspark.sql import SparkSession

spark = SparkSession.builder.getOrCreate()

# Read raw data
bronze_df = (spark.read
    .format("json")
    .load("/mnt/raw-data/")
    .withColumn("ingestion_date", current_timestamp())
)

# Write to Bronze table
(bronze_df.write
    .format("delta")
    .mode("append")
    .option("mergeSchema", "true")
    .saveAsTable("bronze.raw_events")
)
```

### Silver Layer (Cleaned)

```python
# Example: Data cleaning and validation
silver_df = (bronze_df
    .dropDuplicates(["event_id"])
    .filter(col("timestamp").isNotNull())
    .withColumn("clean_value", regexp_replace(col("value"), "[^0-9.]", ""))
)

# Write to Silver table
(silver_df.write
    .format("delta")
    .mode("overwrite")
    .saveAsTable("silver.cleaned_events")
)
```

### Gold Layer (Curated)

```python
# Example: Feature engineering
gold_df = (silver_df
    .groupBy("user_id", window("timestamp", "1 day"))
    .agg(
        count("*").alias("event_count"),
        avg("clean_value").alias("avg_value"),
        max("clean_value").alias("max_value")
    )
)

# Write to Gold table
(gold_df.write
    .format("delta")
    .mode("overwrite")
    .saveAsTable("gold.user_features")
)
```

---

## 🤖 ML Pipeline

### Model Training with MLflow

```python
import mlflow
import mlflow.sklearn
from sklearn.ensemble import RandomForestClassifier

# Enable MLflow autologging
mlflow.autolog()

with mlflow.start_run(run_name="production_model"):
    # Load features
    features_df = spark.table("gold.user_features").toPandas()
    
    # Train model
    model = RandomForestClassifier(n_estimators=100)
    model.fit(X_train, y_train)
    
    # Log metrics
    mlflow.log_metric("accuracy", accuracy_score(y_test, predictions))
    
    # Register model
    mlflow.sklearn.log_model(model, "model", 
                             registered_model_name="production_classifier")
```

### Model Deployment

```python
# Load model from registry
model_uri = "models:/production_classifier/Production"
loaded_model = mlflow.pyfunc.load_model(model_uri)

# Create serving endpoint
from databricks.feature_store import FeatureStoreClient

fs = FeatureStoreClient()
fs.create_model_serving_endpoint(
    name="ml-production-endpoint",
    model_name="production_classifier",
    model_version="1",
    workload_size="Small"
)
```

---

## 📊 Monitoring & Logging

### Data Quality Monitoring

```python
from pyspark.sql.functions import col

# Check data freshness
latest_data = spark.sql("""
    SELECT MAX(ingestion_date) as latest_ingestion
    FROM bronze.raw_events
""")

# Validate schema
expected_schema = ["event_id", "timestamp", "value", "ingestion_date"]
actual_columns = bronze_df.columns

assert set(expected_schema).issubset(set(actual_columns)), "Schema mismatch!"
```

### Model Performance Tracking

```python
# Track model metrics over time
mlflow.log_metrics({
    "precision": precision,
    "recall": recall,
    "f1_score": f1,
    "auc_roc": auc
})

# Log confusion matrix
mlflow.log_figure(confusion_matrix_fig, "confusion_matrix.png")
```

---

## 🤝 Contributing

We welcome contributions! Please follow these steps:

1. Fork the repository
2. Create a feature branch (`git checkout -b feature/AmazingFeature`)
3. Commit your changes (`git commit -m 'Add some AmazingFeature'`)
4. Push to the branch (`git push origin feature/AmazingFeature`)
5. Open a Pull Request

### Development Guidelines

- Follow PEP 8 style guide for Python code
- Add unit tests for new features
- Update documentation as needed
- Ensure all tests pass before submitting PR

---

## 📄 License

This project is licensed under the MIT License - see the [LICENSE](LICENSE) file for details.

---

## 📞 Contact

**Khamzat Murj**

[![GitHub](https://img.shields.io/badge/GitHub-khamzatMurj-181717?style=flat&logo=github)](https://github.com/khamzatMurj)
[![LinkedIn](https://img.shields.io/badge/LinkedIn-Connect-0077B5?style=flat&logo=linkedin)](https://linkedin.com/in/khamzat-murj)
[![Email](https://img.shields.io/badge/Email-Contact-D14836?style=flat&logo=gmail)](mailto:khamzat@example.com)

---

## 🙏 Acknowledgments

- [Databricks Documentation](https://docs.databricks.com/)
- [Delta Lake](https://delta.io/)
- [MLflow](https://mlflow.org/)
- [Apache Spark](https://spark.apache.org/)

---

<div align="center">

**⭐ Star this repository if you find it helpful!**

![GitHub stars](https://img.shields.io/github/stars/khamzatMurj/Databricks-Medallion-Architecture-ML-production?style=social)
![GitHub forks](https://img.shields.io/github/forks/khamzatMurj/Databricks-Medallion-Architecture-ML-production?style=social)
![GitHub watchers](https://img.shields.io/github/watchers/khamzatMurj/Databricks-Medallion-Architecture-ML-production?style=social)

Made with ❤️ by [Khamzat Murj](https://github.com/khamzatMurj)

</div>
