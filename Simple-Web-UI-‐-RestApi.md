

# 📘 Simple Web UI  - RestApi
[Docker Image](https://hub.docker.com/r/lordraw/open-automator-fastapi)


## 📋 Table of Contents

- [Introduction](#introduction)
- [Architecture](#architecture)
- [Configuration](#configuration)
  - [Environment Variables](#environment-variables)
- [Installation](#installation)
  - [Docker](#docker)
  - [Build Script](#build-script)
- [API Reference](#api-reference)
  - [Health & Status](#health--status)
  - [Wallet Management](#wallet-management)
  - [Workflow Management](#workflow-management)
  - [WebSocket](#websocket)
- [Usage Examples](#usage-examples)
- [Troubleshooting](#troubleshooting)

***

## 🎯 Introduction

**Open-Automator Web UI** is a FastAPI application that provides a REST interface for executing and managing automation workflows. It includes wallet management features for credential security and WebSocket support for real-time updates.

### Key Features

- 🚀 REST API for workflow management
- 💼 Wallet management system (encrypted and plain text)
- 🔄 Real-time updates via WebSocket
- 🐳 Multi-platform Docker support (amd64, arm64)
- 🔒 Configurable CORS
- 📊 Integrated HTML dashboard
- ⚡ Configurable job concurrency management

***

## 🏗️ Architecture

```
open-automator/
├── oa-webui.py           # Main FastAPI application
├── Dockerfile.fastapi    # Dockerfile for containerization
├── buildFastapi.sh       # Multi-platform build script
├── dashboard.html        # Web dashboard
├── workflows/            # YAML workflows directory
├── data/                 # Data directory
└── logs/                 # Logs directory
```

***

## ⚙️ Configuration

### Environment Variables

#### Server Configuration

| Variable | Type | Default | Description |
|----------|------|---------|-------------|
| `FASTAPI_HOST` | string | `0.0.0.0` | Server listening host  |
| `FASTAPI_PORT` | integer | `8000` | FastAPI server port  |

#### Security Configuration

| Variable | Type | Default | Description |
|----------|------|---------|-------------|
| `API_KEY` | string | `None` | API Key for authentication (optional)  |
| `JWT_SECRET` | string | `None` | Secret for JWT tokens (optional)  |

#### Wallet Configuration

| Variable | Type | Default | Description |
|----------|------|---------|-------------|
| `OA_WALLET_FILE` | string | `None` | Wallet file path  |
| `OA_WALLET_PASSWORD` | string | `None` | Password for encrypted wallet (optional)  |

**Note:** If `OA_WALLET_PASSWORD` is not set, the wallet is loaded in plain text mode.

#### Directory Configuration

| Variable | Type | Default | Description |
|----------|------|---------|-------------|
| `OA_WORKFLOWS_DIR` | string | `./workflows` | Directory containing YAML workflows  |
| `OA_DATA_DIR` | string | `./data` | Application data directory  |
| `OA_LOGS_DIR` | string | `./logs` | Log files directory  |

#### Job Configuration

| Variable | Type | Default | Description |
|----------|------|---------|-------------|
| `MAX_CONCURRENT_JOBS` | integer | `5` | Maximum number of concurrent jobs  |
| `JOB_TIMEOUT_SECONDS` | integer | `3600` | Job execution timeout in seconds  |

#### CORS Configuration

| Variable | Type | Default | Description |
|----------|------|---------|-------------|
| `ENABLE_CORS` | boolean | `true` | Enable/disable CORS  |
| `CORS_ORIGINS` | string | `*` | Allowed origins (comma-separated)  |

**Example:** `CORS_ORIGINS=http://localhost:3000,https://mydomain.com`

#### Logging Configuration

| Variable | Type | Default | Description |
|----------|------|---------|-------------|
| `OA_LOG_LEVEL` | string | `INFO` | Log level (DEBUG, INFO, WARNING, ERROR)  |

***

## 🐳 Installation

### Docker

#### Dockerfile.fastapi

The Dockerfile uses Python 3.12 slim-bookworm and includes:

**Base Image:** `python:3.12-slim-bookworm`

**System Dependencies:**
- curl
- git
- openssh-client
- postgresql-client
- ca-certificates
- build-essential

**Structure:**
- User: `automator` (UID 1000)
- Workdir: `/app`
- Port: `8000`
- Healthcheck: `http://localhost:8000/health` (every 30s)

#### Quick Start Execution

```bash
# Basic build
docker build -f Dockerfile.fastapi -t open-automator-fastapi .

# Run with minimal configuration
docker run -p 8000:8000 open-automator-fastapi

# Run with persistent volumes
docker run -p 8000:8000 \
  -v $(pwd)/workflows:/app/workflows \
  -v $(pwd)/data:/app/data \
  -v $(pwd)/logs:/app/logs \
  open-automator-fastapi

# Run with environment variables
docker run -p 8000:8000 \
  -e OA_WALLET_FILE=/app/data/wallet.json \
  -e OA_WALLET_PASSWORD=mysecret \
  -e MAX_CONCURRENT_JOBS=10 \
  -v $(pwd)/workflows:/app/workflows \
  -v $(pwd)/data:/app/data \
  open-automator-fastapi
```

***

### Build Script

#### buildFastapi.sh

Bash script for multi-platform build and push to Docker Hub.

**Features:**
- Multi-architecture build (linux/amd64, linux/arm64)
- Automatic push to Docker Hub
- Semantic version tagging
- Configurable build cache
- Docker Buildx builder support

#### Script Options

| Option | Description |
|--------|-------------|
| `--help` | Show help message |
| `--push` | Push to Docker Hub after build |
| `--version VERSION` | Set image version (default: 2.1.0)  |
| `--username USERNAME` | Docker Hub username |
| `--platforms PLATFORMS` | Target platforms (default: linux/amd64,linux/arm64) |
| `--single-platform` | Build only for current platform (fast testing) |
| `--no-cache` | Build without cache |

#### Script Environment Variables

| Variable | Default | Description |
|----------|---------|-------------|
| `DOCKER_USERNAME` | - | Docker Hub username  |
| `VERSION` | `2.1.0` | Image version  |
| `IMAGE_NAME` | `open-automator-fastapi` | Base image name  |
| `PLATFORMS` | `linux/amd64,linux/arm64` | Target platforms  |
| `DOCKERFILE` | `Dockerfile.fastapi` | Dockerfile path  |

#### Created Tags

For version `1.2.3`, the following tags are created:
- `USERNAME/open-automator-fastapi:1.2.3` (full version)
- `USERNAME/open-automator-fastapi:1.2` (major.minor)
- `USERNAME/open-automator-fastapi:1` (major)
- `USERNAME/open-automator-fastapi:latest`

#### Script Usage Examples

```bash
# Multi-platform local build (no push)
./buildFastapi.sh

# Build and push to Docker Hub
DOCKER_USERNAME=myuser ./buildFastapi.sh --push

# Build specific version and push
./buildFastapi.sh --version 1.2.3 --username myuser --push

# Fast build for testing (current platform only)
./buildFastapi.sh --single-platform

# Build without cache
./buildFastapi.sh --no-cache

# Build with specific platform
./buildFastapi.sh --platforms linux/arm64
```

***

## 📡 API Reference

Base URL: `http://localhost:8000`

### Health & Status

#### `GET /`
Serves the HTML dashboard

**Response:** HTML Dashboard

***

#### `GET /health`
Health check endpoint for monitoring

**Response:**
```json
{
  "status": "healthy",
  "timestamp": "2026-01-02T10:30:00",
  "version": "1.1.0"
}
```

**Status Codes:**
- `200`: Service operational
- `503`: Service unavailable

***

### Wallet Management

#### `GET /api/wallet/status`
Returns current wallet status

**Response:**
```json
{
  "loaded": true,
  "file": "/app/data/wallet.json",
  "encrypted": true,
  "secrets_count": 5
}
```

**Status Codes:**
- `200`: Success

***

#### `POST /api/wallet/load`
Loads a wallet from file

**Request Body:**
```json
{
  "file_path": "/app/data/wallet.json",
  "password": "optional_password"
}
```

**Response:**
```json
{
  "success": true,
  "message": "Wallet loaded successfully",
  "secrets_count": 5,
  "encrypted": true
}
```

**Status Codes:**
- `200`: Wallet loaded
- `400`: Parameter error
- `404`: File not found
- `500`: Loading error

***

#### `POST /api/wallet/create`
Creates a new wallet

**Request Body:**
```json
{
  "file_path": "/app/data/new_wallet.json",
  "password": "optional_password"
}
```

**Response:**
```json
{
  "success": true,
  "message": "Wallet created successfully",
  "file": "/app/data/new_wallet.json",
  "encrypted": true
}
```

**Status Codes:**
- `200`: Wallet created
- `400`: File already exists or invalid parameters
- `500`: Creation error

***

#### `GET /api/wallet/secrets`
Lists all secret names in wallet (without values)

**Response:**
```json
{
  "secrets": ["api_key", "db_password", "smtp_user", "smtp_pass"]
}
```

**Status Codes:**
- `200`: Success
- `404`: Wallet not loaded

***

#### `POST /api/wallet/secret/add`
Adds a secret to the wallet

**Request Body:**
```json
{
  "key": "api_key",
  "value": "secret_value_here"
}
```

**Response:**
```json
{
  "success": true,
  "message": "Secret added successfully",
  "key": "api_key"
}
```

**Status Codes:**
- `200`: Secret added
- `400`: Missing parameters
- `404`: Wallet not loaded
- `500`: Save error

***

#### `POST /api/wallet/secret/delete`
Removes a secret from the wallet

**Request Body:**
```json
{
  "key": "api_key"
}
```

**Response:**
```json
{
  "success": true,
  "message": "Secret deleted successfully",
  "key": "api_key"
}
```

**Status Codes:**
- `200`: Secret removed
- `400`: Missing parameters
- `404`: Wallet not loaded or secret not found
- `500`: Save error

***

#### `POST /api/wallet/unload`
Unloads the wallet from memory

**Response:**
```json
{
  "success": true,
  "message": "Wallet unloaded successfully"
}
```

**Status Codes:**
- `200`: Wallet unloaded
- `404`: No wallet loaded

***

### Workflow Management

#### `POST /api/workflows/upload`
Uploads a new workflow from YAML file

**Request:**
- Content-Type: `multipart/form-data`
- Form Fields:
  - `file`: YAML workflow file
  - `workflow_id` (optional): Custom workflow ID

**Response:**
```json
{
  "success": true,
  "workflow_id": "my_workflow",
  "message": "Workflow uploaded successfully"
}
```

**Status Codes:**
- `200`: Workflow loaded
- `400`: Invalid file or YAML parsing error
- `500`: Save error

***

#### `GET /api/workflows`
Lists all loaded workflows

**Response:**
```json
{
  "workflows": [
    {
      "id": "workflow1",
      "status": "loaded",
      "created_at": "2026-01-02T09:00:00",
      "last_execution": "2026-01-02T10:30:00"
    },
    {
      "id": "workflow2",
      "status": "loaded",
      "created_at": "2026-01-01T15:20:00",
      "last_execution": null
    }
  ],
  "count": 2
}
```

**Status Codes:**
- `200`: Success

***

#### `GET /api/workflows/{workflow_id}`
Retrieves details of a specific workflow

**Path Parameters:**
- `workflow_id`: Workflow ID

**Response:**
```json
{
  "id": "workflow1",
  "content": {
    "name": "My Workflow",
    "description": "Workflow description",
    "tasks": [...]
  },
  "status": "loaded",
  "created_at": "2026-01-02T09:00:00",
  "last_execution": "2026-01-02T10:30:00"
}
```

**Status Codes:**
- `200`: Workflow found
- `404`: Workflow not found

***

#### `POST /api/workflows/{workflow_id}/execute`
Executes a workflow

**Path Parameters:**
- `workflow_id`: Workflow ID to execute

**Request Body (optional):**
```json
{
  "inputs": {
    "param1": "value1",
    "param2": "value2"
  },
  "async": true
}
```

**Response (Async Mode):**
```json
{
  "success": true,
  "workflow_id": "workflow1",
  "execution_id": "exec_12345",
  "message": "Workflow execution started",
  "async": true
}
```

**Response (Sync Mode):**
```json
{
  "success": true,
  "workflow_id": "workflow1",
  "execution_id": "exec_12345",
  "results": {
    "task1": {"status": "completed", "output": "..."},
    "task2": {"status": "completed", "output": "..."}
  },
  "status": "completed",
  "duration": 5.23
}
```

**Status Codes:**
- `200`: Execution completed or started
- `404`: Workflow not found
- `429`: Too many concurrent jobs (MAX_CONCURRENT_JOBS limit)
- `500`: Execution error

***

#### `GET /api/workflows/{workflow_id}/graph`
Retrieves workflow dependency graph

**Path Parameters:**
- `workflow_id`: Workflow ID

**Response:**
```json
{
  "workflow_id": "workflow1",
  "graph": {
    "nodes": [
      {"id": "task1", "type": "http", "label": "HTTP Request"},
      {"id": "task2", "type": "python", "label": "Process Data"}
    ],
    "edges": [
      {"from": "task1", "to": "task2"}
    ]
  }
}
```

**Status Codes:**
- `200`: Graph generated
- `404`: Workflow not found
- `500`: Graph generation error

***

#### `GET /api/workflows/{workflow_id}/status`
Retrieves current workflow execution status

**Path Parameters:**
- `workflow_id`: Workflow ID

**Response:**
```json
{
  "workflow_id": "workflow1",
  "status": "running",
  "current_task": "task2",
  "completed_tasks": ["task1"],
  "pending_tasks": ["task3", "task4"],
  "started_at": "2026-01-02T10:30:00",
  "elapsed_time": 12.5
}
```

**Status Codes:**
- `200`: Status retrieved
- `404`: Workflow not found or not running

***

#### `GET /api/workflows/{workflow_id}/results`
Retrieves last workflow execution results

**Path Parameters:**
- `workflow_id`: Workflow ID

**Query Parameters:**
- `execution_id` (optional): Specific execution ID

**Response:**
```json
{
  "workflow_id": "workflow1",
  "execution_id": "exec_12345",
  "status": "completed",
  "results": {
    "task1": {
      "status": "completed",
      "output": "Task 1 output",
      "duration": 2.3,
      "timestamp": "2026-01-02T10:30:02"
    },
    "task2": {
      "status": "completed",
      "output": "Task 2 output",
      "duration": 3.1,
      "timestamp": "2026-01-02T10:30:05"
    }
  },
  "total_duration": 5.4,
  "completed_at": "2026-01-02T10:30:05"
}
```

**Status Codes:**
- `200`: Results found
- `404`: Workflow or execution not found

***

### WebSocket

#### `WS /ws/{workflow_id}`
WebSocket connection for real-time workflow execution updates

**Path Parameters:**
- `workflow_id`: Workflow ID

**Messages Received (Server -> Client):**

```json
{
  "type": "task_started",
  "task_id": "task1",
  "timestamp": "2026-01-02T10:30:00"
}
```

```json
{
  "type": "task_completed",
  "task_id": "task1",
  "status": "success",
  "output": "Task output",
  "duration": 2.3,
  "timestamp": "2026-01-02T10:30:02"
}
```

```json
{
  "type": "task_failed",
  "task_id": "task2",
  "error": "Error message",
  "timestamp": "2026-01-02T10:30:03"
}
```

```json
{
  "type": "workflow_completed",
  "status": "completed",
  "duration": 5.4,
  "timestamp": "2026-01-02T10:30:05"
}
```

**Connection:**
```javascript
const ws = new WebSocket('ws://localhost:8000/ws/workflow1');

ws.onmessage = (event) => {
  const data = JSON.parse(event.data);
  console.log('Update:', data);
};

ws.onerror = (error) => {
  console.error('WebSocket error:', error);
};

ws.onclose = () => {
  console.log('WebSocket closed');
};
```

***

## 💡 Usage Examples

### Scenario 1: Complete Docker Setup

```bash
# 1. Create directories
mkdir -p workflows data logs

# 2. Create sample workflow
cat > workflows/hello.yaml << EOF
name: Hello Workflow
description: Simple test workflow
tasks:
  - id: greet
    type: python
    code: |
      print("Hello from Open-Automator!")
      return {"message": "Success"}
EOF

# 3. Build image
docker build -f Dockerfile.fastapi -t oa-fastapi .

# 4. Run with volumes
docker run -d \
  --name open-automator \
  -p 8000:8000 \
  -v $(pwd)/workflows:/app/workflows \
  -v $(pwd)/data:/app/data \
  -v $(pwd)/logs:/app/logs \
  -e MAX_CONCURRENT_JOBS=10 \
  oa-fastapi

# 5. Check health
curl http://localhost:8000/health

# 6. List workflows
curl http://localhost:8000/api/workflows

# 7. Execute workflow
curl -X POST http://localhost:8000/api/workflows/hello/execute
```

***

### Scenario 2: Wallet Management

```bash
# 1. Create encrypted wallet
curl -X POST http://localhost:8000/api/wallet/create \
  -H "Content-Type: application/json" \
  -d '{
    "file_path": "/app/data/secure_wallet.json",
    "password": "my_secure_password"
  }'

# 2. Add secret
curl -X POST http://localhost:8000/api/wallet/secret/add \
  -H "Content-Type: application/json" \
  -d '{
    "key": "api_key",
    "value": "sk-1234567890abcdef"
  }'

# 3. Add another secret
curl -X POST http://localhost:8000/api/wallet/secret/add \
  -H "Content-Type: application/json" \
  -d '{
    "key": "db_password",
    "value": "super_secret_db_pass"
  }'

# 4. List secrets (keys only)
curl http://localhost:8000/api/wallet/secrets

# 5. Check wallet status
curl http://localhost:8000/api/wallet/status
```


***
