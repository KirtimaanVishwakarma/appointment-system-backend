# Appointment System Backend

A REST API for managing appointment bookings, customers, providers, services, availability, roles, and administrative operations. The API is built with FastAPI, SQLAlchemy, and PostgreSQL.

## Requirements

- Python 3.10 or later
- PostgreSQL
- Git

## Setup

### 1. Get the project

If you have not already downloaded the project:

```bash
git clone https://github.com/KirtimaanVishwakarma/appointment-system-backend.git
cd appointment-system-backend
```

Run the following commands from the project root (the directory containing `requirements.txt`).

### 2. Create and activate a virtual environment

**Windows PowerShell**

```powershell
python -m venv .venv
.\.venv\Scripts\Activate.ps1
```

**macOS / Linux**

```bash
python3 -m venv .venv
source .venv/bin/activate
```

If PowerShell prevents environment activation, you can run the environment's Python directly instead: `.venv\Scripts\python.exe -m pip install -r requirements.txt` and `.venv\Scripts\python.exe -m uvicorn app.main:app --reload`.

### 3. Install dependencies

```bash
python -m pip install --upgrade pip
python -m pip install -r requirements.txt
```

### 4. Create a PostgreSQL database

Start PostgreSQL, then create a database named `appointment_system`. For example, connect with `psql` and run:

```sql
CREATE DATABASE appointment_system;
```

You can also create the database using a PostgreSQL GUI such as pgAdmin.

### 5. Configure environment variables

Create a `.env` file in the project root, alongside `requirements.txt`, with the following values:

```dotenv
DATABASE_URL=postgresql://YOUR_POSTGRES_USER:YOUR_POSTGRES_PASSWORD@localhost:5432/appointment_system
JWT_TOKEN_EXPIRE=30
JWT_ALGORITHIM=HS256
JWT_SECRET_KEY=replace_with_a_random_secret
```

Replace the PostgreSQL username and password with your local database credentials. `JWT_TOKEN_EXPIRE` is the token lifetime in minutes. Generate a random secret with:

```bash
python -c "import secrets; print(secrets.token_hex(32))"
```

Use the printed value for `JWT_SECRET_KEY`. Keep `.env` private; do not commit real credentials or secret keys. If your PostgreSQL password contains URL-reserved characters, URL-encode those characters in `DATABASE_URL`.

## Run the API

From the project root, with the virtual environment active:

```bash
uvicorn app.main:app --reload
```

The development server is available at <http://127.0.0.1:8000>.

- Health check: <http://127.0.0.1:8000/>
- Interactive API documentation (Swagger UI): <http://127.0.0.1:8000/docs>
- Alternative API documentation (ReDoc): <http://127.0.0.1:8000/redoc>

The application creates its database tables on startup. The API documentation lists the available endpoints and request/response formats; use it to register or log in and authorize requests that require authentication.

## Troubleshooting

- **Database connection error:** Confirm PostgreSQL is running, the `appointment_system` database exists, and `DATABASE_URL` contains the correct host, port, username, and password.
- **Missing settings error at startup:** Confirm `.env` is in the project root and contains all four setting names exactly as shown above.
- **`ModuleNotFoundError`:** Activate the virtual environment and install dependencies with `python -m pip install -r requirements.txt`.
- **Port 8000 is already in use:** Start the server on another port, for example `uvicorn app.main:app --reload --port 8001`.
