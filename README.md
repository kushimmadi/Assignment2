# Tutorial 10 - Todo App (MongoDB + FastAPI + React)

## Prerequisites

- Python 3.x
- Node.js & npm
- MongoDB running locally on port `27017` (with username `root`, password `root`)
- MongoDB Compass (optional, for viewing the database)

---

## Backend Setup

1. **Create and activate the virtual environment** (only needed once):
   ```powershell
   cd backend
   python -m venv .venv
   ```

2. **Activate the virtual environment:**
   ```powershell
   Set-ExecutionPolicy -Scope Process -ExecutionPolicy RemoteSigned
   & ".\backend\.venv\Scripts\Activate.ps1"
   ```

3. **Install dependencies** (only needed once):
   ```powershell
   cd backend
   python -m pip install pymongo python-dotenv fastapi uvicorn bcrypt PyJWT python-multipart
   ```

4. **Configure environment variables:**
   Ensure `backend/.env` exists with the following content:
   ```
   db_username=root
   db_password=root
   db_host=localhost
   db_port=27017
   db_auth_source=admin
   db_name=tododb
   todos_collection_name=todos
   users_collection_name=users
   SECRET_KEY=supersecretkey123changeme
   ```

5. **Run the backend:**
   ```powershell
   cd backend
   & ".venv\Scripts\uvicorn.exe" mongo_app:app --reload
   ```
   Backend runs at: http://127.0.0.1:8000

---

## Frontend Setup

1. **Install dependencies** (only needed once):
   ```powershell
   cd frontend
   npm install
   ```

2. **Run the frontend:**
   ```powershell
   node "frontend\node_modules\vite\bin\vite.js" "frontend"
   ```
   Frontend runs at: http://localhost:5173

---

## Test Accounts

| Email                   | Password   | Role  |
|-------------------------|------------|-------|
| admin@example.com       | admin      | admin |
| testuser@example.com    | testuser   | user  |

These accounts are created automatically on first backend startup.

---

## MongoDB Compass

To view the database in MongoDB Compass, connect using:
```
mongodb://root:root@localhost:27017/?authSource=admin
```
The database is named `tododb` and contains `todos` and `users` collections.
