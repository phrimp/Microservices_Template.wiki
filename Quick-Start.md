This guide will help you get the microservices template up and running quickly.

## Quick Setup Steps

1. Clone the repository
2. Configure environment variables
3. Start the core infrastructure
4. Register your first service
5. Access the dashboards

## Detailed Setup Instructions

### 1. Environment Configuration

1. Review and modify the `.env` file to customize your environment:

```bash
# Make a copy of the example .env file
cp .env.example .env

# Edit the file with your preferred editor
nano .env
```

Important variables to consider:
- `CONSUL_HTTP_PORT`: Consul UI and API port (default: 8500)
- `TRAEFIK_HTTP_PORT`: HTTP port (default: 80)
- `TRAEFIK_HTTPS_PORT`: HTTPS port (default: 443)
- `TRAEFIK_DASHBOARD_PORT`: Traefik dashboard port (default: 8080)
- `VAULT_PORT`: Vault UI and API port (default: 8200)

For production environments:
- Generate a proper Consul encryption key
- Set proper passwords and API keys
- Enable TLS
- Disable insecure dashboard access
- Set Vault to non-dev mode

### 2. Starting the Core Infrastructure

Start the core services (Consul, Traefik, and Vault):

```bash
docker-compose up -d
```

This command starts:
- Consul server for service discovery and configuration
- Traefik as the API gateway and load balancer
- A helper container to register Traefik middleware configurations in Consul
- Vault for secret management
- Vault-init container to initialize and configure Vault

Verify the services are running:

```bash
docker-compose ps
```

### 3. Access the Management Dashboards

- **Consul Dashboard**: http://localhost:8500
- **Traefik Dashboard**: http://localhost:8080
- **Vault Dashboard**: http://localhost:8200

Once these services are running, you can proceed to [[adding services](https://claude.ai/chat/Service-Integration)](Service-Integration) to your microservices architecture.