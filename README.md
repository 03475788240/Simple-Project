# FastAPI Simple Project

## Setup

1. Install dependencies:
```bash
pip install -r requirements.txt
```

2. Update `.env` file with your database credentials

3. Run the application:
```bash
uvicorn main:app --reload
```

4. Access the API:
- API: http://localhost:8000
- Docs: http://localhost:8000/docs

## Endpoints

- `GET /` - Welcome message
- `POST /users/` - Create a new user
- `GET /users/` - Get all users
- `GET /users/{user_id}` - Get user by ID
