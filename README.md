# Scalable Data Processing Pipeline with Kafka, Kubernetes, and Neo4j

## Overview
This project builds a **scalable, high-availability data processing pipeline** using
**Kubernetes (Minikube), Kafka, and Neo4j**.

The system ingests **streaming data**, processes it in real time using Kafka, and stores
the data in **Neo4j** for graph analytics such as **PageRank** and **Breadth-First Search (BFS)**.

This project extends a Docker-based graph system into a **production-style distributed pipeline**.

---

## Project Goals
- Build a Kubernetes-based data pipeline
- Stream data using Kafka
- Integrate Kafka with Neo4j using Kafka Connect
- Store streamed data as a graph
- Run graph analytics on streamed data
- Simulate real-world data engineering infrastructure

---

## System Architecture
The pipeline follows this flow:

**Data Producer → Kafka → Kafka Connect → Neo4j → Graph Analytics**

Kubernetes (Minikube) orchestrates all components.

Main components:
- Zookeeper
- Kafka Broker
- Kafka Connect (Neo4j Connector)
- Neo4j (with Graph Data Science plugin)

---

## Components Used

### Kubernetes (Minikube)
- Acts as the orchestrator
- Manages deployments, services, and networking
- Simulates a real Kubernetes cluster locally

### Kafka & Zookeeper
- Kafka handles real-time data streaming
- Zookeeper manages Kafka coordination and metadata

### Kafka Connect
- Bridges Kafka topics to Neo4j
- Converts streamed messages into graph data

### Neo4j
- Stores streamed data as nodes and relationships
- Runs graph algorithms like PageRank and BFS

---

## Technologies Used
- **Kubernetes (Minikube)**
- **Kafka**
- **Zookeeper**
- **Kafka Connect**
- **Neo4j**
- **Helm**
- **YAML**
- **Python**

---

## Repository Structure
```bash
data-processing-pipeline-kafka-neo4j/
├── zookeeper-setup.yaml
├── kafka-setup.yaml
├── neo4j-values.yaml
├── kafka-neo4j-connector.yaml
├── README.md
└── .gitignore
```
---

## Key Implementations

### Kafka & Zookeeper
- Kubernetes deployments and services
- Kafka configured with correct listeners for local and cluster access

### Neo4j Deployment
- Deployed using Helm
- Graph Data Science (GDS) plugin enabled
- Password configured via values file

### Kafka → Neo4j Connector
- Kafka Connect deployment
- Streams data from Kafka topics into Neo4j
- Uses Neo4j Kafka Connector image

---

## Pipeline Validation
- Kafka message production verified
- Neo4j connectivity tested
- Data ingestion into Neo4j validated
- End-to-end pipeline tested successfully

---

## Key Learning Outcomes
- Hands-on experience with Kubernetes orchestration
- Real-time data streaming using Kafka
- Integrating streaming systems with graph databases
- Designing end-to-end data pipelines
- Understanding production-style data infrastructure

---

## Why This Project Matters
This project mirrors **real industry data pipelines** used in:
- Streaming analytics
- Event-driven systems
- Large-scale data platforms

It demonstrates strong understanding of **distributed systems and data engineering**.

---

## Notes
- Large datasets and runtime data are not committed
- All infrastructure is defined using YAML
- Designed for local execution using Minikube


