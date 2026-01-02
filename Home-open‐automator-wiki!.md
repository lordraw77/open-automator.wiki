
# Open Automator - Project Overview

## Introduction

**Open Automator** is a powerful workflow automation system designed to orchestrate complex task sequences with secure secret management and multiple execution interfaces [file:12][file:4][file:6]. The project enables users to define workflows in YAML format and execute them through CLI, REST API, or web interfaces [file:9][file:4].

## Core Features

### Workflow Engine
- **YAML-based workflow definition**: Define complex automation workflows using simple YAML syntax [file:12]
- **Task sequencing with branching**: Support for conditional execution paths (`on_success`, `on_failure`) [file:12]
- **Data propagation**: Automatic passing of outputs between sequential tasks [file:12]
- **Workflow context**: Shared state management across all tasks in a workflow [file:12]
- **Task status tracking**: Monitor execution status (pending, running, success, failed, skipped) [file:12]

### Security & Secret Management
- **Encrypted wallet support**: AES-256-GCM encryption for sensitive credentials [file:1]
- **Plain wallet support**: JSON-based wallet for non-sensitive environments [file:1]
- **Placeholder resolution**: Automatic injection of secrets into workflow parameters using `${WALLET:key}`, `${ENV:var}`, and `${VAULT:key}` syntax [file:10]
- **Master password protection**: Secure access to encrypted wallets [file:1]

### Multiple Interfaces

#### Command Line Interface (CLI)
- Direct workflow execution from terminal [file:12]
- Dry-run mode for workflow validation [file:12]
- Comprehensive logging and debugging options [file:12]

#### REST API Server (FastAPI/Flask)
- **FastAPI-based Web UI**: Modern async API with OpenAPI documentation [file:6]
- **Flask-based API Server**: Lightweight REST API for workflow execution [file:4]
- HTTP endpoints for workflow execution, listing, and monitoring [file:4][file:6]
- WebSocket support for real-time execution updates [file:6]
- Health check and metrics endpoints [file:4][file:6]

#### Web Dashboard (Streamlit)
- Interactive web interface for workflow management [file:9]
- Visual workflow graph representation using Mermaid diagrams [file:9]
- Real-time execution monitoring with status updates [file:9]
- Integrated wallet management UI [file:9]
- Auto-execution via query parameters [file:9]

## Architecture

### Components

```
open-automator/
├── automator.py          # Core workflow engine
├── wallet.py             # Secret management system
├── oacommon.py           # Common utilities and helpers
├── api_server.py         # Flask REST API server
├── oa-webui.py          # FastAPI Web UI server
├── streamlit_app.py      # Streamlit dashboard
├── oaworkflow.py         # Workflow utilities
├── taskstore.py          # Task result storage
├── logger_config.py      # Centralized logging configuration
└── modules/              # Custom task modules directory
```

### Docker Support

The project includes Docker configurations for containerized deployment [file:13][file:14][file:17][file:18]:

- **Dockerfile.fastapi**: FastAPI web UI container [file:13]
- **Dockerfile.wallet**: Wallet management container [file:14]
- **Dockerfile.streamlit**: Streamlit dashboard container [file:17]
- **Dockerfile.shell**: CLI execution container [file:18]

Build scripts are provided for each component [file:2][file:3][file:15][file:16].

## Workflow Definition

Workflows are defined in YAML format with the following structure:

```yaml
- tasks:
  - name: task_name
    module: module_name
    function: function_name
    on_success: next_task
    on_failure: error_handler
    params:
      param1: value1
      secret: ${WALLET:api_key}
```

### Task Execution Flow
1. Workflow engine identifies entry point (first unreferenced task) [file:12]
2. Tasks execute sequentially with conditional branching [file:12]
3. Output from previous task is automatically injected into next task [file:12]
4. Workflow context maintains state and results across all tasks [file:12]
5. Execution continues until reaching 'end' marker or terminal task [file:12]

## Technology Stack

- **Language**: Python 3.12+ [file:13][file:17][file:18]
- **Web Frameworks**: FastAPI, Flask, Streamlit [file:4][file:6][file:9]
- **Data Format**: YAML for workflows, JSON for wallets [file:12][file:1]
- **Encryption**: Cryptography library (AES-256-GCM) [file:1]
- **Logging**: Structured logging with file and console outputs [file:21]
- **Testing**: pytest framework [file:8][file:20]
- **Containerization**: Docker [file:13][file:14][file:17][file:18]

## Key Capabilities

### Data Propagation
- Automatic output passing between tasks [file:12]
- Access to previous task output via `workflow_context` [file:12]
- Global variables shared across workflow execution [file:12]

### Logging & Monitoring
- Multi-level logging (DEBUG, INFO, WARNING, ERROR, CRITICAL) [file:21]
- Separate log files for different components [file:21]
- Real-time log streaming via WebSocket [file:6]
- Execution time tracking for each task [file:12]

### Extensibility
- Custom module support via `modules/` directory [file:12]
- Plugin architecture for task implementations [file:12]
- Common utilities library for task development [file:10]

## Configuration

### Environment Variables

**Wallet Configuration**:
- `OA_WALLET_FILE`: Path to wallet file (encrypted or plain)
- `OA_WALLET_PASSWORD`: Master password for encrypted wallets
- `OA_WALLET_TYPE`: Wallet type (`encrypted` or `plain`)

**API Server Configuration**:
- `API_PORT`: API server port (default: 8503)
- `API_HOST`: API server host (default: 0.0.0.0)
- `WORKFLOW_PATH`: Directory containing workflow files

**FastAPI Web UI Configuration**:
- `FASTAPI_PORT`: FastAPI server port (default: 8000)
- `FASTAPI_HOST`: FastAPI server host (default: 0.0.0.0)
- `MAX_CONCURRENT_JOBS`: Maximum concurrent workflow executions (default: 5)
- `ENABLE_CORS`: Enable CORS middleware (default: true)

**Logging Configuration**:
- `LOG_DIR`: Directory for log files (default: ./.logs)
- `OA_LOG_LEVEL`: Logging level (default: INFO)

## Use Cases

- **DevOps Automation**: Orchestrate deployment pipelines and infrastructure tasks
- **Data Processing**: Execute ETL workflows with data transformation tasks
- **API Integration**: Coordinate multiple API calls with error handling
- **System Administration**: Automate routine maintenance and monitoring tasks
- **Testing Automation**: Run complex test sequences with result aggregation

## Project Status

The project is actively maintained and includes:
- Comprehensive logging and debugging capabilities [file:21]
- Automated testing framework [file:8][file:20]
- Docker containerization for easy deployment [file:2][file:3][file:13][file:14][file:15][file:16][file:17][file:18]
- Multiple interface options for different use cases [file:4][file:6][file:9]
- README generation tool [file:5]

## Getting Started

1. **Install dependencies**: Python 3.12+ and required packages
2. **Configure wallet**: Create encrypted or plain wallet for secrets
3. **Define workflow**: Write YAML workflow definition
4. **Execute**: Run via CLI, API, or web interface

For detailed documentation on modules and task development, refer to the integrated module documentation system [file:6][file:9].

---

*Open Automator provides a flexible, secure, and scalable solution for workflow automation with enterprise-grade secret management and multiple execution interfaces.*
