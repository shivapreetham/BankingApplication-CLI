# Docker Quick Start Guide

## Prerequisites

Ensure Docker and Docker Compose are installed:
```bash
docker --version
docker-compose --version
```

## Starting the Application

```bash
# Build and start all containers
docker-compose up --build

# Or run in detached mode (background)
docker-compose up --build -d
```

## Accessing the CLI

### Method 1: Attach to running container
```bash
docker attach banking-cli
```
**Note:** Use `Ctrl+P` then `Ctrl+Q` to detach without stopping the container.

### Method 2: Execute new session
```bash
docker exec -it banking-cli sh
```
**Note:** Use `exit` or `Ctrl+D` to close the session.

## Viewing Logs

```bash
# View all logs
docker-compose logs

# Follow logs in real-time
docker-compose logs -f

# View specific service logs
docker-compose logs banking-cli
docker-compose logs mysql
```

## Managing Containers

```bash
# Stop containers (keeps data)
docker-compose stop

# Start stopped containers
docker-compose start

# Restart containers
docker-compose restart

# Stop and remove containers (keeps volumes)
docker-compose down

# Stop, remove containers AND volumes (deletes all data)
docker-compose down -v
```

## Database Access

### From Host Machine
```bash
mysql -h 127.0.0.1 -P 3307 -u pfLab -ppfLab@2026 banking_db
```

### From CLI Container
```bash
docker exec -it banking-mysql mysql -u pfLab -ppfLab@2026 banking_db
```

## Troubleshooting

### Check Container Status
```bash
docker ps -a
```

### View Container Logs
```bash
docker logs banking-cli
docker logs banking-mysql
```

### Rebuild from Scratch
```bash
# Remove everything and start fresh
docker-compose down -v
docker-compose build --no-cache
docker-compose up
```

### Database Connection Issues
```bash
# Check if MySQL is healthy
docker inspect banking-mysql | grep Health

# Wait for MySQL to be ready
docker-compose logs mysql | grep "ready for connections"
```

## Port Mapping

- MySQL: `localhost:3307` -> Container `3306`
- Application runs entirely in CLI mode (no web ports)

## Data Persistence

Data is stored in Docker volume `mysql_data`. This persists between container restarts unless you explicitly remove it with `docker-compose down -v`.
