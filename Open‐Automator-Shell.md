# Open-Automator shell Documentation
[docker image](https://hub.docker.com/r/lordraw/open-automator-shell)

Open-Automator is a Python-based workflow automation engine that executes YAML-defined tasks with advanced features including data propagation between tasks, conditional branching, encrypted credential management, and Docker containerization support.

## Overview

The system consists of three main components that work together to provide a complete workflow automation solution:

- **Workflow Engine** (`automator.py`) - Core Python engine for task execution
- **Build Script** (`buildShell.sh`) - Multi-platform Docker build automation
- **Container Image** (`Dockerfile.shell`) - Dockerized runtime environment

## Core Features

### Workflow Engine Capabilities

The workflow engine provides sophisticated task orchestration with automatic entry point detection, conditional branching based on success/failure outcomes, data propagation between tasks, and encrypted wallet support for credential management. Tasks can access outputs from previous tasks, maintain shared context across the workflow, and execute with comprehensive logging at multiple levels.

### Environment Configuration

The system supports environment-based configuration through the following variables:

- `OA_WALLET_FILE` - Path to encrypted wallet file (default: `/data/wallet.enc`)
- `OA_WALLET_PASSWORD` - Master password for wallet decryption (default: `changeme`)
- `WORKFLOW_PATH` - Directory containing workflow definitions (default: `/workflows`)
- `LOG_LEVEL` - Logging verbosity level (default: `INFO`)

## Architecture

### Task Status Model

Tasks transition through defined states represented by the `TaskStatus` enum:

- **PENDING** - Task queued for execution
- **RUNNING** - Task currently executing
- **SUCCESS** - Task completed successfully
- **FAILED** - Task failed with error
- **SKIPPED** - Task bypassed due to conditions

### Workflow Context

The `WorkflowContext` class maintains shared state across task execution. It stores task results with outputs, provides access to previous task outputs, supports global variables for cross-task communication, and tracks execution timing and status.

### Data Propagation

The engine automatically injects the previous task's output as `input` parameter, provides `workflow_context` for accessing any task's output, maintains `task_store` for result persistence, and supplies `task_id` for unique task identification.

## Workflow Definition

### YAML Structure

Workflows are defined in YAML format with the following structure:

```yaml
- tasks:
  - name: task1
    module: mymodule
    function: myfunction
    param1: value1
    on_success: task2
    on_failure: error_handler
    
  - name: task2
    mymodule.myfunction:
      param1: value1
    on_success: end
```

### Task Definition Formats

The engine supports two task definition formats:

**Explicit format** with separate `module` and `function` keys, and **Inline format** using `module.function` as a key with parameters as nested dictionary.

### Branching Logic

Tasks support conditional branching through `on_success` and `on_failure` directives. If neither directive is specified, the workflow terminates after task completion. The special marker `end` explicitly terminates workflow execution.

## Command Line Interface

### Basic Usage

```bash
python3 automator.py [workflow.yaml] [options]
```

### Command Options

The CLI supports multiple debugging and logging options:

- `-d` - Enable debug mode
- `-d2` - Enable verbose debug mode
- `-t` - Enable execution tracing
- `--log-dir PATH` - Specify log directory (default: `./logs`)
- `--console-level LEVEL` - Set console log level (DEBUG/INFO/WARNING/ERROR/CRITICAL)
- `--file-level LEVEL` - Set file log level (default: DEBUG)
- `--dry-run` - Display workflow map without executing

## Docker Deployment

### Multi-Platform Build

The `buildShell.sh` script provides automated Docker image building with multi-architecture support. It builds for `linux/amd64` and `linux/arm64` platforms by default, uses Docker buildx for cross-platform compilation, and includes comprehensive build metadata and OCI labels.

### Build Script Options

```bash
./buildShell.sh [options]
```

Available options include:

- `-h, --help` - Display help information
- `-p, --push` - Push image to registry after build
- `-v, --version VERSION` - Set image version
- `-u, --username USER` - Docker Hub username
- `--platforms PLATFORMS` - Target build platforms
- `--single-platform` - Build only for current platform

### Environment Variables for Build

The build script accepts configuration through environment variables:

- `DOCKER_USERNAME` - Docker Hub username (default: `lordraw`)
- `VERSION` - Image version tag
- `PLATFORMS` - Target platforms (default: `linux/amd64,linux/arm64`)
- `PUSH` - Set to `true` to push to registry
- `IMAGE_NAME` - Container image name (default: `open-automator-shell`)

### Docker Image

The `Dockerfile.shell` creates a lightweight Python 3.12 container based on Debian Bookworm. It includes system dependencies for automation tasks including `curl`, `git`, `openssh-client`, `postgresql-client`, and build tools. The image runs as non-root user `automator` with UID 1000, and provides persistent volumes at `/data` for wallet storage and `/workflows` for workflow definitions.

### Container Usage

```bash
# Run with custom workflow
docker run -v /path/to/workflows:/workflows \
           -v /path/to/data:/data \
           lordraw/open-automator-shell:latest /workflows/myworkflow.yaml

# View help
docker run lordraw/open-automator-shell:latest --help
```

## Credential Management

### Wallet Support

The engine supports encrypted credential storage through two wallet types:

**Encrypted Wallet** (`.enc` files) - AES-encrypted credential storage with password protection
**Plain Wallet** (`.json` files) - Unencrypted JSON credential storage for development

### Placeholder Resolution

Workflow parameters can reference wallet credentials using placeholder syntax. The `resolve_dict_placeholders` function automatically replaces placeholders with wallet values before task execution.

## Logging System

### Logger Configuration

The `AutomatorLogger` provides hierarchical logging with separate console and file outputs. File logs default to DEBUG level with rotation support, while console logs follow environment-configured level or command-line override.

### Execution Reporting

The workflow engine generates comprehensive execution reports including task-by-task success/failure status, execution duration for each task, branching decisions taken, and final workflow summary with statistics.

## Build Examples

```bash
# Local single-platform build
./buildShell.sh --single-platform

# Multi-platform build without push
./buildShell.sh

# Build and push to Docker Hub
DOCKER_USERNAME=myuser ./buildShell.sh --push

# Custom version build
./buildShell.sh --version 2.2.0 --push
``` 