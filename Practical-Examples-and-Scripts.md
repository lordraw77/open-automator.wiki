# 🛠️ Practical Examples and Scripts

## 📋 Table of Contents

1. [Automation Scripts](#automation-scripts)
2. [YAML Workflow Examples](#yaml-workflow-examples)
3. [Docker Compose Configurations](#docker-compose-configurations)
4. [Python Scripts for API](#python-scripts-for-api)
5. [Webhooks and Integrations](#webhooks-and-integrations)

---

## 🤖 Automation Scripts

### Bash Script - Scheduled Execution

**auto_execute.sh** - Execute workflow with error handling and notifications

```bash
#!/bin/bash
# Open-Automator - Automated Execution Script

set -e

# Configuration
API_URL="http://localhost:8503"
WORKFLOW_NAME="$1"
WALLET_FILE="${2:-/app/data/secrets.json}"
WALLET_PASSWORD="$3"

log() {
    echo "[$(date '+%Y-%m-%d %H:%M:%S')] $1"
}

# Validation
if [ -z "$WORKFLOW_NAME" ]; then
    echo "Usage: $0 <workflow> [wallet_file] [password]"
    exit 1
fi

log "Starting workflow: $WORKFLOW_NAME"

# Prepare payload
if [ -n "$WALLET_PASSWORD" ]; then
    PAYLOAD='{"WORKFLOW":"'$WORKFLOW_NAME'","OA_WALLET_FILE":"'$WALLET_FILE'","OA_WALLET_PASSWORD":"'$WALLET_PASSWORD'","OA_WALLET_TYPE":"encrypted"}'
else
    PAYLOAD='{"WORKFLOW":"'$WORKFLOW_NAME'","OA_WALLET_FILE":"'$WALLET_FILE'","OA_WALLET_TYPE":"plain"}'
fi

# Execute
RESPONSE=$(curl -s -X POST "$API_URL/execute" -H "Content-Type: application/json" -d "$PAYLOAD")

# Verify
SUCCESS=$(echo "$RESPONSE" | jq -r '.success')
if [ "$SUCCESS" = "true" ]; then
    log "✅ Workflow completed successfully"
    exit 0
else
    log "❌ Workflow failed"
    echo "$RESPONSE" | jq .
    exit 1
fi
```

**Usage**:
```bash
chmod +x auto_execute.sh
./auto_execute.sh my_workflow.yaml
./auto_execute.sh prod.yaml /app/data/wallet.enc mypassword
```

---

## 📄 YAML Workflow Examples

### 1. REST API - Fetch and Parse

```yaml
- api_endpoint: "https://api.example.com"
  
  tasks:
  - name: fetch_data
    module: oa-http
    params:
      url: "{{api_endpoint}}/users"
      method: GET
      headers:
        Authorization: "Bearer {{API_TOKEN}}"
    on_success: parse_response
    on_failure: log_error
    
  - name: parse_response
    module: oa-json
    params:
      action: parse
      data: "{{fetch_data.output}}"
    on_success: save_results
    
  - name: save_results
    module: oa-file
    params:
      action: write
      path: "/app/data/users.json"
      content: "{{parse_response.output}}"
      
  - name: log_error
    module: oa-log
    params:
      message: "Error: {{fetch_data.error}}"
      level: ERROR
```

### 2. Database ETL

```yaml
- db_host: "{{DB_HOST}}"
  
  tasks:
  - name: extract
    module: oa-sql
    params:
      connection:
        host: "{{db_host}}"
        database: "{{DB_NAME}}"
        user: "{{DB_USER}}"
        password: "{{DB_PASSWORD}}"
      query: "SELECT * FROM users WHERE created_at > NOW() - INTERVAL '1 day'"
    on_success: transform
    
  - name: transform
    module: oa-python
    params:
      script: |
        data = {{extract.output}}
        return [{'id': r['id'], 'name': r['name'].upper()} for r in data]
    on_success: load
    
  - name: load
    module: oa-http
    params:
      url: "{{API_ENDPOINT}}/import"
      method: POST
      json:
        data: "{{transform.output}}"
```

### 3. File Processing

```yaml
- input_dir: "/app/data/input"
  
  tasks:
  - name: list_files
    module: oa-file
    params:
      action: list
      path: "{{input_dir}}"
      pattern: "*.csv"
    on_success: process_files
    
  - name: process_files
    module: oa-loop
    params:
      items: "{{list_files.output}}"
      task: process_single_file
      
  - name: process_single_file
    module: oa-csv
    params:
      action: read
      file: "{{item}}"
    on_success: save_output
    
  - name: save_output
    module: oa-file
    params:
      action: write
      path: "/app/data/output/{{item.name}}.json"
      content: "{{process_single_file.output}}"
```

### 4. Monitoring Health Check

```yaml
- tasks:
  - name: check_api
    module: oa-http
    params:
      url: "https://api.myservice.com/health"
      method: GET
      timeout: 10
    on_success: check_database
    on_failure: alert_api_down
    
  - name: check_database
    module: oa-sql
    params:
      connection:
        host: "{{DB_HOST}}"
        database: "postgres"
        user: "{{DB_USER}}"
        password: "{{DB_PASSWORD}}"
      query: "SELECT 1"
    on_success: all_ok
    on_failure: alert_db_down
    
  - name: all_ok
    module: oa-log
    params:
      message: "All systems operational"
      level: INFO
      
  - name: alert_api_down
    module: oa-http
    params:
      url: "{{ALERT_WEBHOOK}}"
      method: POST
      json:
        alert: "API_DOWN"
        timestamp: "{{timestamp}}"
        
  - name: alert_db_down
    module: oa-http
    params:
      url: "{{ALERT_WEBHOOK}}"
      method: POST
      json:
        alert: "DB_DOWN"
        error: "{{check_database.error}}"
```

---

## 🐳 Complete Docker Compose

### Setup with Database and Redis

```yaml
version: '3.8'

services:
  automator:
    image: lordraw/open-automator-streamlit:latest
    container_name: open-automator
    ports:
      - "8502:8502"
      - "8503:8503"
    environment:
      - OA_LOG_LEVEL=INFO
      - OA_WALLET_FILE=/app/data/wallet.enc
      - OA_WALLET_PASSWORD=${WALLET_PASSWORD}
      - DB_HOST=postgres
      - DB_PORT=5432
      - DB_NAME=automator
      - DB_USER=automator
      - DB_PASSWORD=${DB_PASSWORD}
    volumes:
      - ./workflows:/app/workflows
      - ./data:/app/data
      - ./logs:/app/logs
    depends_on:
      - postgres
      - redis
    restart: unless-stopped

  postgres:
    image: postgres:15-alpine
    container_name: automator-postgres
    environment:
      - POSTGRES_DB=automator
      - POSTGRES_USER=automator
      - POSTGRES_PASSWORD=${DB_PASSWORD}
    volumes:
      - postgres_data:/var/lib/postgresql/data
    healthcheck:
      test: ["CMD-SHELL", "pg_isready -U automator"]
      interval: 10s

  redis:
    image: redis:7-alpine
    container_name: automator-redis
    volumes:
      - redis_data:/data
    command: redis-server --appendonly yes

volumes:
  postgres_data:
  redis_data:
```

**.env**:
```env
DB_PASSWORD=secure_db_password
WALLET_PASSWORD=secure_wallet_password
TZ=Europe/Rome
```

**Startup**:
```bash
docker-compose up -d
docker-compose logs -f
```

---

## 🐍 Python Script - API Client

```python
#!/usr/bin/env python3
import requests
import json
import sys
from typing import Dict, Any

class WorkflowClient:
    def __init__(self, api_url: str = "http://localhost:8503"):
        self.api_url = api_url.rstrip('/')
        self.session = requests.Session()
    
    def execute_workflow(
        self,
        workflow_name: str,
        wallet_file: str = None,
        wallet_password: str = None
    ) -> Dict[str, Any]:
        payload = {'WORKFLOW': workflow_name}
        
        if wallet_file:
            payload['OA_WALLET_FILE'] = wallet_file
            payload['OA_WALLET_TYPE'] = 'encrypted' if wallet_password else 'plain'
            
        if wallet_password:
            payload['OA_WALLET_PASSWORD'] = wallet_password
        
        response = self.session.post(
            f"{self.api_url}/execute",
            json=payload,
            timeout=300
        )
        
        return response.json()
    
    def list_workflows(self) -> Dict[str, Any]:
        response = self.session.get(f"{self.api_url}/workflows")
        return response.json()
    
    def health_check(self) -> bool:
        try:
            response = self.session.get(f"{self.api_url}/health", timeout=5)
            return response.status_code == 200
        except:
            return False

# Usage
if __name__ == '__main__':
    if len(sys.argv) < 2:
        print("Usage: python client.py <workflow> [wallet] [password]")
        sys.exit(1)
    
    client = WorkflowClient()
    result = client.execute_workflow(
        workflow_name=sys.argv,
        wallet_file=sys.argv if len(sys.argv) > 2 else None,
        wallet_password=sys.argv if len(sys.argv) > 3 else None
    )
    
    print(json.dumps(result, indent=2))
    sys.exit(0 if result.get('success') else 1)
```

**Usage**:
```bash
pip install requests
python client.py my_workflow.yaml
python client.py secure.yaml /app/data/wallet.enc mypassword
```

---

## 🔔 Slack Webhook Integration

```yaml
- slack_webhook: "{{SLACK_WEBHOOK_URL}}"
  
  tasks:
  - name: main_task
    module: oa-http
    params:
      url: "https://api.example.com/data"
    on_success: notify_success
    on_failure: notify_failure
    
  - name: notify_success
    module: oa-http
    params:
      url: "{{slack_webhook}}"
      method: POST
      json:
        text: "✅ Workflow completed"
        blocks:
          - type: section
            text:
              type: mrkdwn
              text: "*Status*: Success\\n*Time*: {{timestamp}}"
    
  - name: notify_failure
    module: oa-http
    params:
      url: "{{slack_webhook}}"
      method: POST
      json:
        text: "❌ Workflow failed"
        blocks:
          - type: section
            text:
              type: mrkdwn
              text: "*Error*: {{main_task.error}}"
```

---

## 🧪 Test Script

```bash
#!/bin/bash
# test_automator.sh

API_URL="http://localhost:8503"

echo "Testing health..."
curl -s "$API_URL/health" | jq .

echo "\\nTesting list workflows..."
curl -s "$API_URL/workflows" | jq .

echo "\\nTesting workflow execution..."
curl -s -X POST "$API_URL/execute" \
  -H "Content-Type: application/json" \
  -d '{"WORKFLOW": "test.yaml"}' | jq .
```
