# 📚 Open-Automator - Ui and Api exetended 

[Docker Image](https://hub.docker.com/r/lordraw/open-automator-streamlit)

## 🎯 Overview

Open-Automator is a complete platform for managing and executing automated workflows with:

- **Streamlit Web UI** (port 8502): Graphical interface for workflow management
- **REST API Server** (port 8503): HTTP API for automated execution
- **Wallet Support**: Secure credential management (plain JSON or encrypted)
- **Multi-platform Docker**: Support for linux/amd64 and linux/arm64

---

## 📡 API Endpoints

### 1. **Workflow Execution** - `/execute`

Executes a specified workflow with optional wallet support.

**Methods**: `GET`, `POST`

#### Parameters

| Parameter | Type | Required | Description |
|-----------|------|----------|-------------|
| `WORKFLOW` | string | ✅ Yes | Workflow file name (e.g., `my_workflow.yaml`) |
| `OA_WALLET_FILE` | string | ❌ No | Path to wallet file |
| `OA_WALLET_PASSWORD` | string | ❌ No | Password for encrypted wallet (if needed) |
| `OA_WALLET_TYPE` | string | ❌ No | Wallet type: `plain` or `encrypted` (default: `plain`) |

#### Response

```json
{
  "success": true,
  "workflow": "example.yaml",
  "message": "Workflow executed successfully",
  "execution_data": {
    "timestamp": "2026-01-02T11:14:00.123456",
    "success": true,
    "results": {
      "task_name": {
        "task_name": "task1",
        "status": "success",
        "duration": 1.234,
        "error": null,
        "timestamp": "2026-01-02T11:14:00.123456"
      }
    },
    "logs": "..."
  },
  "timestamp": "2026-01-02T11:14:00.123456"
}
```

#### Call Examples

**1. Simple GET request**
```bash
curl "http://localhost:8503/execute?WORKFLOW=example.yaml"
```

**2. POST with plain JSON wallet**
```bash
curl -X POST http://localhost:8503/execute \
  -H "Content-Type: application/json" \
  -d '{
    "WORKFLOW": "example.yaml",
    "OA_WALLET_FILE": "/app/data/secrets.json",
    "OA_WALLET_TYPE": "plain"
  }'
```

**3. GET with encrypted wallet**
```bash
curl "http://localhost:8503/execute?WORKFLOW=example.yaml&OA_WALLET_FILE=/app/data/wallet.enc&OA_WALLET_PASSWORD=mypassword&OA_WALLET_TYPE=encrypted"
```

**4. POST with all parameters**
```bash
curl -X POST http://localhost:8503/execute \
  -H "Content-Type: application/json" \
  -d '{
    "WORKFLOW": "production_workflow.yaml",
    "OA_WALLET_FILE": "/app/data/production.enc",
    "OA_WALLET_PASSWORD": "secure_password_123",
    "OA_WALLET_TYPE": "encrypted"
  }'
```

---

### 2. **Health Check** - `/health`

Verifies the API service status.

**Method**: `GET`

#### Response
```json
{
  "status": "ok",
  "service": "open-automator-api",
  "timestamp": "2026-01-02T11:14:00.123456"
}
```

#### Example
```bash
curl http://localhost:8503/health
```

---

### 3. **List Workflows** - `/workflows`

Lists all available workflows in the configured directory.

**Method**: `GET`

#### Response
```json
{
  "workflows": [
    {
      "name": "example.yaml",
      "path": "/app/workflows/example.yaml",
      "tasks": 5
    },
    {
      "name": "backup.yaml",
      "path": "/app/workflows/backup.yaml",
      "tasks": 3
    }
  ],
  "count": 2,
  "path": "/app/workflows"
}
```

#### Example
```bash
curl http://localhost:8503/workflows
```

---

## 🔧 Environment Variables

### General Configuration

| Variable | Default | Description |
|-----------|---------|-------------|
| `OA_LOG_LEVEL` | `INFO` | Logging level: `DEBUG`, `INFO`, `WARNING`, `ERROR` |
| `OA_WORKFLOWS_DIR` | `/app/workflows` | Directory containing workflow YAML files |
| `OA_DATA_DIR` | `/app/data` | Directory for data and wallets |
| `OA_LOGS_DIR` | `/app/logs` | Directory for log files |
| `WORKFLOW_PATH` | `./workflows` | Alternative workflow path |

### Streamlit Configuration

| Variable | Default | Description |
|-----------|---------|-------------|
| `STREAMLIT_SERVER_PORT` | `8502` | Streamlit Web UI port |
| `STREAMLIT_SERVER_ADDRESS` | `0.0.0.0` | Streamlit bind address |

### API Configuration

| Variable | Default | Description |
|-----------|---------|-------------|
| `API_PORT` | `8503` | REST API Server port |
| `API_HOST` | `0.0.0.0` | API Server bind address |

### Wallet Configuration

| Variable | Default | Description |
|-----------|---------|-------------|
| `OA_WALLET_FILE` | *(empty)* | Path to wallet file (plain JSON or .enc) |
| `OA_WALLET_PASSWORD` | *(empty)* | Password for encrypted wallet |
| `OA_WALLET_TYPE` | `plain` | Wallet type: `plain` or `encrypted` |

### Docker Build Configuration

| Variable | Default | Description |
|-----------|---------|-------------|
| `DOCKER_USERNAME` | `lordraw` | Docker Hub username |
| `VERSION` | `2.1.0` | Image version |
| `IMAGE_NAME` | `open-automator-streamlit` | Docker image name |
| `PLATFORMS` | `linux/amd64,linux/arm64` | Target platforms |
| `DOCKERFILE` | `Dockerfile.streamlit` | Path to Dockerfile |

---

## 🐳 Docker

### Multi-Platform Build

**Local build (no push)**
```bash
./buildStreamlit.sh
```

**Build and push to Docker Hub**
```bash
DOCKER_USERNAME=yourusername ./buildStreamlit.sh --push
```

**Build specific version**
```bash
./buildStreamlit.sh --version 2.2.0 --username yourusername --push
```

**Single platform build (fast test)**
```bash
./buildStreamlit.sh --single-platform
```

**Build without cache**
```bash
./buildStreamlit.sh --no-cache
```

### Container Execution

**1. Basic execution**
```bash
docker run -d \
  --name open-automator \
  -p 8502:8502 \
  -p 8503:8503 \
  lordraw/open-automator-streamlit:latest
```

**2. With persistent volumes**
```bash
docker run -d \
  --name open-automator \
  -p 8502:8502 \
  -p 8503:8503 \
  -v $(pwd)/workflows:/app/workflows \
  -v $(pwd)/data:/app/data \
  -v $(pwd)/logs:/app/logs \
  lordraw/open-automator-streamlit:latest
```

**3. With environment variables**
```bash
docker run -d \
  --name open-automator \
  -p 8502:8502 \
  -p 8503:8503 \
  -e OA_LOG_LEVEL=DEBUG \
  -e OA_WALLET_FILE=/app/data/wallet.enc \
  -e OA_WALLET_PASSWORD=mypassword \
  -e OA_WALLET_TYPE=encrypted \
  -v $(pwd)/workflows:/app/workflows \
  -v $(pwd)/data:/app/data \
  lordraw/open-automator-streamlit:latest
```

**4. Docker Compose**
```yaml
version: '3.8'

services:
  open-automator:
    image: lordraw/open-automator-streamlit:latest
    container_name: open-automator
    ports:
      - "8502:8502"  # Streamlit UI
      - "8503:8503"  # REST API
    environment:
      - OA_LOG_LEVEL=INFO
      - OA_WORKFLOWS_DIR=/app/workflows
      - OA_DATA_DIR=/app/data
      - OA_LOGS_DIR=/app/logs
      - OA_WALLET_FILE=/app/data/secrets.json
      - OA_WALLET_TYPE=plain
    volumes:
      - ./workflows:/app/workflows
      - ./data:/app/data
      - ./logs:/app/logs
    restart: unless-stopped
    healthcheck:
      test: ["CMD", "curl", "-f", "http://localhost:8502/_stcore/health", "&&", "curl", "-f", "http://localhost:8503/health"]
      interval: 30s
      timeout: 10s
      retries: 3
      start_period: 5s
```

---

## 🌐 Automated Execution from Web

### Via Streamlit UI (Query Parameters)

The Streamlit interface supports automated execution via URL parameters.

**Syntax**
```
http://localhost:8502/?WORKFLOW=filename.yaml&OA_WALLET_FILE=/path/wallet&OA_WALLET_PASSWORD=pwd
```

**Examples**

**1. Simple workflow without wallet**
```
http://localhost:8502/?WORKFLOW=example.yaml
```

**2. With plain JSON wallet**
```
http://localhost:8502/?WORKFLOW=example.yaml&OA_WALLET_FILE=/app/data/secrets.json
```

**3. With encrypted wallet**
```
http://localhost:8502/?WORKFLOW=prod.yaml&OA_WALLET_FILE=/app/data/prod.enc&OA_WALLET_PASSWORD=mypass&OA_WALLET_TYPE=encrypted
```

**Behavior**:
- The workflow is loaded and executed automatically when the page opens
- Results are displayed in JSON format
- Execution happens only once (no loop)

---

### Via REST API

**Bash script for periodic execution (cron)**
```bash
#!/bin/bash
# execute_workflow.sh

API_URL="http://localhost:8503"
WORKFLOW="daily_backup.yaml"
WALLET_FILE="/app/data/prod.enc"
WALLET_PASSWORD="secure_pass"

response=$(curl -s -X POST "$API_URL/execute" \
  -H "Content-Type: application/json" \
  -d "{
    \"WORKFLOW\": \"$WORKFLOW\",
    \"OA_WALLET_FILE\": \"$WALLET_FILE\",
    \"OA_WALLET_PASSWORD\": \"$WALLET_PASSWORD\",
    \"OA_WALLET_TYPE\": \"encrypted\"
  }")

echo "Response: $response"

# Check success
success=$(echo $response | jq -r '.success')
if [ "$success" = "true" ]; then
  echo "✅ Workflow executed successfully"
  exit 0
else
  echo "❌ Workflow failed"
  exit 1
fi
```

**Crontab for scheduled execution**
```cron
# Run daily at 2:00 AM
0 2 * * * /path/to/execute_workflow.sh >> /var/log/automator.log 2>&1

# Run every hour
0 * * * * /path/to/execute_workflow.sh

# Run every 15 minutes
*/15 * * * * /path/to/execute_workflow.sh
```

---

## 🔐 Wallet Management

### Plain JSON Wallet

Unencrypted JSON file for credentials.

**Creation**
```json
{
  "API_KEY": "api_key_123",
  "DATABASE_URL": "postgresql://user:pass@host/db",
  "SECRET_TOKEN": "secret_token"
}
```

**Usage**
```bash
# Via API
curl -X POST http://localhost:8503/execute \
  -H "Content-Type: application/json" \
  -d '{
    "WORKFLOW": "test.yaml",
    "OA_WALLET_FILE": "/app/data/secrets.json",
    "OA_WALLET_TYPE": "plain"
  }'

# Via Docker
docker run -d \
  -e OA_WALLET_FILE=/app/data/secrets.json \
  -e OA_WALLET_TYPE=plain \
  -v $(pwd)/secrets.json:/app/data/secrets.json \
  lordraw/open-automator-streamlit:latest
```

### Encrypted Wallet (.enc)

Password-encrypted file for maximum security.

**Creation via Streamlit UI**
1. Access http://localhost:8502
2. Go to "🔐 Wallet"
3. Select "Create Wallet"
4. Choose "Encrypted Wallet"
5. Enter password and secrets in JSON format
6. Save

**Usage**
```bash
# Via API
curl -X POST http://localhost:8503/execute \
  -H "Content-Type: application/json" \
  -d '{
    "WORKFLOW": "secure.yaml",
    "OA_WALLET_FILE": "/app/data/production.enc",
    "OA_WALLET_PASSWORD": "strong_password_123",
    "OA_WALLET_TYPE": "encrypted"
  }'

# Via Docker
docker run -d \
  -e OA_WALLET_FILE=/app/data/production.enc \
  -e OA_WALLET_PASSWORD=strong_password_123 \
  -e OA_WALLET_TYPE=encrypted \
  -v $(pwd)/production.enc:/app/data/production.enc \
  lordraw/open-automator-streamlit:latest
```

### Wallet Type Auto-detection

The system automatically detects wallet type:
- File with `.enc` extension → encrypted
- Presence of `OA_WALLET_PASSWORD` → encrypted
- Otherwise → plain

---

## 📝 YAML Workflow Structure

Basic workflow example:

```yaml
- tasks:
  - name: task1
    module: oa-http
    params:
      url: "https://api.example.com/data"
      method: GET
      headers:
        Authorization: "Bearer {{API_TOKEN}}"
    on_success: task2
    on_failure: handle_error
    
  - name: task2
    module: oa-json
    params:
      action: parse
      data: "{{task1.output}}"
    on_success: save_result
    
  - name: save_result
    module: oa-file
    params:
      action: write
      path: "/app/data/result.json"
      content: "{{task2.output}}"
      
  - name: handle_error
    module: oa-log
    params:
      message: "Error occurred: {{task1.error}}"
      level: ERROR
```

**Workflow placeholders**:
- `{{VARIABLE_NAME}}` - Variable from wallet
- `{{task_name.output}}` - Output from previous task
- `{{task_name.error}}` - Error from previous task

---

## 🚀 Complete Quick Start

### 1. Initial setup

```bash
# Clone repository
git clone https://github.com/your-repo/open-automator
cd open-automator

# Create directories
mkdir -p workflows data logs

# Create example workflow
cat > workflows/hello.yaml << 'EOF'
- tasks:
  - name: hello
    module: oa-log
    params:
      message: "Hello from Open-Automator!"
      level: INFO
EOF

# Create plain wallet
cat > data/secrets.json << 'EOF'
{
  "API_KEY": "test_key_123",
  "DB_PASSWORD": "secret_password"
}
EOF
```

### 2. Start with Docker

```bash
docker run -d \
  --name open-automator \
  -p 8502:8502 \
  -p 8503:8503 \
  -v $(pwd)/workflows:/app/workflows \
  -v $(pwd)/data:/app/data \
  -v $(pwd)/logs:/app/logs \
  lordraw/open-automator-streamlit:latest
```

### 3. Test functionality

**Web UI**
```bash
# Open browser
open http://localhost:8502
```

**API Health Check**
```bash
curl http://localhost:8503/health
```

**List workflows**
```bash
curl http://localhost:8503/workflows
```

**Execute workflow**
```bash
curl -X POST http://localhost:8503/execute \
  -H "Content-Type: application/json" \
  -d '{
    "WORKFLOW": "hello.yaml",
    "OA_WALLET_FILE": "/app/data/secrets.json"
  }'
```

---

## 🔍 Troubleshooting

### Check container status
```bash
docker ps
docker logs open-automator
```

### Check ports
```bash
# Streamlit UI
curl http://localhost:8502/_stcore/health

# API Server
curl http://localhost:8503/health
```

### Debug workflow
```bash
# Set DEBUG log level
docker run -d \
  -e OA_LOG_LEVEL=DEBUG \
  ...
  
# View real-time logs
docker logs -f open-automator
```

### Common issues

**1. Port already in use**
```bash
# Change port
docker run -p 8602:8502 -p 8603:8503 ...
```

**2. Wallet not found**
```bash
# Check absolute path in container
docker exec open-automator ls -la /app/data/
```

**3. Workflow not found**
```bash
# Check volume mount
docker exec open-automator ls -la /app/workflows/
```

---

## 📊 Monitoring and Logs

### View application logs
```bash
docker logs open-automator
docker logs -f open-automator  # real-time
docker logs --tail 100 open-automator  # last 100 lines
```

### Structured logs
Logs are saved in `/app/logs` with automatic rotation:
- `automator.log` - General application log
- `api.log` - API server log
- `workflow_YYYYMMDD.log` - Workflow execution logs

### Health checks
```bash
# Container health status
docker inspect open-automator | jq '..State.Health'

# Manual health check
docker exec open-automator curl -f http://localhost:8502/_stcore/health
docker exec open-automator curl -f http://localhost:8503/health
```

---

## 🔗 Additional Resources

### Useful URLs
- Web UI: http://localhost:8502
- API Swagger: http://localhost:8503 (if implemented)
- Health Check UI: http://localhost:8502/_stcore/health
- Health Check API: http://localhost:8503/health

### Ports Used
- `8502`: Streamlit Web UI
- `8503`: REST API Server

### Configuration Files
- `Dockerfile.streamlit`: Docker configuration
- `buildStreamlit.sh`: Multi-platform build script
- `supervisord.conf`: Process management in container
- `.streamlit/config.toml`: Streamlit configuration

---
