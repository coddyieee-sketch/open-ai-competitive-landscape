# Executive Summary
The open-ai-competitive-landscape project is designed to visualize OpenAI's competitive landscape with interactive charts and metrics, showcasing the rise of open Chinese models. The project utilizes a FastAPI backend, a React frontend, and Tailwind CSS for styling.

## Architecture Overview
The project consists of two main components: the FastAPI backend and the React frontend. The backend is responsible for handling API requests, storing data in-memory, and providing data to the frontend. The frontend is a React application that interacts with the backend API, displays data, and provides a user interface for users to interact with.

### Backend Architecture
The backend is built using FastAPI, a modern Python web framework. It uses in-memory data storage, which means that all data is stored in RAM and is lost when the application restarts. The backend provides API endpoints for the frontend to interact with, including endpoints for submitting data, retrieving data, and resetting the in-memory data store.

### Frontend Architecture
The frontend is a React application built using Vite, a modern development server. It uses Tailwind CSS for styling and provides a user interface for users to interact with. The frontend interacts with the backend API to retrieve and submit data.

## End-to-End Flow Diagram
```mermaid
graph LR
    A[User] -->|Interacts with UI| B[React Frontend]
    B -->|Sends API Request| C[FastAPI Backend]
    C -->|Processes Request| D[In-Memory Data Store]
    D -->|Returns Data| C
    C -->|Returns Response| B
    B -->|Displays Data| A
    C -->|Resets Data Store| D
    D -->|Clears Data| C
```

## API Contracts
The backend provides the following API endpoints:

* `POST /submit`: Submits data to the in-memory data store.
* `GET /retrieve`: Retrieves data from the in-memory data store.
* `POST /reset`: Resets the in-memory data store.

## Frontend Component Architecture
The frontend consists of the following components:

* `App`: The main application component.
* `Dashboard`: A component that displays data retrieved from the backend API.
* `Form`: A component that allows users to submit data to the backend API.
* `Stats`: A component that displays statistics retrieved from the backend API.

## Automated Testing Setup
The project uses Pytest for automated testing. The tests are written in the `test_app.py` file and cover the following scenarios:

* Successful API calls
* Validation errors
* In-memory state modifications

## Step-by-Step Local Running Instructions
To run the project locally, follow these steps:

1. Install the backend packages: `pip install -r requirements.txt`
2. Start the backend: `uvicorn backend.app:app --reload --port 8000`
3. Install the frontend packages: `cd frontend && npm install`
4. Start the frontend: `cd frontend && npm run dev`
5. Open a web browser and navigate to `http://localhost:5173`

Note: CORS allows local communication between the frontend and backend by allowing the frontend to make requests to the backend API. This is configured in the `app.py` file using the `CORSMiddleware`.