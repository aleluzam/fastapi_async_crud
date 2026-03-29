# Async FastAPI CRUD

![FastAPI](https://img.shields.io/badge/FastAPI-005571?style=for-the-badge&logo=fastapi)
![Python](https://img.shields.io/badge/python-3670A0?style=for-the-badge&logo=python&logoColor=ffdd54)
![PostgreSQL](https://img.shields.io/badge/postgres-%23316192.svg?style=for-the-badge&logo=postgresql&logoColor=white)
![Docker](https://img.shields.io/badge/docker-%230db7ed.svg?style=for-the-badge&logo=docker&logoColor=white)
![SQLAlchemy](https://img.shields.io/badge/SQLAlchemy-D71F00?style=for-the-badge&logo=sqlalchemy&logoColor=white)

A high-performance, production-ready **Asynchronous REST API** boilerplate built with **FastAPI**, **SQLAlchemy 2.0**, and **PostgreSQL**. This project demonstrates best practices for building scalable backend systems with full async support, automated migrations, and containerization.

---

## Key Features

- **100% Asynchronous**: Fully async architecture using `FastAPI`, `SQLAlchemy` (Async session), and `asyncpg`.
- **Secure Authentication**: Robust JWT-based authentication system with `python-jose` and `Argon2` password hashing.
- **Database Migrations**: Automated database schema management using `Alembic`.
- **Data Validation**: Internal data integrity via `Pydantic v2`.
- **Modular Architecture**: Clean and organized project structure following modern Python standards.
- **Docker Ready**: Containerized environment with `Docker` and `Docker Compose` for instant deployment.
- **Security First**: Protected routes, role-based access control (RBAC) foundation, and environment-based configuration.
- **Monitoring**: Integrated middleware for request tracking and `Sentry` support.

---

## Tech Stack

*   **Runtime:** [Python 3.13+](https://www.python.org/)
*   **Web Framework:** [FastAPI](https://fastapi.tiangolo.com/)
*   **Database ORM:** [SQLAlchemy 2.0](https://www.sqlalchemy.org/) (Async)
*   **Database Driver:** [asyncpg](https://github.com/MagicStack/asyncpg)
*   **Database:** [PostgreSQL 17](https://www.postgresql.org/)
*   **Migrations:** [Alembic](https://alembic.sqlalchemy.org/)
*   **Validation:** [Pydantic v2](https://docs.pydantic.dev/)
*   **Infrastructure:** [Docker](https://www.docker.com/) & [Docker Compose](https://docs.docker.com/compose/)
*   **Server:** [Uvicorn](https://www.uvicorn.org/) with `uvloop` for high concurrency.

---

## Project Structure

```text
api/
├── alembic/            # Database migration scripts
├── app/
│   ├── crud/           # Business logic & DB operations
│   ├── models/         # SQLAlchemy database models
│   ├── routes/         # API endpoints (Auth, Users, etc.)
│   ├── schemas/        # Pydantic models (Request/Response)
│   ├── utils/          # Security, helpers, and utilities
│   ├── config.py       # Configuration & Env variables
│   ├── database.py     # Engine & Session management
│   └── main.py         # Application entry point
├── test/               # Pytest testing suite
├── Dockerfile          # Docker image configuration
└── docker-compose.yml  # Multi-container orchestration
```

---

## Getting Started

### Prerequisites

- Python 3.13+
- PostgreSQL (if running locally)
- Docker (optional, but recommended)

### Local Installation

1.  **Clone the repository:**
    ```bash
    git clone https://github.com/aleluzam/fastapi_async_crud.git
    cd fastapi_async_crud/api
    ```

2.  **Create and activate a virtual environment:**
    ```bash
    python -m venv .venv
    source .venv/bin/activate  # Windows: .venv\Scripts\activate
    ```

3.  **Install dependencies:**
    ```bash
    pip install -r requirements.txt
    ```

4.  **Configure environment variables:**
    Create a `.env` file in the root directory (refer to `app/config.py` for required keys):
    ```env
    DATABASE_URL=postgresql+asyncpg://user:password@localhost:5432/dbname
    SECRET_KEY=your_super_secret_key
    ALGORITHM=HS256
    ACCESS_TOKEN_EXPIRE_MINUTES=30
    ```

5.  **Run migrations:**
    ```bash
    alembic upgrade head
    ```

6.  **Start the development server:**
    ```bash
    uvicorn app.main:app --reload
    ```

---

## Running with Docker

The easiest way to get the project running is using Docker Compose:

```bash
docker-compose up --build
```

The application will be available at `http://localhost:8765`.

---

## API Documentation

Once the server is running, you can access the interactive API docs:

- **Swagger UI**: [http://localhost:8765/docs](http://localhost:8765/docs) - Test endpoints directly from your browser.
- **ReDoc**: [http://localhost:8765/redoc](http://localhost:8765/redoc) - Detailed technical documentation.

---

## Testing

The project uses `pytest` for unit and integration testing.

```bash
# Run all tests
pytest

# Run tests with coverage
pytest --cov=app tests/
```

---

## Author

*   **Brayan Diaz C** - *Initial Work* - [aleluzam](https://github.com/aleluzam)

---

## License

This project is licensed under the **MIT License**. See the `LICENSE` file for details.

---

## Contributing

Contributions are welcome! Please feel free to submit a Pull Request.

1. Fork the Project
2. Create your Feature Branch (`git checkout -b feature/AmazingFeature`)
3. Commit your Changes (`git commit -m 'Add some AmazingFeature'`)
4. Push to the Branch (`git push origin feature/AmazingFeature`)
5. Open a Pull Request

---
Built by [Brayan Diaz C](https://github.com/aleluzam)
