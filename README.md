# model API Backend

Standalone FastAPI backend for drone telemetry, alerts, missions, and media management.

This backend handles all drone/edge-device communication:
- **Authentication** — JWT login, register, refresh
- **Telemetry ingestion** — Single and batch telemetry from drones
- **Drone registry** — Register and manage drones
- **Missions** — Create, start, end, and report on missions
- **Alerts** — AI-evaluated threat alerts with acknowledgment
- **Media** — Snapshot/clip upload to S3-compatible storage
- **WebSocket** — Real-time alert streaming and video relay
- **Health** — Liveness and readiness probes

## Quick Start

```bash
# Install dependencies
pip install -e ".[dev]"

# Copy environment config
cp .env.example .env

# Start infrastructure (PostgreSQL, Redis, MinIO)
docker-compose up -d postgres redis minio

# Run database migrations
alembic upgrade head

# Initialize default admin user
python -m app.init_db

# Start the API server (port 8001)
uvicorn app.main:app --host 0.0.0.0 --port 8001 --reload
```

## Docker

```bash
# Build and start everything
docker-compose up --build

# API will be available at http://localhost:8001
# Swagger docs at http://localhost:8001/docs
```

## API Endpoints

| Method | Path | Description |
|--------|------|-------------|
| POST | `/api/v1/auth/login` | Authenticate |
| POST | `/api/v1/auth/register` | Create user (admin) |
| POST | `/api/v1/auth/refresh` | Refresh JWT |
| GET | `/api/v1/auth/me` | Current user |
| POST | `/api/v1/drone/telemetry` | Ingest telemetry |
| POST | `/api/v1/drone/telemetry/batch` | Batch ingest |
| GET | `/api/v1/drones` | List drones |
| POST | `/api/v1/drones` | Register drone |
| POST | `/api/v1/missions/start` | Start mission |
| POST | `/api/v1/missions/{id}/end` | End mission |
| GET | `/api/v1/alerts` | List alerts |
| PATCH | `/api/v1/alerts/{id}/acknowledge` | Acknowledge |
| POST | `/api/v1/media/upload` | Upload media |
| GET | `/health` | Liveness probe |
| GET | `/ready` | Readiness probe |
| WS | `/ws/alerts` | Real-time alerts |
| WS | `/ws/video` | Video relay |

## Architecture

This project shares the same PostgreSQL database, Redis, and S3 storage with the dashboard backend. Both can run independently and be scaled separately.
