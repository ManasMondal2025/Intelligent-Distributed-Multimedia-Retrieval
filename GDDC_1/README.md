# Distributed Image Search System using Fine-Tuned CLIP + ChromaDB + Dask

## Overview

This project implements a **Distributed AI-Powered Image Search System** using:

- Fine-tuned CLIP model
- ChromaDB vector database
- Dask distributed computing
- Flask APIs
- Distributed worker nodes

The system enables semantic image retrieval using either:

- Natural language text queries
- Image-based similarity search

The architecture distributes vector search tasks across multiple worker nodes for scalable and efficient retrieval.

---

# Features

- Distributed vector search using Dask
- Fine-tuned CLIP embeddings
- ChromaDB sharded vector database
- Text-to-image semantic retrieval
- Image similarity search
- Flask REST APIs
- Web browser UI
- Multi-worker distributed architecture
- Real-time image serving

---

# Technologies Used

- Python
- PyTorch
- Transformers / CLIP
- ChromaDB
- Dask Distributed
- Flask
- OpenCV
- NumPy
- H5PY

---

# System Architecture

```text
CLIENT
   |
   v
MASTER NODE
   |
   |---- Worker 1 (ChromaDB shard)
   |
   |---- Worker 2 (ChromaDB shard)

Master:
- Encodes queries using CLIP
- Sends search jobs via Dask
- Aggregates results
- Returns ranked images
```

---

# Project Structure

```text
GDDC/
│
├── master/
│   ├── master_server.py
│   ├── image_server.py
│   ├── utils.py
│   └── config.py
│
├── worker_1/
│   ├── worker_task.py
│   └── config.py
│
├── worker_2/
│   ├── worker_task.py
│   └── config.py
│
├── client/
│   └── client.py
│
├── web_client/
│   ├── web_client.py
│   └── templates/
│
├── demo_local/
│   └── run_demo.py
│
├── requirements.txt
├── setup_venv.bat
├── setup_venv.sh
└── README.md
```

---

# Installation

## 1. Clone Repository

```bash
git clone <your-repository-url>
cd GDDC
```

---

# Create Virtual Environment

## Windows

```bash
python -m venv venv
venv\Scripts\activate
```

## Linux / Mac

```bash
python3 -m venv venv
source venv/bin/activate
```

---

# Install Dependencies

```bash
pip install -r requirements.txt
```

---

# How to Run the Project

## Step 1 — Start Dask Scheduler

### Windows

```bash
1_start_scheduler.bat
```

### Linux

```bash
bash 1_start_scheduler.sh
```

---

## Step 2 — Start Worker 1

### Windows

```bash
2_start_worker1.bat
```

### Linux

```bash
bash 2_start_worker1.sh
```

---

## Step 3 — Start Worker 2

### Windows

```bash
3_start_worker2.bat
```

### Linux

```bash
bash 3_start_worker2.sh
```

---

## Step 4 — Start Master Server

### Windows

```bash
4_start_master.bat
```

### Linux

```bash
bash 4_start_master.sh
```

The Flask API server starts on:

```text
http://127.0.0.1:5000
```

---

## Step 5 — Start Client

### Windows

```bash
5_start_client.bat
```

### Linux

```bash
bash 5_start_client.sh
```

---

## Step 6 — Start Image Server

### Windows

```bash
6_start_image_server.bat
```

### Linux

```bash
bash 6_start_image_server.sh
```

Image server runs on:

```text
http://127.0.0.1:6000
```

---

## Step 7 — Start Web UI

### Windows

```bash
7_start_web_ui.bat
```

### Linux

```bash
bash 7_start_web_ui.sh
```

Web interface:

```text
http://127.0.0.1:8080
```

---

# Using the System

## Text Search

Example:

```text
blue denim jacket
```

The system returns semantically similar fashion images.

---

## Image Search

Upload an image through the web interface or API to retrieve visually similar images.

---

# API Endpoints

## Text Search

```http
POST /search_text
```

### Request

```json
{
  "query": "red floral dress",
  "top_k": 5
}
```

---

## Image Search

```http
POST /search
```

Upload JPEG/PNG image file.

---

## Health Check

```http
GET /health
```

---

# Distributed Workflow

1. User submits text/image query
2. Master node encodes query using CLIP
3. Query embedding distributed to workers
4. Workers search local ChromaDB shards
5. Results merged and ranked
6. Final results returned to user

---

# Applications

- AI-powered fashion search
- Semantic image retrieval
- E-commerce recommendation systems
- Distributed vector search systems
- Multi-modal retrieval systems

---

# Future Improvements

- GPU acceleration
- FAISS integration
- Docker deployment
- Kubernetes scaling
- Multi-node cloud deployment
- Real-time streaming search

---

# License

This project is for educational and research purposes.

---

# Author

Created by Manas Mondal
