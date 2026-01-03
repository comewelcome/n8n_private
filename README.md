# N8N Toolkit with PostgreSQL

This project sets up N8N workflow automation tool with PostgreSQL database using Docker Compose.

## Prerequisites

- Docker and Docker Compose installed
- For NVIDIA GPU support: NVIDIA Docker runtime installed (see below)

## Setup

1. Copy the environment file:
   ```bash
   cp .env.example .env
   ```

2. Edit `.env` with your desired configuration:
   - Set secure passwords for PostgreSQL and N8N
   - Adjust timezone if needed

3. Start the services:
   ```bash
   docker-compose up -d
   ```

4. Access N8N at http://localhost:5678

## Services

- **N8N**: Workflow automation platform (port 5678)
- **PostgreSQL**: Database for N8N data persistence

## NVIDIA GPU Support

To enable NVIDIA GPU acceleration for N8N:

1. Install NVIDIA Docker runtime:
   ```bash
   # On Ubuntu/Debian
   distribution=$(. /etc/os-release;echo $ID$VERSION_ID)
   curl -s -L https://nvidia.github.io/nvidia-docker/gpgkey | sudo apt-key add -
   curl -s -L https://nvidia.github.io/nvidia-docker/$distribution/nvidia-docker.list | sudo tee /etc/apt/sources.list.d/nvidia-docker.list
   sudo apt-get update && sudo apt-get install -y nvidia-docker2
   sudo systemctl restart docker
   ```

2. The docker-compose.yml is already configured with `runtime: nvidia` for GPU support.

## Usage

- View running containers: `docker-compose ps` or `docker ps`
- Stop services: `docker-compose down`
- View logs: `docker-compose logs -f [service_name]`

## Environment Variables

See `.env.example` for all available configuration options.
