# Student Information System (Docker + C++ + PostgreSQL)

Individual System Programming term project implementing a C++ CLI Student Information System backed by PostgreSQL and orchestrated via Bash scripts (without Docker Compose).

## Architecture Overview
- **PostgreSQL Container:** Official `postgres:latest` image using a named volume for persistence and a private Docker bridge network.
- **C++ CLI Application Container:** Custom `Dockerfile` using `libpqxx` for CRUD operations (`add`, `list`, `update`, `delete`), transactions, input validation, error handling, and logging.
- **Orchestration:** Bash scripts in `scripts/` (`start.sh`, `stop.sh`, `reset.sh`, `status.sh`, `push.sh`).

## Docker Hub Image
- Image: `https://hub.docker.com/r/xlixyly/sis-project-app`

## Documentation
- [Installation Guide](INSTALL.md)
- [User Manual](MANUAL.md)
