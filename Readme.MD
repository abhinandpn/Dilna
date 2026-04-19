<div align="center">

# 🎬 GoTicks

### A Movie Ticket Booking Backend — Built with Go

[![Go Version](https://img.shields.io/badge/Go-1.25+-00ADD8?style=for-the-badge&logo=go&logoColor=white)](https://go.dev/)
[![License: MIT](https://img.shields.io/badge/License-MIT-yellow.svg?style=for-the-badge)](./LICENSE)
[![Build Status](https://img.shields.io/github/actions/workflow/status/abhinandpn/GoTicks/go.yml?branch=main&style=for-the-badge&logo=githubactions&logoColor=white)](https://github.com/abhinandpn/GoTicks/actions)
[![PostgreSQL](https://img.shields.io/badge/PostgreSQL-Supabase-3FCF8E?style=for-the-badge&logo=supabase&logoColor=white)](https://supabase.com/)
[![Redis](https://img.shields.io/badge/Redis-7.x-DC382D?style=for-the-badge&logo=redis&logoColor=white)](https://redis.io/)

</div>

---

**GoTicks** is a scalable, production-oriented movie ticket booking backend built in Go. It handles the full ticketing lifecycle — from user registration and theater/show management to seat booking and payment tracking. The service is backed by **Supabase (PostgreSQL)** for relational data and **Redis** for fast, ephemeral operations like seat holds and view counters.

---

## 📑 Table of Contents

- [Features](#-features)
- [Architecture](#-architecture)
- [Project Structure](#-project-structure)
- [Data Models](#-data-models)
- [Tech Stack](#-tech-stack)
- [Getting Started](#-getting-started)
  - [Prerequisites](#prerequisites)
  - [Installation](#installation)
  - [Environment Variables](#environment-variables)
  - [Running the Server](#running-the-server)
  - [Hot Reload with Air](#hot-reload-with-air)
  - [Database Migrations](#database-migrations)
- [CI/CD](#-cicd)
- [Roadmap](#-roadmap)
- [Contributing](#-contributing)
- [License](#-license)

---

## ✨ Features

- 🔐 **Secure Authentication** — UUID-based user IDs, bcrypt password hashing, and short alphanumeric ID generation
- 🎭 **Theater & Screen Management** — Multi-screen theaters with configurable seat counts
- 🎞️ **Movie Catalogue** — Supports multi-language listings with duration and release date tracking
- 🪑 **Seat Booking & Holds** — Atomic seat reservation with expiry-based seat holds via Redis
- 💳 **Payment Tracking** — Flexible payment records per booking, supporting multiple payment methods
- 🗄️ **GORM AutoMigrate** — Schema is automatically kept in sync on startup (controlled via env flag)
- ♻️ **Hot Reload** — Development server with `air` for fast iteration cycles
- ✅ **CI/CD Pipeline** — GitHub Actions workflow for build and test on every push/PR to `main`

---

## 🏛️ Architecture

GoTicks follows a **clean, layered architecture** — separating concerns into distinct packages for handlers, services, repositories, models, and infrastructure.

```
Request
   │
   ▼
┌──────────────┐
│  HTTP Layer  │  (cmd/server → routes → handlers)
└──────┬───────┘
       │
       ▼
┌──────────────┐
│   Services   │  (business logic)
└──────┬───────┘
       │
       ▼
┌──────────────┐
│  Repository  │  (raw SQL queries via database/sql)
└──────┬───────┘
       │
   ┌───┴───────┐
   ▼           ▼
┌──────┐  ┌──────┐
│  DB  │  │Redis │
│ (PG) │  │Cache │
└──────┘  └──────┘
```

---

## 📁 Project Structure

```
GoTicks/
├── .air.toml                        # Air hot-reload configuration
├── .env                             # Local environment variables (git-ignored)
├── .github/
│   └── workflows/
│       └── go.yml                   # GitHub Actions CI workflow
├── go.mod                           # Go module definition
├── go.sum                           # Dependency lock file
├── LICENSE
└── backend/
    ├── cmd/
    │   └── server/
    │       └── main.go              # ⚡ Application entry point
    ├── internal/
    │   ├── auth/
    │   │   ├── id_generator.go      # Short alphanumeric ID generator
    │   │   └── password.go          # bcrypt password hashing & verification
    │   ├── config/
    │   │   └── env_loader.go        # .env file loader (godotenv)
    │   ├── db/
    │   │   ├── supabase.go          # Supabase/PostgreSQL connectivity check
    │   │   └── redis.go             # Redis client initialization
    │   ├── demo/
    │   │   └── demo.go              # Demo helpers for local testing
    │   ├── handlers/                # HTTP request handlers (in progress)
    │   ├── middlewares/             # HTTP middleware (logging, CORS, recovery) — in progress
    │   ├── migrations/
    │   │   └── tables.go            # GORM AutoMigrate on startup
    │   ├── models/
    │   │   ├── user.go
    │   │   ├── movies.go
    │   │   ├── theater.go
    │   │   ├── booking.go
    │   │   └── payment.go
    │   ├── repository/
    │   │   └── user.go              # User CRUD via raw SQL
    │   ├── routes/                  # Route registration (in progress)
    │   └── services/                # Business logic layer (in progress)
    └── pkg/
        ├── logger/                  # Shared logging utilities (in progress)
        └── utils/                   # Shared utility functions (in progress)
```

---

## 🗂️ Data Models

### `User`
| Field           | Type        | Description                  |
|-----------------|-------------|------------------------------|
| `id`            | `UUID`      | Primary key                  |
| `name`          | `string`    | Full name                    |
| `number`        | `string`    | Phone number                 |
| `email`         | `string`    | Email address                |
| `password_hash` | `string`    | bcrypt-hashed password (hidden from JSON) |
| `created_at`    | `timestamp` | Account creation time        |

### `Movie`
| Field          | Type        | Description             |
|----------------|-------------|-------------------------|
| `id`           | `UUID`      | Primary key             |
| `title`        | `string`    | Movie title             |
| `description`  | `string`    | Synopsis                |
| `release_date` | `string`    | Release date            |
| `duration`     | `string`    | Duration (e.g. "2h 15m")|
| `language`     | `string`    | Language of the movie   |
| `created_at`   | `timestamp` | Record creation time    |

### `Theater`, `Screen`, `Show`, `Ticket`
| Model     | Key Fields                                          |
|-----------|-----------------------------------------------------|
| `Theater` | `id`, `name`, `description`, `location`             |
| `Screen`  | `id`, `theater_id`, `name`, `total_seats`           |
| `Show`    | `id`, `movie_id`, `screen_id`, `start_time`, `end_time` |
| `Ticket`  | `id`, `show_id`, `seat_type`, `price`               |

### `Booking`, `BookingSeat`, `SeatHold`
| Model         | Key Fields                                              |
|---------------|---------------------------------------------------------|
| `Booking`     | `id`, `user_id`, `show_id`, `total_amount`, `status`    |
| `BookingSeat` | `id`, `booking_id`, `seat_id`, `price`                  |
| `SeatHold`    | `id`, `show_id`, `seat_id`, `user_id`, `expires_at`     |

### `Payment`
| Field            | Type        | Description                      |
|------------------|-------------|----------------------------------|
| `id`             | `UUID`      | Primary key                      |
| `booking_id`     | `UUID`      | Associated booking               |
| `amount`         | `float64`   | Payment amount                   |
| `status`         | `string`    | e.g. `pending`, `success`, `failed` |
| `payment_method` | `string`    | e.g. `card`, `upi`, `wallet`     |
| `time`           | `timestamp` | Payment timestamp                |

---

## 🛠️ Tech Stack

| Layer         | Technology                          |
|---------------|-------------------------------------|
| Language      | [Go 1.25+](https://go.dev/)         |
| ORM           | [GORM](https://gorm.io/) (`gorm.io/gorm`) |
| Database      | [Supabase](https://supabase.com/) (PostgreSQL via `pgx/v5`) |
| Cache / Queue | [Redis](https://redis.io/) (`go-redis/v9`) |
| Auth          | `golang.org/x/crypto/bcrypt`        |
| ID Generation | `github.com/google/uuid`            |
| Config        | `github.com/joho/godotenv`          |
| Hot Reload    | [`air`](https://github.com/cosmtrek/air) |
| CI/CD         | GitHub Actions                      |

---

## 🚀 Getting Started

### Prerequisites

Ensure you have the following installed:

- [Go 1.25+](https://go.dev/dl/)
- [Redis](https://redis.io/docs/getting-started/) (running locally on port `6379`)
- A [Supabase](https://supabase.com/) project with a PostgreSQL database
- [`air`](https://github.com/cosmtrek/air) for hot reload (optional, for development)

### Installation

```bash
# 1. Clone the repository
git clone https://github.com/abhinandpn/GoTicks.git
cd GoTicks

# 2. Install Go dependencies
go mod download
```

### Environment Variables

Create a `.env` file in the project root:

```env
# PostgreSQL connection string (from your Supabase project)
DATABASE_URL=postgresql://<user>:<password>@<host>:5432/postgres?sslmode=require

# Set to "true" to run GORM AutoMigrate on startup
RUN_MIGRATION=false
```

> ⚠️ **Never commit your `.env` file.** It is already listed in `.gitignore`.

### Running the Server

```bash
# Build and run directly
go run ./backend/cmd/server
```

### Hot Reload with Air

```bash
# Install air (one-time setup)
go install github.com/cosmtrek/air@latest

# Start with hot reload
air
```

Air is pre-configured via `.air.toml` to:
- Watch for Go file changes
- Build to `./backend/cmd/tmp/main`
- Exclude test files and vendor directory

### Database Migrations

GORM `AutoMigrate` runs conditionally on startup, controlled by the `RUN_MIGRATION` environment variable:

```bash
# Run with migrations enabled
RUN_MIGRATION=true go run ./backend/cmd/server
```

This will auto-migrate all models:
`User`, `Theater`, `Screen`, `Movie`, `Show`, `Ticket`, `Booking`, `BookingSeat`, `Payment`, `SeatHold`

---

## ⚙️ CI/CD

This project uses **GitHub Actions** for continuous integration. The workflow triggers on every `push` or `pull_request` to the `main` branch.

**Pipeline stages:**

```yaml
1. Checkout code
2. Set up Go environment
3. go build -v ./...   # Build all packages
4. go test  -v ./...   # Run all tests
```

See the workflow file at [`.github/workflows/go.yml`](./.github/workflows/go.yml).

---

## 🗺️ Roadmap

- [x] Project scaffolding (cmd / internal / pkg layout)
- [x] Supabase PostgreSQL integration
- [x] Redis integration (seat holds, view counters)
- [x] GORM schema migration
- [x] Core data models (User, Movie, Theater, Booking, Payment)
- [x] User repository (CRUD + lookup by email/phone)
- [x] bcrypt password hashing
- [ ] HTTP handlers & routing layer
- [ ] Middleware (logging, CORS, recovery)
- [ ] Service layer (booking business logic)
- [ ] JWT / session-based authentication
- [ ] Seat availability & hold APIs
- [ ] Payment gateway integration
- [ ] Unit & integration tests
- [ ] API documentation (Swagger / OpenAPI)
- [ ] Docker & docker-compose setup
- [ ] Deployment configuration

---

## 🤝 Contributing

Contributions are welcome! Please follow these steps:

1. **Fork** the repository
2. **Create** a feature branch: `git checkout -b feature/your-feature-name`
3. **Commit** your changes: `git commit -m "feat: add your feature"`
4. **Push** to your branch: `git push origin feature/your-feature-name`
5. **Open** a Pull Request against `main`

Please keep your PRs focused and include a clear description of what changed and why.

---

## 📄 License

This project is licensed under the **MIT License** — see the [LICENSE](./LICENSE) file for details.

---

<div align="center">
  Made with ❤️ by <a href="https://github.com/abhinandpn">Abhinand PN</a>
</div>