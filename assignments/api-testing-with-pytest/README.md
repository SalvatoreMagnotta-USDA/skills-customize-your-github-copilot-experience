# 📘 Assignment: Testing a FastAPI Task Tracker with pytest

## 🎯 Objective

Use pytest and FastAPI's TestClient to verify that the Task Tracker API behaves as expected, including successful requests, request validation, and missing-task errors.

## 📝 Tasks

### 🛠️ Set Up the Test Client

#### Description
Build on the completed [FastAPI REST API assignment](../fastapi-rest-apis/README.md). Install the testing dependencies and prepare a pytest test file that sends requests directly to the API without starting a separate server.

#### Requirements
Completed program should:

- Install `pytest` and `httpx` with `python -m pip install pytest httpx`
- Create a test file named `test_starter_code.py` alongside `starter_code.py` in the FastAPI assignment folder
- Import the FastAPI app and create a `TestClient` for it
- Run the tests from the FastAPI assignment folder with `python -m pytest`


### 🛠️ Test Task Routes and Error Handling

#### Description
Write independent tests for the Task Tracker API's CRUD routes and the validation and not-found behavior defined in the API assignment.

#### Requirements
Completed program should:

- Verify `GET /tasks` returns a JSON list and that creating a task returns its `id`, `title`, and `completed` values
- Verify `GET /tasks/{task_id}` and `PUT /tasks/{task_id}` return the expected task data
- Verify `DELETE /tasks/{task_id}` returns HTTP status `204`
- Verify an empty task title is rejected with HTTP status `422`
- Verify a request for a task ID that does not exist returns HTTP status `404`
- Create the data each test needs so tests do not depend on execution order
