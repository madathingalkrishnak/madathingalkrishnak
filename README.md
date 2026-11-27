# Hey, I'm Krishna 👋

**Data Scientist · ML Engineer · Data Engineer** · MS in Data Science @ Indiana University Bloomington (3.97 GPA)

I build end-to-end ML systems — from messy data to production APIs. Graph recommenders, real-time forecasting, RAG pipelines, neuroimaging workflows. If it involves wrangling data into something useful, I'm probably interested.

[![LinkedIn](https://img.shields.io/badge/LinkedIn-krishna--km-0A66C2?style=flat&logo=linkedin&logoColor=white)](https://www.linkedin.com/in/krishna-km/)
[![Portfolio](https://img.shields.io/badge/Portfolio-madathingalkrishnak.github.io-5B3A8C?style=flat&logo=googlechrome&logoColor=white)](https://madathingalkrishnak.github.io/)
[![Email](https://img.shields.io/badge/Email-madathingalkrishna@gmail.com-EA4335?style=flat&logo=gmail&logoColor=white)](mailto:madathingalkrishna@gmail.com)

---

### 🔭 Right now

- **Data Scientist & Data Engineer** @ [Project 990 Inc.](https://project990.org/) — On the DS side, trained a GNN recommendation engine on 150K+ orgs with a hybrid reranker that lifted top-20 recall by 36%. On the DE side, migrated legacy ETL to production Python pipelines processing 14.8M+ grant records, built entity resolution and deduplication frameworks across a multi-table MySQL schema with zero integrity violations.

---

### 🏗️ Featured Projects

| Project | What it does | Stack |
|:--------|:-------------|:------|
| **[Real-Time Demand Forecasting](https://github.com/madathingalkrishnak/demand-forecasting-platform)** | Streaming + batch pipelines for 422K+ orders across 20 zones. XGBoost model cut MAE by 44.5%; served at <100ms p99 via FastAPI + Redis. | `XGBoost` `Kafka` `TimescaleDB` `Redis` `FastAPI` `Airflow` `MLflow` |
| **[Content Personalization Engine](https://github.com/madathingalkrishnak/content-personalization-platform)** | Two-stage retrieve-then-rank recommender on MovieLens (25M interactions). Caught feature leakage, rebuilt with temporal splits → 0.94 NDCG. | `LightGBM` `dbt` `PostgreSQL` `FastAPI` `MLflow` |
| **[ContractSense — RAG + LLM Eval](https://github.com/madathingalkrishnak/ContractSense)** | RAG pipeline over 510 legal contracts with local Llama 3.2 inference. Multi-turn simulation + LLM-as-Judge scoring for faithfulness and hallucination. | `LangChain` `Llama 3.2` `ChromaDB` `MLflow` `Streamlit` |
| **[Real-Time Fraud Detection Pipeline](https://github.com/madathingalkrishnak/fraud-detection-pipeline)** | Cloud-native streaming pipeline on Azure Event Hubs → Databricks → Delta Lake. PySpark window-function features; XGBoost with temporal split → 91.3% F1, 99.85% ROC-AUC. MLflow registry + Databricks SQL dashboard. | `XGBoost` `PySpark` `Azure Event Hubs` `Databricks` `Delta Lake` `MLflow` |
| **[E-Commerce Data Warehouse](https://github.com/madathingalkrishnak/ecommerce-data-warehouse)** | End-to-end AWS data warehouse ingesting 500K+ daily events through Kinesis → S3 → Glue → Redshift. Kimball star schema with 4 fact tables, Airflow orchestration, 3-sigma anomaly detection, and 12 KPI dashboard queries. | `PySpark` `AWS Glue` `Redshift` `S3` `Kinesis` `Airflow` `Parquet` |
| **[Customer 360 Real-Time Analytics](https://github.com/madathingalkrishnak/customer-360-platform)** | Real-time Customer 360 platform unifying 4 data streams. Kafka → Snowpipe Streaming → Snowflake → dbt (10 models, 38 tests). RFM segmentation, churn scoring, dynamic data masking. | `Kafka` `Snowflake` `dbt` `Python` `SQL` |
| **[Predictive Maintenance IoT Pipeline](https://github.com/madathingalkrishnak/predictive-maintenance-azure)** | End-to-end RUL prediction for 100 turbofan engines. IoT Hub → Data Lake → Databricks feature engineering → Random Forest (R² 0.79) → Flask inference API with maintenance scheduling. | `PySpark` `Azure IoT Hub` `Databricks` `MLflow` `Flask` |
| **[Churn Prediction & Prevention System](https://github.com/madathingalkrishnak/churn-prediction-snowflake)** | Full ML pipeline inside Snowflake: Snowpark data generation, 40+ SQL-engineered features, 4-model comparison (XGBoost won, 0.76 AUC-ROC), model deployed as Python UDF for SQL-native scoring. Automated weekly scoring via Snowflake Tasks; Tableau dashboards with risk tiers and retention recommendations. | `Snowflake` `Snowpark` `XGBoost` `Python UDF` `SQL` `Tableau` |
| **[Clinical Neuro-Imaging Pipeline](https://github.com/madathingalkrishnak/clinical-neuro-pipeline)** | DICOM/PACS inference workflow with FHIR R4 patient context. Fine-tuned ResNet-50 on 2,870 MRI scans for 4-class brain tumor classification. | `PyTorch` `ResNet-50` `DICOM` `FHIR R4` `Docker` |
| **[Algorithmic Trading Signals](https://github.com/madathingalkrishnak/algo-trading-signals)** | 71 cross-sectional features from 8 years of OHLCV data. XGBoost ranking with walk-forward validation → +11.2% annualized alpha. | `XGBoost` `pandas` `NumPy` `scikit-learn` |
| **[Developer Skills Ecosystem](https://github.com/madathingalkrishnak/developer-skills-ecosystem)** | NLP + network analysis on 15K Stack Overflow responses and 303 GitHub profiles. LDA topic modeling + Random Forest → 81.5% role prediction. | `NetworkX` `scikit-learn` `NLP` `LDA` |



---

### 🛠️ Toolkit

**ML & AI**  
![Python](https://img.shields.io/badge/-Python-3776AB?style=flat-square&logo=python&logoColor=white)
![PyTorch](https://img.shields.io/badge/-PyTorch-EE4C2C?style=flat-square&logo=pytorch&logoColor=white)
![TensorFlow](https://img.shields.io/badge/-TensorFlow-FF6F00?style=flat-square&logo=tensorflow&logoColor=white)
![scikit-learn](https://img.shields.io/badge/-scikit--learn-F7931E?style=flat-square&logo=scikitlearn&logoColor=white)
![XGBoost](https://img.shields.io/badge/-XGBoost-189FDD?style=flat-square)
![LangChain](https://img.shields.io/badge/-LangChain-1C3C3C?style=flat-square)

**Data Engineering & MLOps**  
![Spark](https://img.shields.io/badge/-Spark-E25A1C?style=flat-square&logo=apachespark&logoColor=white)
![Airflow](https://img.shields.io/badge/-Airflow-017CEE?style=flat-square&logo=apacheairflow&logoColor=white)
![Kafka](https://img.shields.io/badge/-Kafka-231F20?style=flat-square&logo=apachekafka&logoColor=white)
![Docker](https://img.shields.io/badge/-Docker-2496ED?style=flat-square&logo=docker&logoColor=white)
![MLflow](https://img.shields.io/badge/-MLflow-0194E2?style=flat-square&logo=mlflow&logoColor=white)
![FastAPI](https://img.shields.io/badge/-FastAPI-009688?style=flat-square&logo=fastapi&logoColor=white)
![dbt](https://img.shields.io/badge/-dbt-FF694B?style=flat-square&logo=dbt&logoColor=white)
![Snowflake](https://img.shields.io/badge/-Snowflake-29B5E8?style=flat-square&logo=snowflake&logoColor=white)

**Databases**  
![PostgreSQL](https://img.shields.io/badge/-PostgreSQL-4169E1?style=flat-square&logo=postgresql&logoColor=white)
![Redis](https://img.shields.io/badge/-Redis-DC382D?style=flat-square&logo=redis&logoColor=white)
![MongoDB](https://img.shields.io/badge/-MongoDB-47A248?style=flat-square&logo=mongodb&logoColor=white)
![MySQL](https://img.shields.io/badge/-MySQL-4479A1?style=flat-square&logo=mysql&logoColor=white)

**Analytics & BI**  
![Tableau](https://img.shields.io/badge/-Tableau-E97627?style=flat-square&logo=tableau&logoColor=white)
![Power BI](https://img.shields.io/badge/-Power%20BI-F2C811?style=flat-square&logo=powerbi&logoColor=black)
![Qlik](https://img.shields.io/badge/-Qlik-009848?style=flat-square)

---

### 📜 Certifications

- **[Databricks Certified Data Engineer Associate](https://credentials.databricks.com/7b6d7a60-8d14-4e65-8f2e-0d0d3e530c8e#acc.NkY8yK1R)**
- **[Microsoft Certified: MLOps Engineer Associate](https://learn.microsoft.com/api/credentials/share/en-us/KrishnaKishoreMadathingal-8446/4A982E56031C8EE9?sharingId=646C335E7C2AABC0)**
- **[Microsoft Certified: SQL AI Developer Associate](https://learn.microsoft.com/api/credentials/share/en-us/KrishnaKishoreMadathingal-8446/CEBA80C8D2AAB4AA?sharingId=646C335E7C2AABC0)**

---


<sub>Currently open to **Data Scientist**, **Data Engineer**, and **ML Engineer** roles in the US. Let's talk → [madathingalkrishna@gmail.com](mailto:madathingalkrishna@gmail.com)</sub>
