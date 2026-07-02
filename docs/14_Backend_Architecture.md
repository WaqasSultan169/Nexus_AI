Backend Architecture
Project

Nexus AI

Version 1.0

Overview

The backend is built using FastAPI and follows a layered architecture to separate responsibilities. This improves maintainability, scalability, and testing.

Technology Stack
FastAPI
Python
SQLAlchemy
PostgreSQL
Pydantic
JWT Authentication
Alembic (Migrations)
Uvicorn
Backend Folder Structure
backend/
│
├── app/
│   ├── api/
│   │   └── v1/
│   │       ├── auth.py
│   │       ├── users.py
│   │       ├── chat.py
│   │       ├── documents.py
│   │       └── settings.py
│   │
│   ├── core/
│   │   ├── config.py
│   │   ├── security.py
│   │   ├── logger.py
│   │   └── exceptions.py
│   │
│   ├── database/
│   │   ├── connection.py
│   │   ├── base.py
│   │   └── session.py
│   │
│   ├── models/
│   ├── schemas/
│   ├── services/
│   ├── repositories/
│   ├── dependencies/
│   ├── middleware/
│   ├── utils/
│   └── main.py
│
├── tests/
├── requirements.txt
└── .env
Architecture Layers
API Layer

Responsibilities:

Receive requests
Validate input
Return responses

Example:

POST /auth/login
Service Layer

Contains business logic.

Examples:

Login user
Upload document
Generate AI response
Save chat history

Services should not directly interact with the frontend.

Repository Layer

Handles database operations.

Examples:

Get user by email
Save chat
Fetch documents

This keeps SQL logic separate from business logic.

Database Layer

Responsibilities:

Database connection
Session management
Models
Migrations
Core Layer

Contains:

Configuration
JWT
Logging
Security
Exception handlers
Request Lifecycle
Client

↓

API Route

↓

Validation (Pydantic)

↓

Service Layer

↓

Repository Layer

↓

Database

↓

Service Layer

↓

JSON Response
Dependency Injection

FastAPI's dependency injection will be used for:

Database session
Authentication
Current user
Settings

Benefits:

Cleaner code
Easier testing
Better modularity
Authentication Flow
User Login

↓

Validate Credentials

↓

Generate JWT

↓

Return Token

↓

Store Token on Client

↓

Protected Requests

↓

Verify JWT

↓

Return Data
Error Handling

Centralized exception handling for:

Validation errors
Authentication errors
Database errors
AI service errors

Response format:

{
  "success": false,
  "message": "Error description",
  "errors": []
}
Logging Strategy

Log:

API requests
Login attempts
Errors
File uploads
AI requests

Benefits:

Easier debugging
Security auditing
Performance monitoring
Configuration

Environment variables stored in .env

Examples:

DATABASE_URL=
SECRET_KEY=
OPENAI_API_KEY=
JWT_EXPIRE_MINUTES=

Never hardcode secrets.

Security

Use:

JWT Authentication
Password Hashing (bcrypt)
HTTPS (Production)
CORS
Input Validation
SQLAlchemy ORM (avoid raw SQL)
Testing Strategy

Tests will cover:

API endpoints
Services
Authentication
Database operations
Best Practices
Keep routes thin.
Put business logic in services.
Put database logic in repositories.
Use dependency injection.
Validate all input with Pydantic.
Write reusable code.