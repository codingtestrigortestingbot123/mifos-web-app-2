# Mifos Web App - Docker Development Environment

This directory contains Docker Compose configuration for running the Mifos Web Application with Fineract backend and PostgreSQL database in a local development environment.

## Prerequisites

- Docker Engine 20.10+
- Docker Compose v1.29+ or Docker Compose V2
- At least 4GB of available RAM (recommended 8GB)

## Quick Start

1. **Create your environment file:**
   ```bash
   cp .env.example .env
   ```

2. **Configure environment variables:**
   Edit `.env` and set secure credentials:
   - `DB_USER`: PostgreSQL database user (default: mifosadmin)
   - `DB_PASSWORD`: **IMPORTANT - Set a strong password, not the default**
   - `TIMEZONE`: Your application timezone
   - `FINERACT_VERSION`: Fineract version to use (default: 1.10)

3. **Start the services:**
   ```bash
   docker-compose up -d
   ```

4. **Access the application:**
   - Web UI: http://localhost:4200
   - Fineract API: https://localhost:8443/fineract-provider/api/v1
   - Default credentials: username `mifos` / password `password`

## Services

### main_app_mifosx-web-app
- **Port:** 4200
- **Description:** Angular-based web application frontend
- **Dependencies:** Requires mifos-back-server to be healthy

### mifos-back-server
- **Port:** 8443 (HTTPS)
- **Description:** Apache Fineract backend API server
- **Image:** art3chsolutions/fineract
- **Dependencies:** Requires mifos-db-server to be healthy

### mifos-db-server
- **Internal Only:** No external port exposure (secure by default)
- **Description:** PostgreSQL 16.1 database
- **Persistence:** Data stored in `./data/db/` (git-ignored)

## Database Access

The PostgreSQL database is only accessible from within the Docker network for security. To access it for maintenance:

```bash
# Connect to database container
docker exec -it mifosx-mifos-db-server-1 psql -U mifosadmin -d fineract_default

# Or use docker-compose exec
docker-compose exec mifos-db-server psql -U mifosadmin -d fineract_default
```

## Health Checks

All services include health checks:
- **PostgreSQL:** Checks every 5 seconds with 60s startup grace period
- **Fineract:** Checks readiness endpoint with extended timeout for initialization

First startup may take several minutes while Fineract initializes the database schema.

## Troubleshooting

### Services won't start
```bash
# Check service logs
docker-compose logs -f

# Check specific service
docker-compose logs -f mifos-back-server
```

### Database connection errors
- Ensure PostgreSQL is healthy: `docker-compose ps`
- Verify credentials in `.env` match between DB and Fineract services
- Check logs: `docker-compose logs mifos-db-server`

### Fineract health check failing
- First startup takes 3-5 minutes for database initialization
- Check logs: `docker-compose logs mifos-back-server`
- Verify database is accessible from Fineract container

### Reset everything
```bash
# Stop and remove all containers, networks
docker-compose down

# Also remove database data (WARNING: destroys all data)
rm -rf ./data/db

# Start fresh
docker-compose up -d
```

## Security Notes

- **NEVER commit the `.env` file** - it contains sensitive credentials
- Use strong, unique passwords for database access
- The database is not exposed to the host network by default (secure)
- SSL certificate validation is disabled in health checks (localhost only)
- For production deployments, use proper secret management (Docker Secrets, Vault, etc.)

## Development

To rebuild the web application after code changes:

```bash
docker-compose up -d --build main_app_mifosx-web-app
```

## Stopping Services

```bash
# Stop all services
docker-compose stop

# Stop and remove containers
docker-compose down

# Stop and remove containers, networks, and volumes
docker-compose down -v
```

## Additional Resources

- [Apache Fineract Documentation](https://fineract.apache.org/)
- [Mifos Initiative](https://mifos.org/)
- [Docker Compose Documentation](https://docs.docker.com/compose/)
