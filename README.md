To-Do List App Backend API

RESTful backend API for a To-Do List application built with Node.js, Express, and MongoDB (Mongoose).

Features
- Create a task (POST /api/tasks)
- Fetch all tasks (GET /api/tasks)
- Update a task (PUT /api/tasks/:id)
- Delete a task (DELETE /api/tasks/:id)

Setup & Run Locally
1. Install dependencies:
   npm install

2. Create a .env file in the root folder:
   PORT=5000
   MONGO_URI=mongodb://127.0.0.1:27017/todo-db

3. Start the server:
   node server.js

API Endpoints
- POST /api/tasks — Body: { "title": "Task title", "description": "Optional" }
- GET /api/tasks — Returns tasks sorted by newest first
- PUT /api/tasks/:id — Update title, description, or status (pending | completed)
- DELETE /api/tasks/:id — Deletes a task by ID
-
