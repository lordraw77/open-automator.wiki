
# Open-Automator Wallet Management Tool

A secure credential management tool for Open-Automator that supports both encrypted and plain-text wallets for storing secrets and credentials .

## Features

- **Encrypted Wallets**: AES-256 encryption with password protection for secure credential storage 
- **Plain Wallets**: JSON-based unencrypted storage for development environments 
- **Multi-platform Docker Support**: Compatible with linux/amd64 and linux/arm64 architectures 
- **CLI Interface**: Comprehensive command-line tool for wallet management 
- **Credential Operations**: Create, list, add, remove, and export secrets 
- **Password Management**: Change wallet passwords without losing data 
- **Interactive Mode**: Add secrets interactively with secure password prompts 
- **Batch Import**: Load multiple secrets from JSON files 

## Requirements

### Local Installation
- Python 3.12 or higher 
- Required Python packages (specified in `requirements-wallet.txt`) 
- `wallet.py` and `logger_config.py` modules 

### Docker Build
- Docker with buildx support 
- Multi-platform builder configuration 

## Installation

### Using Docker (Recommended)

Pull the latest image from Docker Hub:
```bash
docker pull <username>/open-automator-wallet:latest
```

Or build locally:
```bash
./buildWellet.sh
```

### Local Installation

1. Ensure Python 3.12+ is installed
2. Install dependencies:
```bash
pip install -r requirements-wallet.txt
```

3. Make the tool executable:
```bash
chmod +x wallet-tool.py
```

## Usage

### Docker Usage

#### Create a New Encrypted Wallet
```bash
docker run --rm -it \
  -v $(pwd)/data:/data \
  open-automator-wallet:latest create /data/wallet.enc --encrypted
```

#### Add a Secret
```bash
docker run --rm -it \
  -v $(pwd)/data:/data \
  open-automator-wallet:latest add /data/wallet.enc mykey
```

#### List Secrets
```bash
docker run --rm -it \
  -v $(pwd)/data:/data \
  open-automator-wallet:latest list /data/wallet.enc
```

#### Get a Secret Value
```bash
docker run --rm -it \
  -v $(pwd)/data:/data \
  open-automator-wallet:latest get /data/wallet.enc mykey
```

### Local CLI Usage

#### Create Commands

**Create an encrypted wallet:**
```bash
python3.12 wallet-tool.py create wallet.enc --encrypted
```

**Create a plain wallet:**
```bash
python3.12 wallet-tool.py create wallet.json
```

**Create with initial secrets from JSON file:**
```bash
python3.12 wallet-tool.py create wallet.enc --encrypted --secrets-file initial-secrets.json
```

**Create interactively:**
```bash
python3.12 wallet-tool.py create wallet.enc --encrypted --interactive
```

**Force overwrite existing wallet:**
```bash
python3.12 wallet-tool.py create wallet.enc --encrypted --force
```

#### List Commands

**List all secret keys:**
```bash
python3.12 wallet-tool.py list wallet.enc
```

**List with values (plain text):**
```bash
python3.12 wallet-tool.py list wallet.enc --show-values
```

**With password from command line (not recommended for production):**
```bash
python3.12 wallet-tool.py list wallet.enc --password "mypassword"
```

#### Add Commands

**Add a secret (password prompt):**
```bash
python3.12 wallet-tool.py add wallet.enc database_password
```

**Add with value from command line:**
```bash
python3.12 wallet-tool.py add wallet.enc api_key --value "sk-abc123"
```

**Force overwrite existing secret:**
```bash
python3.12 wallet-tool.py add wallet.enc api_key --value "new-value" --force
```

#### Remove Commands

**Remove a secret:**
```bash
python3.12 wallet-tool.py remove wallet.enc old_credential
```

#### Get Commands

**Retrieve a secret value:**
```bash
python3.12 wallet-tool.py get wallet.enc database_password
```

**Use in scripts:**
```bash
DB_PASS=$(python3.12 wallet-tool.py get wallet.enc database_password -p "$MASTER_PWD")
```

#### Password Management

**Change wallet password:**
```bash
python3.12 wallet-tool.py change-password wallet.enc
```

#### Export Commands

**Export secrets to JSON:**
```bash
python3.12 wallet-tool.py export wallet.enc --output exported-secrets.json
```

#### Info Commands

**Show wallet information:**
```bash
python3.12 wallet-tool.py info wallet.enc
```

## Building Docker Image

### Quick Build

Build multi-platform image locally:
```bash
./buildWellet.sh
```

### Build and Push to Docker Hub

```bash
DOCKER_USERNAME=myusername ./buildWellet.sh --push
```

### Build Specific Version

```bash
./buildWellet.sh --version 2.1.0 --username myusername --push
```

### Build Options

- `--help`: Show help message 
- `--push`: Push to Docker Hub after build 
- `--version VERSION`: Set version tag (default: 2.1.0) 
- `--username USERNAME`: Docker Hub username 
- `--platforms PLATFORMS`: Target platforms (default: linux/amd64,linux/arm64) 
- `--single-platform`: Build only for current platform (faster for testing) 
- `--no-cache`: Build without cache 

### Environment Variables for Build

- `DOCKER_USERNAME`: Docker Hub username 
- `VERSION`: Image version (default: 2.1.0) 
- `IMAGE_NAME`: Base image name (default: open-automator-wallet) 
- `PLATFORMS`: Target platforms 
- `DOCKERFILE`: Dockerfile path (default: Dockerfile.wallet) 

### Build Examples

**Quick local test (single platform):**
```bash
./buildWellet.sh --single-platform
```

**Build without cache:**
```bash
./buildWellet.sh --no-cache
```

**Full production build:**
```bash
./buildWellet.sh --version 2.1.0 --username myuser --push
```

## Docker Image Tags

The build script creates the following tags :
- `USERNAME/open-automator-wallet:2.1.0` (full version)
- `USERNAME/open-automator-wallet:2.1` (major.minor)
- `USERNAME/open-automator-wallet:2` (major)
- `USERNAME/open-automator-wallet:latest` (latest)

## Security Considerations

### For Encrypted Wallets

1. **Never store passwords in scripts or version control** 
2. Use environment variables or secure password prompts 
3. Encrypted wallets use strong encryption algorithms 
4. Keep wallet files secure with appropriate file permissions 

### For Plain Wallets

1. **Only use for development/testing** 
2. Never commit plain wallet files to version control 
3. Add `*.json` wallet files to `.gitignore` 

### Docker Security

- Runs as non-root user (`automator`) 
- Minimal base image (python:3.12-slim-bookworm) 
- Only necessary dependencies installed 

## Project Structure

```
.
├── Dockerfile.wallet      # Docker image definition
├── buildWellet.sh        # Multi-platform build script
├── wallet-tool.py        # CLI tool
├── wallet.py             # Wallet implementation (required)
├── logger_config.py      # Logging configuration (required)
└── requirements-wallet.txt # Python dependencies
```

## Environment Variables

### For Wallet Tool

- `OA_WALLET_PASSWORD`: Master password for encrypted wallets (use with caution) 

### For Docker Build

See "Environment Variables for Build" section above 

## Complete Workflow Example

```bash
# 1. Create an encrypted wallet
python3.12 wallet-tool.py create production.enc --encrypted

# 2. Add secrets interactively
python3.12 wallet-tool.py add production.enc database_url
python3.12 wallet-tool.py add production.enc api_key
python3.12 wallet-tool.py add production.enc secret_token

# 3. List all secrets (keys only)
python3.12 wallet-tool.py list production.enc

# 4. Retrieve a specific secret
DB_URL=$(python3.12 wallet-tool.py get production.enc database_url)

# 5. Export for backup (CAUTION: plaintext)
python3.12 wallet-tool.py export production.enc --output backup.json

# 6. Change password
python3.12 wallet-tool.py change-password production.enc

# 7. Show wallet info
python3.12 wallet-tool.py info production.enc
```

## Integration with Open-Automator

Use wallet credentials in your automation workflows:

```bash
# Set wallet password via environment variable
export OA_WALLET_PASSWORD="your_master_password"

# Run automator with wallet
python3.12 ./automator.py ./workflow.yaml
```

## Troubleshooting

### Docker Build Issues

**Problem**: buildx not available
```bash
# Install buildx plugin
docker buildx install
```

**Problem**: Multi-platform build fails
```bash
# Create and use builder
docker buildx create --name multiarch-builder --use
docker buildx inspect --bootstrap
```

### Wallet Tool Issues

**Problem**: Module `wallet.py` not found
- Ensure `wallet.py` is in the same directory as `wallet-tool.py` 

**Problem**: Wrong password
- Password is case-sensitive and must match exactly 
- Use password recovery if available, or restore from backup 

## License

Part of the Open-Automator project 

## Contributing

When contributing, ensure:
1. Code follows Python 3.12+ standards 
2. Docker images build successfully for both platforms 
3. All CLI commands are tested 
4. Security best practices are maintained 

## Support

For issues, feature requests, or questions, please open an issue on the project repository.
