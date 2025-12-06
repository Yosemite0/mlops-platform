# Mini-MLOps Platform

A lightweight, microservices-based MLOps platform that demonstrates key concepts in machine learning operations including model versioning, deployment automation, load balancing, and centralized logging.

## Overview

This project implements a complete MLOps pipeline with the following capabilities:
- **Model Registry & Versioning**: Track and version ML models using Git and Git LFS
- **Automated Deployment**: Deploy models to inference servers via VM provisioning
- **Load Balancing**: Distribute requests across multiple model instances
- **Centralized Logging**: Collect and aggregate logs from all services via Kafka
- **Service Discovery**: Dynamic registration and discovery of deployed services
- **Web Interface**: User-friendly interface for model upload and deployment management

### Core Services

1. **Registry Service** (`registry/`)
   - Registers and tracks all applications, servers, and deployments
   - Provides service discovery endpoints
   - Maintains server utilization information

2. **Repository Service** (`repository/`)
   - Manages model versioning using Git and Git LFS
   - Handles model uploads and version tagging
   - Stores models in a versioned repository

3. **Server Lifecycle Manager** (`server_lifecycle_manager/`)
   - Provisions VMs using Vagrant
   - Deploys agents on VMs for model serving
   - Manages inference and webapp server lifecycle

4. **Load Balancer** (`load_balancer/`)
   - Implements round-robin load balancing
   - Routes requests to available inference/webapp servers
   - Dynamically discovers server endpoints from registry

5. **Logging Service** (`logging/`)
   - Consumes logs from Kafka topics
   - Provides centralized log aggregation
   - Stores and retrieves logs for debugging

6. **Frontend** (`frontend/`)
   - Web interface for model upload
   - Deployment management dashboard
   - View deployed models and their status

## Getting Started

### Prerequisites

- Python 3.8+
- Vagrant & VirtualBox (for VM provisioning)
- Apache Kafka
- Git & Git LFS
- NFS server (for shared model storage)

### Installation

1. **Clone the repository**
   ```bash
   git clone https://github.com/Yosemite0/mlops-platform.git
   cd mlops-platform
   ```

2. **Install dependencies**
   ```bash
   pip install flask kafka-python gitpython requests
   ```

3. **Set up Kafka**
   ```bash
   # Start Zookeeper
   bin/zookeeper-server-start.sh config/zookeeper.properties
   
   # Start Kafka
   bin/kafka-server-start.sh config/server.properties
   ```

4. **Configure NFS (optional, for multi-VM deployments)**
   ```bash
   # Set up NFS server for shared model storage
   # Update paths in server_lifecycle_manager/shared/Vagrantfile
   ```

### Running the Platform

Start all services using the provided script:

```bash
python run_server.py
```

This will start:
- Registry Service (port 5001)
- Repository Service (port 5002)
- Server Lifecycle Manager (port 5003)
- Load Balancer (port 5004)
- Logging Service (port 5005)
- Frontend (port 5000)

Access the web interface at: `http://localhost:5000`

## Usage

### 1. Upload a Model

Navigate to the frontend (`http://localhost:5000`) and upload your model:
- Select model file(s)
- Provide application name and version
- Upload to the repository

### 2. Deploy a Model

Go to the deployment page (`http://localhost:5000/deploy.html`):
- Select application name and version
- Choose number of instances (inference + webapp)
- Click "Deploy"

The platform will:
- Provision VMs via Vagrant
- Deploy agents on VMs
- Start inference and webapp servers
- Register endpoints in the service registry

### 3. Access Deployed Models

View deployed models at `http://localhost:5000/deployed.html`:
- See all running instances
- Get inference endpoints
- Monitor deployment status

### 4. Make Predictions

Send requests through the load balancer:
```bash
curl -X POST http://localhost:5004/infer/<app_name>/<version> \
  -H "Content-Type: application/json" \
  -d '{"data": [...]}'
```

## 🔧 Configuration

Each service has a `descriptor.json` file for configuration:

```json
{
  "name": "service-name",
  "type": "service-type",
  "host": "localhost",
  "port": 5001,
  "kafka_topic": "topic-name"
}
```

## 📁 Project Structure

```
mini-MLops/
├── frontend/             # Web interface
│   ├── app.py            # Flask app for UI
│   ├── index.html        # Model upload page
│   ├── deploy.html       # Deployment page
│   └── deployed.html     # View deployed models
├── registry/             # Service registry
│   └── app.py
├── repository/           # Model versioning
│   └── app.py
├── server_lifecycle_manager/  # VM & deployment management
│   ├── app.py
│   └── shared/
│       ├── agent.py      # Agent deployed on VMs
│       ├── inference_server.py
│       ├── webapp_server.py
│       └── Vagrantfile
├── load_balancer/        # Request routing
│   └── app.py
├── logging/              # Centralized logging
│   └── app.py
├── server_runtime/       # Service startup scripts
└── run_server.py         # Main entry point
```

## 🔍 Key Features

### Model Versioning
- Git-based version control
- Git LFS for large model files
- Semantic versioning (app_name_version format)

### Automated Deployment
- Infrastructure as Code with Vagrant
- Automatic agent deployment
- Multi-instance deployment support

### Load Balancing
- Round-robin algorithm
- Dynamic server discovery
- Health checking via registry


### Service Discovery
- Centralized registry for all services
- Dynamic endpoint resolution
- Underutilized server tracking

## 🛠️ Technology Stack

- **Backend**: Python, Flask
- **Message Queue**: Apache Kafka
- **Version Control**: Git, Git LFS
- **Virtualization**: Vagrant, VirtualBox
- **Storage**: NFS (shared), Local filesystem
- **Frontend**: HTML, CSS, JavaScript

## 🎓 Educational Purpose

This project demonstrates:
- Microservices architecture
- Event-driven systems
- Model lifecycle management
- Infrastructure automation
- Distributed systems concepts
- MLOps best practices

## 📝 Notes

- This is a "mini" platform designed for learning and demonstration
- Not recommended for production use without additional security and scalability enhancements
- Designed to run on a single machine or small cluster
- See `notes.md` for development notes and design decisions

## 🤝 Contributing

This is an educational project. Feel free to:
- Fork the repository
- Submit pull requests
- Report issues
- Suggest improvements

## 📄 License

This project is available for educational purposes.

## 👥 Authors

Developed as part of coursework on Internals of Application Servers at IIIT.
## 👥 Contributors

- Ayush Rawal (2024201036)
- Priyanshu Sharma (2024201046)
- Eswar Chandra Balla (2024201017)
- Dhanush Devireddy (2024201028)
- Mayank Gobhind (2024201033)
- Abhinav Chauhan (2024201052)
- Yash Chordia (2024201029)
- Yash Bharatiya (2024201020)


---

**Note**: This platform implements core MLOps concepts in a simplified manner. For production deployments, consider enterprise solutions like MLflow, Kubeflow, or SageMaker.
