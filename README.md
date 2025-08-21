# FastAPI Todo List API

This is a simple CRUD API for a todo list using FastAPI.

## How to Run

1. Install dependencies (already installed):
   - fastapi
   - uvicorn

2. Jalankan server dengan perintah berikut:

```
/Users/hanwhalife/pyhton/fast-api/todo-list-api/.venv/bin/uvicorn main:app --reload
```

3. Buka dokumentasi interaktif di browser:
   - http://127.0.0.1:8000/docs

## Endpoints
- `POST /todos` : Tambah todo
- `GET /todos` : Lihat semua todo
- `GET /todos/{todo_id}` : Lihat todo tertentu
- `PUT /todos/{todo_id}` : Update todo
- `DELETE /todos/{todo_id}` : Hapus todo
