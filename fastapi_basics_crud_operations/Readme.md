# FastAPI Basics — CRUD Operations

A simple REST API built with **FastAPI** to learn the basics of CRUD operations. The API manages a collection of teas, supporting Create, Read, Update, and Delete endpoints.

## Tech Stack

- **FastAPI** — Web framework
- **Pydantic** — Data validation via models
- **Uvicorn** — ASGI server

## API Endpoints

| Method   | Route             | Description          |
| -------- | ----------------- | -------------------- |
| `GET`    | `/`               | Welcome message      |
| `GET`    | `/teas`           | List all teas        |
| `POST`   | `/teas`           | Add a new tea        |
| `PUT`    | `/teas/{tea_id}`  | Update a tea by ID   |
| `DELETE` | `/teas/{tea_id}`  | Delete a tea by ID   |

## Getting Started

### 1. Create & activate a virtual environment

```bash
python -m venv venv

# Windows (CMD)
venv\Scripts\activate

# Git Bash / macOS / Linux
source venv/Scripts/activate
```

### 2. Install dependencies

```bash
pip install fastapi uvicorn
```

### 3. Run the server

```bash
uvicorn main:app --reload
```

The API will be available at **http://127.0.0.1:8000**. Interactive docs are at `/docs`.

## Sample Request Body (POST / PUT)

```json
{
  "id": 1,
  "name": "Green Tea",
  "origin": "China"
}
```
