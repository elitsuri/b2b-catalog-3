# B2B Catalog

> B2B product catalog with quote requests and bulk pricing

## ✨ Features
- User authentication with JWT
- CRUD operations for main resources
- RESTful API with proper status codes
- Database migrations and seed data
- Docker containerization

## 🧰 Tech Stack
React, TypeScript, FastAPI, Stripe, PostgreSQL

## 🏗️ Architecture
Backend service with React, frontend user interface, and database persistence

## 🚀 Quick Start

### Prerequisites
- Docker & Docker Compose
- SQLite / PostgreSQL

### Setup

```bash
# Clone the repository
git clone https://github.com/elitsuri/b2b-catalog
cd b2b-catalog

# Copy environment variables
cp .env.example .env
```

### Run

```bash
docker compose up --build
```
