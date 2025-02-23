# Install Svelocker UI

### Docker Compose

The easiest way to setup Svelocker is to use docker compose. Below is a Example compose.yaml file:

```yaml
services:
  svelocker-ui:
    image: ghcr.io/kmendell/svelocker-ui:latest
    restart: unless-stopped
    env_file: .env
    ports:
      - 3000:3000
    volumes:
      - ./data:/app/data
    # Optional healthcheck
    healthcheck:
      test: 'curl -f http://localhost:3000/health'
      interval: 1m30s
      timeout: 5s
      retries: 2
      start_period: 10s
```

You will also need to add the .env file. Below is a example of a .env file:

```env
# Registry Settings
PUBLIC_REGISTRY_URL=https://registry.example.com # Registry URL
PUBLIC_REGISTRY_NAME=My Docker Registry          # Display name
PUBLIC_API_URL=http://localhost:3000             # Public URL Svelocker will run on
PUBLIC_REGISTRY_USERNAME=username                # Username for registry if basic auth is enabled
PUBLIC_REGISTRY_PASSWORD=password                # Password for registry if basic auth is enabled

# Database
DB_PATH=data/svelockerui.db                      # SQLite database path inside container
```

Start the container:

```bash
docker compose up -d
```

You should now be able to access Svelocker at: http://localhost:3000