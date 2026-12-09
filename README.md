# Project Setup

## I. Run or Test Locally
Requires:
* Python 3.10
* Docker Desktop 

### 1. Create & Activate Environment  

```bash
python3.10 -m venv venv    # Pin to v3.10
source venv/bin/activate   # Mac/Linux
venv\Scripts\activate.bat  # Windows
```

### 2. Install Dependencies & Playwright Browsers
```bash
pip install -r requirements.txt
playwright install --with-deps chromium
```
This downloads the Chromium browser used by the Playwright tests and, with `--with-deps`, the operating-system libraries it needs. On Linux/WSL (Ubuntu/Debian) these are installed with `apt-get`, so it asks for your `sudo` password; on macOS there is nothing extra to install; on Windows it may add the Windows Media Feature Pack.

### 3. Calculation-Only Tests (No Database Required)
```bash
pytest tests/unit/
```
When only unit tests are collected, the test setup skips the database, so these run with PostgreSQL stopped. Any run that includes integration or e2e tests needs the database (step 4).

### 4. PostgreSQL Test Setup & Running Full Test Suite Locally
Start the PostgreSQL container (`User: postgres` / `Password: postgres` / `Database: fastapi_db` on `localhost:5432`, matching `docker-compose.yml`):
```bash
docker compose up -d db  # Run PostgreSQL container in detached mode
docker compose ps        # List all running containers in current project
```

Tests always run against a separate test database, never `fastapi_db`, because the test setup drops all tables. By default this is `fastapi_test_db` (created by `init-db.sh`); set `TEST_DATABASE_URL` (in the environment or `.env`) to use a different one.

Run the PostgreSQL integration and end-to-end tests:
```bash
pytest tests/integration/
pytest tests/e2e/
```
`tests/e2e/test_auth_ui.py` holds the Playwright browser tests for registration and login (they use the Chromium installed in step 2). To list each browser test by name:
```bash
pytest tests/e2e/test_auth_ui.py -v
```
Run all tests (Requires Database):
```bash
pytest 
```

### 5. Container Order
Start and initialize the db container before running the full stack to ensure correct initialization:
```bash
docker compose up -d db
docker compose stop db
docker compose up --build
```
Run the final command in a split terminal without `-d` if live log auditing is needed.


### 6. Run Application Locally & Connect to Front End
Stop processes using port 8000 (use to free port): 
```bash
sudo fuser -k 8000/tcp
```
#### JWT secrets (optional, recommended)
The app signs login tokens with two secrets, `JWT_SECRET_KEY` and `JWT_REFRESH_SECRET_KEY` (at least 32 characters each). If they are not set, the app generates random ones each time it starts and logs a warning. It still works, but **everyone is logged out whenever the app restarts**, including every automatic restart from `--reload` after a code change. Setting them in a `.env` file in the project root keeps logins working across restarts. `.env` is git-ignored, so the secrets are never committed.

**Run these two commands once in your terminal, from the project root.** Do not paste them into a file: each command generates a random secret and adds it to `.env` for you, creating the file if needed.
```bash
echo "JWT_SECRET_KEY=$(python3 -c 'import secrets; print(secrets.token_urlsafe(32))')" >> .env
echo "JWT_REFRESH_SECRET_KEY=$(python3 -c 'import secrets; print(secrets.token_urlsafe(32))')" >> .env
```
Afterwards `.env` should contain exactly two lines like these, each with a different random value of about 43 characters:
```
JWT_SECRET_KEY=Xq3v...random...
JWT_REFRESH_SECRET_KEY=Pm8t...random...
```
* If you run the commands again, delete the old lines first, because `>>` adds lines rather than replacing them.
* If the `echo` commands don't work in your shell (e.g. Windows Command Prompt), run `python -c "import secrets; print(secrets.token_urlsafe(32))"` twice and paste the two values into `.env` in the format above.
* Leave the file's permissions as created (readable): `docker compose` mounts the project folder into the container, where the app runs as a different user and must be able to read `.env`.
* The test suite and `docker-compose.yml` don't need `.env`; `docker-compose.yml` sets its own development values.

Run program locally (Requires Database)     
```bash
uvicorn app.main:app --host 0.0.0.0 --port 8000 --reload
``` 
* Go to browser and type: localhost:8000
* This should appear: `Welcome to the Calculations App` with `Please login or register to start using the application.` below.
* The password at registration must follow the pattern `SecurePass123!` with at least `8 characters`; containing:  `lower case letters`, `upper case letters`, `numbers`, and *`special characters`* (one of `!@#$%^&*()_+-=[]{}|;:,.<>?`). The registration page checks all of these before submitting, and any error the server returns is shown as a readable message.


## II. DockerHub & CI/CD 
* DockerHub URL: https://hub.docker.com/r/nosaomoregie/601_m13no
* Matching Docker Image Tag: `nosaomoregie/601_m13no:latest` and `nosaomoregie/601_m13no:<commit-sha>` where 40 character `<commit-sha>` can be found in latest `deploy` under `Actions` in `Run actions/checkout@v4` as the last line.
* Matching Workflow: `CI/CD` (`.github/workflows/test.yml` on branch `main`)

Example docker pull:
```bash
docker pull nosaomoregie/601_m13no:latest
```

The image contains no JWT secrets. It runs without them (generating random ones at startup, so logins reset when the container restarts); pass your own to keep logins across restarts:
```bash
docker run -p 8000:8000 \
  -e DATABASE_URL=postgresql://<user>:<password>@<host>:5432/<db> \
  -e JWT_SECRET_KEY=<random 32+ chars> \
  -e JWT_REFRESH_SECRET_KEY=<random 32+ chars> \
  nosaomoregie/601_m13no:latest
```