
## Advanced Consul Capabilities

### Distributed Configuration

Consul can centralize your application configuration:

```bash
# Store a configuration value
curl -X PUT -d 'production' http://localhost:8500/v1/kv/environments/current

# Retrieve it from a service
consul_client.KV.get('environments/current', function(err, data) {
  const environment = data.Value;
  // Use the configuration value
});
```

### Service Dependency Management

Define relationships between services in Consul:

```bash
# Register service with dependencies
consul_client.agent.service.register({
  name: 'payment-service',
  dependencies: ['database-service', 'auth-service']
});
```

### Cross-DC Federation

For multi-region deployments, Consul supports federation:

```bash
# In docker-compose.yml for a second datacenter
consul-server-dc2:
  environment:
    - CONSUL_LOCAL_CONFIG={"datacenter":"dc2","retry_join_wan":["consul-server-dc1"]}
```

## Advanced Traefik Features

### Advanced Middleware Chains

Create complex request processing pipelines:

```yaml
# In Consul KV or via Docker labels
traefik.http.middlewares.auth-chain.chain.middlewares=rate-limit,secure-headers,basic-auth
traefik.http.routers.my-service.middlewares=auth-chain@consul
```

### Traffic Mirroring

Test new service versions without affecting users:

```yaml
# Mirror traffic to a canary service
traefik.http.middlewares.mirror-to-canary.mirror.service=my-service-canary
traefik.http.middlewares.mirror-to-canary.mirror.maxBodySize=5M
```

### Circuit Breaking

Prevent cascading failures with circuit breakers:

```yaml
# Define circuit breaker in Consul
curl -X PUT -d '{
  "circuitBreaker": {
    "expression": "NetworkErrorRatio() > 0.5"
  }
}' http://consul-server:8500/v1/kv/traefik/http/middlewares/my-circuit-breaker/
```

## Secret Loading

### Example Secret File

Create a JSON file in the `/vault/secrets` directory (mapped to `./vault/secrets` in the host) with your secrets:

**database-secrets.json:**
```json
{
  "username": "app_user",
  "password": "strongP@ssw0rd123!",
  "host": "db.example.com",
  "port": 5432,
  "database": "production_db",
  "ssl": true,
  "max_connections": 20,
  "connection_timeout": 30,
  "encryption_key": "ahF8jUxVs9WrPzX6bQnT7EcRdL2mY5Kg",
  "read_replica": {
    "host": "db-replica.example.com",
    "port": 5432,
    "max_connections": 10
  },
  "api_credentials": {
    "key": "api-key-7f8s9d7f98sd7f98sdf",
    "secret": "api-secret-8s9df87s9d8f7s9d8f7"
  }
}
```

### Directory Structure

Organize your secrets in a structured way:

```
vault/
└── secrets/
    ├── database/
    │   ├── prod-db.json
    │   └── staging-db.json
    ├── api/
    │   ├── google-api.json
    │   └── payment-gateway.json
    └── certificates/
        └── tls-keys.json
```

The `vault-secrets-loader.sh` script will:
1. Read all JSON files recursively from the secrets directory
2. Load them into Vault's KV store with paths matching the directory structure
3. Apply proper permissions based on the configured policies

### Accessing Loaded Secrets

Once loaded, secrets will be available in Vault at paths like:
- `kv/data/services/database/prod-db`
- `kv/data/services/api/google-api`

Your services can access these using the Vault client libraries or HTTP API as shown in the examples below.

## Advanced Vault Features

### Dynamic Database Credentials

Generate temporary database credentials on-demand:

```bash
# Enable the database secrets engine
vault secrets enable database

# Configure a database connection
vault write database/config/my-database \
  plugin_name=mysql-database-plugin \
  connection_url="{{username}}:{{password}}@tcp(db:3306)/" \
  allowed_roles="readonly" \
  username="root" \
  password="rootpassword"

# Create a role with limited permissions
vault write database/roles/readonly \
  db_name=my-database \
  creation_statements="CREATE USER '{{name}}'@'%' IDENTIFIED BY '{{password}}';GRANT SELECT ON *.* TO '{{name}}'@'%';" \
  default_ttl="1h" \
  max_ttl="24h"
```

### Transit Encryption Engine

Encrypt data without handling encryption keys:

```bash
# Enable the transit engine
vault secrets enable transit

# Create a named encryption key
vault write -f transit/keys/my-key

# Encrypt data
curl -X POST -H "X-Vault-Token: $VAULT_TOKEN" \
  --data '{"plaintext":"SGVsbG8gV29ybGQ="}' \
  http://vault:8200/v1/transit/encrypt/my-key
```

### Response Wrapping

Securely transmit secrets between services:

```bash
# Wrap a secret for secure transmission
curl -X POST -H "X-Vault-Token: $VAULT_TOKEN" \
  -H "X-Vault-Wrap-TTL: 300" \
  http://vault:8200/v1/kv/data/secret-path

# The recipient unwraps to get the actual secret
curl -X POST -H "X-Vault-Token: $RECIPIENT_TOKEN" \
  --data '{"token":"WRAP_TOKEN"}' \
  http://vault:8200/v1/sys/wrapping/unwrap
```
