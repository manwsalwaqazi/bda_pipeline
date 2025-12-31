
# Cloud-Based Big Data Pipeline for Yelp Reviews Sentiment Analysis

## Project Overview

This project implements an **end-to-end, cloud-based big data pipeline** for processing and analyzing the **Yelp Academic Reviews Dataset (>5GB)**.
The pipeline ingests streaming data using **Aiven Kafka**, processes and transforms it with **Apache Spark**, performs **NLP-based sentiment analysis using Hugging Face models**, stores results in **MongoDB Atlas**, and automates the workflow using **Prefect**.
All development and execution were done in **Google Colab**.

---

## 🏗️ Architecture Overview

**Data Flow:**

```
Kaggle Yelp Dataset (JSON)
        ↓
Aiven Kafka (Streaming Ingestion)
        ↓
Kafka Consumer (Batch-wise)
        ↓
Apache Spark (Preprocessing & Transformation)
        ↓
Hugging Face NLP (Sentiment Analysis)
        ↓
MongoDB Atlas (Storage)
        ↓
Data Lake (Analytical Tables)
        ↓
Prefect (Workflow Automation)
```

---

## Tech Stack

| Component         | Technology                |
| ----------------- | ------------------------- |
| Data Ingestion    | Aiven Kafka               |
| Stream Processing | Apache Spark              |
| NLP / ML          | Hugging Face Transformers |
| Orchestration     | Prefect                   |
| Storage           | MongoDB Atlas             |
| Data Lake         | Parquet-based storage     |
| Development       | Google Colab              |
| Language          | Python                    |

---

## Dataset

* **Dataset:** Yelp Academic Dataset (JSON format)
* **Size:** > 5GB
* **Source:** Kaggle
  [https://www.kaggle.com/datasets/yelp-dataset/yelp-dataset](https://www.kaggle.com/datasets/yelp-dataset/yelp-dataset)

The dataset is ingested into **Aiven Kafka** for real-time streaming.

---

## Security & Credentials Handling

This repository **does NOT contain**:

* Kafka bootstrap servers
* MongoDB credentials
* SSL certificates (`.pem`, `.key`, `.cert`)
* API keys or passwords
* Raw dataset files

All sensitive information is loaded using **environment variables**.

---

## Configuration (Required)

Before running the pipeline, set the following **environment variables**.

### Kafka (Aiven)

```python
os.environ["KAFKA_BOOTSTRAP_SERVERS"] = "<your-kafka-server>"
os.environ["KAFKA_TOPIC"] = "bda_project"
os.environ["KAFKA_GROUP_ID"] = "prefect-consumer-group"

os.environ["KAFKA_CA"] = "/path/to/ca.pem"
os.environ["KAFKA_CERT"] = "/path/to/service.cert"
os.environ["KAFKA_KEY"] = "/path/to/service.key"
```

### MongoDB Atlas

```python
os.environ["MONGO_URI"] = "mongodb+srv://<username>:<password>@<cluster>.mongodb.net/"
```

> Certificates and credentials must be stored **locally** and are ignored via `.gitignore`.

---

## Installation

Clone the repository:

```bash
git clone https://github.com/manwsalwaqazi/bda_pipeline.git
cd bda_pipeline
```

Install dependencies:

```bash
pip install -r requirements.txt
```

---

## How to Run

### Option 1: Google Colab (Recommended)

1. Open `project.ipynb`
2. Mount Google Drive
3. Set environment variables
4. Run cells sequentially

### Option 2: Prefect Automation

Run the automated pipeline:

```python
python scripts/prefect_flow.py
```

---

## Pipeline Stages

### Data Ingestion

* Yelp JSON data streamed into **Aiven Kafka**
* Checkpointing ensures **no duplicate ingestion**

### Spark Processing

* Cleaning (null removal, deduplication)
* Text normalization
* Tokenization and stopword removal

### Sentiment Analysis

* Hugging Face Transformer model
* Batch processing to avoid memory overload

### Storage

* Results stored in **MongoDB Atlas**
* Analytical tables written to **Data Lake (Parquet)**

### Automation

* Prefect orchestrates:

  * Ingestion
  * Processing
  * ML inference
  * Storage
  * Completion notifications

---

## Results

* Sentiment distribution of Yelp reviews
* Cleaned analytical tables (fact & dimension)
* Scalable pipeline handling >5GB data
* Fault-tolerant Kafka ingestion

> Sample visualizations and outputs are available in the `results/` folder.

---

## Key Highlights

* End-to-end **cloud big data pipeline**
* Real-time Kafka streaming
* Distributed Spark processing
* Transformer-based NLP
* Secure credential handling
* Workflow automation with Prefect
* Industry-standard architecture

---

## References

* Yelp Dataset: [https://www.yelp.com/dataset](https://www.yelp.com/dataset)
* Apache Spark: [https://spark.apache.org/](https://spark.apache.org/)
* Aiven Kafka: [https://aiven.io/kafka](https://aiven.io/kafka)
* Hugging Face: [https://huggingface.co/](https://huggingface.co/)
* MongoDB Atlas: [https://www.mongodb.com/cloud/atlas](https://www.mongodb.com/cloud/atlas)
* Prefect: [https://docs.prefect.io/](https://docs.prefect.io/)

---

## 👩‍💻 Author

**Man-W-Salwa Qazi**
Big Data & Cloud Computing Project

---

## Final Notes

This project demonstrates **real-world cloud data engineering practices**, including:

* Secure credential management
* Scalable streaming architectures
* ML integration in big data workflows
* End-to-end automation


