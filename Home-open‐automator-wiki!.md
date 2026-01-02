# Open Automator - Project Overview

## Introduction

**Open Automator** is a powerful workflow automation system designed to orchestrate complex task sequences with secure secret management and multiple execution interfaces The project enables users to define workflows in YAML format and execute them through CLI, REST API, or web interfaces.

## Core Features

### Workflow Engine
- **YAML-based workflow definition**: Define complex automation workflows using simple YAML syntax 
- **Task sequencing with branching**: Support for conditional execution paths (`on_success`, `on_failure`) 
- **Data propagation**: Automatic passing of outputs between sequential tasks 
- **Workflow context**: Shared state management across all tasks in a workflow 
- **Task status tracking**: Monitor execution status (pending, running, success, failed, skipped) 

### Security & Secret Management
- **Encrypted wallet support**: AES-256-GCM encryption for sensitive credentials 
- **Plain wallet support**: JSON-based wallet for non-sensitive environments 
- **Placeholder resolution**: Automatic injection of secrets into workflow parameters using `${WALLET:key}`, `${ENV:var}`, and `${VAULT:key}` syntax 
- **Master password protection**: Secure access to encrypted wallets 

### Multiple Interfaces

#### Command Line Interface (CLI)
- Direct workflow execution from terminal 
- Dry-run mode for workflow validation 
- Comprehensive logging and debugging options 

#### REST API Server (FastAPI/Flask)
- **FastAPI-based Web UI**: Modern async API with OpenAPI documentation 
- **Flask-based API Server**: Lightweight REST API for workflow execution 
- HTTP endpoints for workflow execution, listing, and monitoring 
- WebSocket support for real-time execution updates 
- Health check and metrics endpoints 

#### Web Dashboard (Streamlit)
- Interactive web interface for workflow management 
- Visual workflow graph representation using Mermaid diagrams 
- Real-time execution monitoring with status updates 
- Integrated wallet management UI 
- Auto-execution via query parameters 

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

The project includes Docker configurations for containerized deployment :

- **Dockerfile.fastapi**: FastAPI web UI container 
- **Dockerfile.wallet**: Wallet management container 
- **Dockerfile.streamlit**: Streamlit dashboard container 
- **Dockerfile.shell**: CLI execution container 

Build scripts are provided for each component .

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
1. Workflow engine identifies entry point (first unreferenced task) 
2. Tasks execute sequentially with conditional branching 
3. Output from previous task is automatically injected into next task 
4. Workflow context maintains state and results across all tasks 
5. Execution continues until reaching 'end' marker or terminal task 

## Technology Stack

- **Language**: Python 3.12+ 
- **Web Frameworks**: FastAPI, Flask, Streamlit 
- **Data Format**: YAML for workflows, JSON for wallets 
- **Encryption**: Cryptography library (AES-256-GCM) 
- **Logging**: Structured logging with file and console outputs 
- **Testing**: pytest framework 
- **Containerization**: Docker 

## Key Capabilities

### Data Propagation
- Automatic output passing between tasks 
- Access to previous task output via `workflow_context` 
- Global variables shared across workflow execution 

### Logging & Monitoring
- Multi-level logging (DEBUG, INFO, WARNING, ERROR, CRITICAL) 
- Separate log files for different components 
- Real-time log streaming via WebSocket 
- Execution time tracking for each task 

### Extensibility
- Custom module support via `modules/` directory 
- Plugin architecture for task implementations 
- Common utilities library for task development 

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
- Comprehensive logging and debugging capabilities 
- Automated testing framework 
- Docker containerization for easy deployment 
- Multiple interface options for different use cases 
- README generation tool 

## Getting Started

1. **Install dependencies**: Python 3.12+ and required packages
2. **Configure wallet**: Create encrypted or plain wallet for secrets
3. **Define workflow**: Write YAML workflow definition
4. **Execute**: Run via CLI, API, or web interface

For detailed documentation on modules and task development, refer to the integrated module documentation system .

---

*Open Automator provides a flexible, secure, and scalable solution for workflow automation with enterprise-grade secret management and multiple execution interfaces.*
