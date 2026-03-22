# Backend Architecture

The Smart Business Performance Analyzer uses **FastAPI** as its core backend framework. The architecture strictly separates routing, business logic, and database interactions to ensure the code is maintainable and scalable.

## Folder Structure

The backend source code lives inside the `app/` directory.

```text
app/
├── api/             # API routing (Endpoints organized by version, e.g., v1/, v3/)
├── auth/            # Authentication routers, schemas, and utils
├── core/            # Core settings, security logic, and configurations
├── services/        # Business logic containing the analysis engines and algorithms
├── main.py          # FastAPI application entry point and middleware configuration
├── database.py      # SQLAlchemy engine and session setup
└── models.py        # SQLAlchemy database models
```

## Architectural Flow

When a request is made from the frontend, it travels through the following layers:

1. **Router (`app/api` or `app/auth`)**: Validates incoming data using Pydantic schemas. It heavily utilizes FastAPI's `Depends` for dependency injection (e.g., extracting the database session or user token).
2. **Security Gateway (`app/core/security.py`)**: For protected routes, `get_current_user` intercepts the request to validate the JWT token.
3. **Service Layer (`app/services`)**: The router passes validated data to a service function. The service performs complex computations (like deciding if data is time-series or snapshot, running top-mover algorithms, etc).
4. **Database (`app/database.py`)**: The application uses **PostgreSQL** as its primary relational database. If data needs to be saved or fetched, the service uses the injected SQLAlchemy `Session` to interact with the Postgres database cleanly via ORM models.

## Dependency Injection
FastAPI's dependency injection is a core pattern in this project.
* **`get_db`**: Injects a fresh database session into routes and automatically closes it when the request is done.
* **`get_current_user`**: Injects the authenticated user model into endpoints that require authorization.
