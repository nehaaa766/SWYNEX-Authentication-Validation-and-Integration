# SWYNEX Authentication, Validation and Integration

A secure Student Management REST API built with Python, FastAPI, SQLite, SQLAlchemy, and Pydantic for SWYNEX Task 3.

## Features

- API-key authentication using the `X-API-Key` request header.
- Protected student CRUD endpoints.
- Public welcome and health-check endpoints.
- Payload validation for student name, email, course, and age.
- Consistent JSON error responses for authentication, validation, missing records, and conflicts.
- SQLite persistence from the database-backed Task 2 project.
- Interactive API documentation using Swagger UI.

## Project structure

```text
SWYNEX-Authentication-Validation-and-Integration/
├── main.py
├── requirements.txt
├── .env.example
├── .gitignore
└── README.md
```

The local `.env` and `students.db` files are generated/created by each developer and are excluded from Git.

## Requirements

- Python 3.10 or newer
- pip

## Local setup

1. Clone the repository:

```bash
git clone https://github.com/YOUR-USERNAME/SWYNEX-Authentication-Validation-and-Integration.git
cd SWYNEX-Authentication-Validation-and-Integration
```

2. Create and activate a virtual environment.

Windows:

```bash
python -m venv .venv
.venv\Scripts\activate
```

macOS/Linux:

```bash
python3 -m venv .venv
source .venv/bin/activate
```

3. Install dependencies:

```bash
pip install -r requirements.txt
```

4. Create your local environment file.

Windows Command Prompt:

```bash
copy .env.example .env
```

macOS/Linux:

```bash
cp .env.example .env
```

Open `.env` and set a private API key. The example key is for local testing only. Do not commit `.env` or share a production API key.

5. Start the server:

```bash
uvicorn main:app --reload
```

API base URL: `http://127.0.0.1:8000`

Swagger documentation: `http://127.0.0.1:8000/docs`

## Authentication

All `/students` routes require the `X-API-Key` header. The key is read from the `API_KEY` environment variable.

Example:

```bash
curl -H "X-API-Key: swynex-local-demo-key-change-me" \
  "http://127.0.0.1:8000/students"
```

Use the exact value configured in your local `.env` file. In Swagger UI, open the protected endpoint's **Parameters** section and enter the `X-API-Key` header value.

A missing or incorrect key returns HTTP `401 Unauthorized`.

## Endpoints

| Method | Endpoint | Authentication | Purpose |
|---|---|---|---|
| GET | `/` | No | Welcome message |
| GET | `/health` | No | Health check |
| POST | `/students` | Yes | Create a student |
| GET | `/students` | Yes | List students |
| GET | `/students/{student_id}` | Yes | Read one student |
| PUT | `/students/{student_id}` | Yes | Update a student |
| DELETE | `/students/{student_id}` | Yes | Delete a student |

## Sample protected requests

Replace the sample key below with the value in your `.env` file.

### Create a student

```bash
curl -X POST "http://127.0.0.1:8000/students" \
  -H "Content-Type: application/json" \
  -H "X-API-Key: swynex-local-demo-key-change-me" \
  -d '{"name":"Aarav Sharma","email":"aarav@example.com","course":"Computer Science","age":20}'
```

### Read all students

```bash
curl -H "X-API-Key: swynex-local-demo-key-change-me" \
  "http://127.0.0.1:8000/students"
```

### Read one student

```bash
curl -H "X-API-Key: swynex-local-demo-key-change-me" \
  "http://127.0.0.1:8000/students/1"
```

### Update a student

```bash
curl -X PUT "http://127.0.0.1:8000/students/1" \
  -H "Content-Type: application/json" \
  -H "X-API-Key: swynex-local-demo-key-change-me" \
  -d '{"course":"Artificial Intelligence","age":21}'
```

### Delete a student

```bash
curl -X DELETE "http://127.0.0.1:8000/students/1" \
  -H "X-API-Key: swynex-local-demo-key-change-me"
```

## Validation rules

- Name and course must contain 2–100 characters and cannot be blank.
- Email must be a valid email address.
- Email addresses are normalized to lowercase and must be unique.
- Age must be an integer between 16 and 100.
- Invalid payloads are rejected before database changes are made.

## Consistent error format

Errors use this structure:

```json
{
  "success": false,
  "error": {
    "code": "UNAUTHORIZED",
    "message": "Missing or invalid API key. Send a valid X-API-Key header.",
    "details": []
  }
}
```

Common status codes:

| Status | Meaning |
|---|---|
| 401 | Missing or invalid API key |
| 404 | Student not found |
| 409 | Duplicate email |
| 422 | Invalid request payload |
| 500 | Unexpected server error |

## Suggested testing checklist

1. Call `GET /health` without a key; it should succeed.
2. Call `GET /students` without a key; expect `401`.
3. Call `GET /students` with the correct key; expect `200`.
4. Create a valid student; expect `201`.
5. Try an invalid email or age; expect `422` with the documented error format.
6. Try creating the same email twice; expect `409`.
7. Update and delete a student using the correct key.

## Technologies

Python, FastAPI, SQLite, SQLAlchemy, Pydantic, python-dotenv, and Uvicorn.

## Learning outcomes

This project demonstrates API-key authentication, access control, request validation, environment-based configuration, consistent error handling, database integration, and protected CRUD operations.

## Author

Created as part of the SWYNEX internship Task 3.
