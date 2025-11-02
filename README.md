# Real-Time Scalable Graph Processing System
**Technologies:** Apache Kafka • Neo4j • Kubernetes • Docker • Python

![Project Status](https://img.shields.io/badge/Status-Completed-success)
![Python](https://img.shields.io/badge/Python-3.9+-blue)

## 🎯 Project Overview

A distributed data pipeline built to process and analyze large-scale graph data in real-time. The system ingests NYC Yellow Taxi trip data (3M+ records), processes it through Apache Kafka streams, stores it in Neo4j graph database, and runs graph algorithms for network analysis - all orchestrated on Kubernetes.

**Key Achievement:** Successfully processed 3+ million records with sub-second query response times on distributed infrastructure.

## 🏗️ Architecture

The system follows a two-phase implementation approach:

**Phase 1: Standalone System**
- Local Kafka instance for data ingestion
- Single Neo4j instance for graph storage
- Python scripts for data transformation

**Phase 2: Distributed Architecture**
- Dockerized microservices
- Kubernetes orchestration (Minikube)
- Horizontal scaling capabilities
- Load-balanced data processing
```
[Data Source] → [Kafka Producer] → [Kafka Topics] → [Kafka Consumer] 
                                                           ↓
                                                    [Data Transformer]
                                                           ↓
                                                     [Neo4j Graph DB]
                                                           ↓
                                              [Graph Algorithms: PageRank, BFS]
```

## 🚀 Key Features

- **Real-Time Data Ingestion:** Apache Kafka streams handling continuous data flow
- **Graph Database:** Neo4j for relationship-based queries and graph traversal
- **Advanced Analytics:** Implemented PageRank and Breadth-First Search (BFS) algorithms
- **Container Orchestration:** Kubernetes deployment with automatic scaling
- **Data Processing:** ETL pipeline for NYC taxi dataset (3M+ records)
- **Microservices Architecture:** Dockerized components for portability and scalability

## 🛠️ Technical Stack

| Component | Technology |
|-----------|-----------|
| Stream Processing | Apache Kafka |
| Database | Neo4j |
| Container Platform | Docker |
| Orchestration | Kubernetes (Minikube) |
| Programming Language | Python 3.9+ |
| Data Source | NYC Yellow Taxi Dataset |

**Python Libraries:**
- `kafka-python` - Kafka integration
- `neo4j` - Neo4j database driver
- `pandas` - Data manipulation
- `numpy` - Numerical computing

## 📊 Dataset

**NYC Yellow Taxi Trip Data**
- Records: 3+ million taxi trips
- Attributes: Pickup/dropoff locations, timestamps, fare amounts, trip distances
- Graph Representation: Locations as nodes, trips as edges
- Size: ~500MB raw data

## 🧮 Implemented Algorithms

### 1. PageRank
- Identifies most important/central locations in the taxi network
- Ranks pickup/dropoff locations by trip frequency and connectivity
- Applications: Identifying high-demand zones, resource allocation

### 2. Breadth-First Search (BFS)
- Finds shortest paths between locations
- Analyzes network connectivity and reachability
- Applications: Route optimization, network analysis

## 🐳 Running with Docker & Kubernetes

### Prerequisites
- Docker Desktop installed
- Kubernetes enabled (Minikube or Docker Desktop)
- Python 3.9+
- 8GB RAM minimum

### Quick Start
```bash
# Clone the repository
git clone https://github.com/hpareek87/real-time-graph-processing-kafka-neo4j.git
cd real-time-graph-processing-kafka-neo4j

# Start the services with Docker Compose
docker-compose up -d

# Deploy to Kubernetes
kubectl apply -f k8s-deployment.yaml

# Run the data pipeline
python kafka_producer.py
python kafka_consumer.py

# Execute graph algorithms
python graph_analytics.py
```

## 📈 Performance Metrics

- **Processing Speed:** 3M+ records processed
- **Query Performance:** Sub-second response times for graph queries
- **Scalability:** Tested with horizontal scaling (multiple consumer instances)
- **Latency:** < 100ms average message processing time

## 🎓 Learning Outcomes

This project provided hands-on experience with:
- **Distributed Systems Design:** Building scalable, fault-tolerant architectures
- **Stream Processing:** Real-time data ingestion and processing with Kafka
- **Graph Databases:** Relationship-based data modeling and Cypher queries
- **Container Orchestration:** Kubernetes deployment and management
- **Data Engineering:** ETL pipelines and large-scale data processing
- **Algorithm Implementation:** Graph algorithms in production systems

## 🔧 Challenges & Solutions

**Challenge 1: Memory Management with Large Datasets**
- *Solution:* Implemented batch processing and streaming approach instead of loading entire dataset into memory

**Challenge 2: Kafka-Neo4j Integration**
- *Solution:* Built custom consumer with Neo4j transaction batching for improved write performance

**Challenge 3: Kubernetes Resource Allocation**
- *Solution:* Optimized pod resource requests/limits based on load testing results

## 🚀 Future Enhancements

- [ ] Real-time dashboard using Grafana
- [ ] Additional graph algorithms (Shortest Path, Community Detection)
- [ ] Integration with Apache Spark for distributed computation
- [ ] Machine learning models for demand prediction
- [ ] Cloud deployment (AWS EKS or GCP GKE)

## 📝 Project Context

**Course:** CSE 511 - Data Processing at Scale  
**Institution:** Arizona State University  
**Semester:** Fall 2025  
**Team Size:** Individual Project

## 📫 Contact

**Hardik Pareek**
- LinkedIn: [linkedin.com/in/hardikpareek87](https://linkedin.com/in/hardikpareek87)
- Email: hardikpareek87@gmail.com
- GitHub: [@hpareek87](https://github.com/hpareek87)

---

⭐ If you found this project interesting, please consider giving it a star!
