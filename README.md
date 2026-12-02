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
playwright install
```

### 3. Calculation-Only Tests (No Database Required)
```bash
pytest tests/unit/test_calculator.py 
```

### 4. PostgreSQL Test Setup & Running Full Test Suite Locally
Start the PostgreSQL container (`User: postgres` / `Password: postgres` / `Database: fastapi_db` on `localhost:5432`, matching `docker-compose.yml`):
```bash
docker compose up -d db  # Run PostgreSQL container in detached mode
docker compose ps        # List all running containers in current project
```

Run the PostgreSQL integration and end-to-end tests:
```bash
pytest tests/integration/
pytest tests/e2e/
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
Run program locally (Requires Database)     
```bash
uvicorn app.main:app --host 0.0.0.0 --port 8000 --reload
``` 
* Go to browser and type: localhost:8000
* This should appear: `Welcome to the Calculations App` with `Please login or register to start using the application.` below.
* The password at registration must follow the pattern `SecurePass123!` with at least `8 characters`; containing:  `lower case letters`, `upper case letters`, `numbers`, and *`special characters`*.  Omitting `special characters` does not return an error to the user and causes the app to behave unexpectedly currently. 


## II. DockerHub & CI/CD 
* DockerHub URL: https://hub.docker.com/r/nosaomoregie/601_m13no
* Matching Docker Image Tag: `nosaomoregie/601_m13no:latest` and `nosaomoregie/601_m13no:<commit-sha>` where 40 character `<commit-sha>` can be found in latest `deploy` under `Actions` in `Run actions/checkout@v4` as the last line.
* Matching Workflow: `CI/CD` (`.github/workflows/test.yml` on branch `main`)

Example docker pull:
```bash
docker pull nosaomoregie/601_m13no:latest
```