# Go Ledger

A Go-based payments backend built around a double-entry bookkeeping ledger.

## Tech Stack
- Go
- PostgreSQL 17
- Docker Compose
- Redis
- NATS
- golang-migrate

## Current Progress
- Initial wallet HTTP server with health-check endpoint.
- PostgreSQL setup with separate databases for wallet, auth, and transfers.
- Double-entry ledger schema with `accounts`, `transactions`, and `entries`.
- Database-level integrity constraints and triggers.
- Dynamic account balance calculation using a PostgreSQL view.

## Getting Started

```bash
docker compose up -d
make migrate-up
```

## Project Status 
Early development – currently focused on database design and ledger integrity.