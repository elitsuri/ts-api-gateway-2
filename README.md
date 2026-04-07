# ts-api-gateway

> TS API Gateway: TypeScript API gateway with rate limiting, auth, and request routing

## ✨ Features
- JWT authentication with access + refresh tokens
- Role-based access control (admin/user)
- Full CRUD with pagination, search, and filtering
- Premium responsive UI with dark/light mode
- Real-time validation and error handling
- Audit logging and activity history
- Background jobs for long-running workflows
- Admin analytics dashboard with operational metrics
- Docker Compose for one-command startup
- Comprehensive README with API documentation
- Database migrations with Alembic/Flyway
- Health checks, readiness checks, and structured logging
- Production-oriented environment configuration

## 🧰 Tech Stack
TypeScript, Bun, Elysia, PostgreSQL, Drizzle ORM

## 🏗️ Architecture
Three-tier architecture: TypeScript, Bun backend, React/TypeScript frontend, PostgreSQL database. Containerized with Docker.

## 🚀 Quick Start

### Prerequisites
- Docker & Docker Compose
- SQLite / PostgreSQL

### Setup

```bash
# Clone the repository
git clone https://github.com/elitsuri/ts-api-gateway
cd ts-api-gateway

# Copy environment variables
cp .env.example .env
```

### Run

```bash
docker compose up --build
```
