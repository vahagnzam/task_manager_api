# Task Manager API

## Overview

 This project is a backend REST API for managing tasks, built with Python, FastAPI, and PostgreSQL.
 It demonstrates how to design and implement a CRUD-style service over a relational database using a modern web framework and a containerized database environment.


The API:

1. Provides a RESTful interface for creating, reading, updating, and deleting task records.
2. Persists task data (title, description, completion status, timestamps) in a PostgreSQL database.
3. Uses SQLAlchemy ORM to map Python models to relational tables for reliable persistence and queries.
4. Uses Pydantic schemas to validate incoming request payloads and serialize responses.
5. Exposes interactive, auto-generated API documentation and in-browser testing via FastAPI's OpenAPI/Swagger UI.
6. Runs against a Dockerized PostgreSQL instance for a reproducible local development setup.

## Tech Stack

- Language: Python 3
- Web Framework: FastAPI
- Libraries: SQLAlchemy, Pydantic, psycopg2-binary, Uvicorn
- Database: PostgreSQL
- Containerization: Docker, Docker Compose
- Tools: Git/GitHub, Bash/Git Bash, virtualenv

## Project Structure

task-manager-api/
  app/
    __init__.py            # Marks this directory as a Python package
    main.py                # FastAPI application, routes, and dependency wiring
    database.py            # Database URL, engine, session factory, Base declarative class
    models.py              # SQLAlchemy ORM models (Task table definition)
    schemas.py             # Pydantic schemas for request/response validation and serialization
    crud.py                # CRUD helper functions for interacting with the Task model
  venv/                    # Python virtual environment
  docker-compose.yml       # Docker Compose configuration for PostgreSQL
  requirements.txt         
  .gitignore               
  README.md                

## Running Locally

1. Start PostgreSQL with Docker Compose

From the project root (task-manager-api):

```bash
docker compose up -d db
```

This starts a PostgreSQL container named taskdb_postgres on port 5432, using the credentials defined in docker-compose.yml.

2. Activate the virtual environment

```bash
source venv/Scripts/activate
```

3. Install dependencies

```bash
pip install -r requirements.txt
```

4. Run the FastAPI application

With the virtual environment active and the database running:

```bash
uvicorn app.main:app --reload
```

5. Test the API and view documentation

Health check:
http://127.0.0.1:8000/

Interactive docs (Swagger UI):
http://127.0.0.1:8000/docs

From /docs, you can:

Create tasks via POST /tasks.
List tasks via GET /tasks.
Retrieve a task by ID via GET /tasks/{task_id}.
Update a task via PUT /tasks/{task_id}.
Delete a task via DELETE /tasks/{task_id}.