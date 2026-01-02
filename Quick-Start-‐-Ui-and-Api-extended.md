
## 🚀 Quick Start - Ui and Api extended

### Docker Startup
```bash
docker run -d \
  --name open-automator \
  -p 8502:8502 \
  -p 8503:8503 \
  -v $(pwd)/workflows:/app/workflows \
  -v $(pwd)/data:/app/data \
  lordraw/open-automator-streamlit:latest
```

### Access
- Web UI: http://localhost:8502
- REST API: http://localhost:8503
- Health: http://localhost:8503/health

### Workflow Execution
```bash
curl -X POST http://localhost:8503/execute \
  -H "Content-Type: application/json" \
  -d '{"WORKFLOW": "my_workflow.yaml"}'
```

## 📚 API Endpoints

| Endpoint | Method | Description |
|----------|--------|-------------|
| `/execute` | POST | Execute workflow |
| `/health` | GET | Health check |
| `/workflows` | GET | List workflows |

## 🔧 Main Variables

| Variable | Default | Description |
|-----------|---------|-------------|
| `OA_WALLET_FILE` | - | Wallet path |
| `OA_WALLET_PASSWORD` | - | Wallet password |
| `OA_LOG_LEVEL` | INFO | Log level |
| `WORKFLOW_PATH` | ./workflows | Workflows dir |

## 🐳 Ports

- `8502` - Streamlit Web UI
- `8503` - REST API Server

## 📞 Support

Version: 2.1.0  
Maintainer: Open-Automator Team