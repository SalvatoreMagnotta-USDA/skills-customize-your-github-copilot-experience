# 📘 Assignment: Building REST APIs with FastAPI

## 🎯 Objective

Build a small REST API with FastAPI to practice defining routes, validating request data, and managing resources. By the end, your Task Tracker API will let clients create, view, update, and delete tasks.

## 📝 Tasks

### 🛠️ Create the FastAPI App and List Tasks

#### Description
Use the provided starter code to run a FastAPI application. Add a health-check route and a route that returns all tasks; the task list should be empty when the app first starts.

#### Requirements
Completed program should:

- From the assignment folder, install FastAPI and Uvicorn with `python -m pip install fastapi uvicorn`, then run the app with `uvicorn starter_code:app --reload`
- Return a JSON response such as `{"status": "ok"}` from `GET /health`
- Return the current task collection from `GET /tasks` as a JSON list


### 🛠️ Create Tasks with Validated Data

#### Description
Add an endpoint that lets a client create a task. Use the provided Pydantic request model so FastAPI validates incoming data automatically.

#### Requirements
Completed program should:

- Accept `POST /tasks` with a JSON body containing a non-empty `title` and an optional `completed` value that defaults to `false`
- Assign each new task a unique integer `id` and store it in the task collection
- Return the created task, including its `id`, `title`, and `completed` fields


### 🛠️ Retrieve, Update, and Delete Tasks

#### Description
Add routes for working with one task at a time. Use the task ID in the URL to find the task, and return a clear not-found response when the ID does not exist.

#### Requirements
Completed program should:

- Return a task from `GET /tasks/{task_id}` with its `id`, `title`, and `completed` fields
- Update a task with `PUT /tasks/{task_id}` using a validated request body
- Delete a task with `DELETE /tasks/{task_id}` and return HTTP status `204`
- Return HTTP status `404` when a requested task ID does not exist
