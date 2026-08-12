# Open AI Competitive Landscape
[![License: MIT](https://img.shields.io/badge/License-MIT-yellow.svg)](https://opensource.org/licenses/MIT)
[![Python: 3.9+](https://img.shields.io/badge/Python-3.9+-blue.svg)](https://www.python.org/downloads/)
[![React: 18+](https://img.shields.io/badge/React-18+-blue.svg)](https://reactjs.org/)

## Executive Overview
The Open AI Competitive Landscape project visualizes the competitive landscape of OpenAI with interactive charts and metrics, showcasing the rise of open Chinese models. This project utilizes a FastAPI backend and a React frontend with Tailwind CSS for styling.

## Feature Breakdown
* FastAPI backend with in-memory data store
* React frontend with interactive charts and metrics
* Tailwind CSS for styling
* CORS enabled for local communication between frontend and backend

## API Contract Summary
The following API endpoints are available:
* `POST /reset`: Resets the in-memory data store
* `POST /submit`: Submits data to the in-memory data store
* `GET /data`: Retrieves data from the in-memory data store

## End-to-End System Architecture Flow Diagram
```mermaid
graph LR
    A[User] -->|Interacts with| B[React Frontend]
    B -->|Sends request to| C[FastAPI Backend]
    C -->|Processes request| D[In-Memory Data Store]
    D -->|Returns data to| C
    C -->|Returns data to| B
    B -->|Renders data to| A
    C -->|Updates in-memory data store| D
    D -->|Triggers update of| B
    B -->|Updates UI| A
    A -->|Sees updated UI| B
```

## Running the Project
### Backend
1. Install required packages: `pip install -r requirements.txt`
2. Start the backend: `uvicorn backend.app:app --reload --port 8000`

### Frontend
1. Change into the frontend directory: `cd frontend`
2. Install required packages: `npm install`
3. Start the frontend: `npm run dev`

### CORS
CORS (Cross-Origin Resource Sharing) is enabled in the FastAPI backend to allow local communication between the React frontend and the backend. This allows the frontend to send requests to the backend and receive responses, even though they are running on different ports.

## Step-by-Step Commands
1. Install backend packages: `pip install -r requirements.txt`
2. Start the backend: `uvicorn backend.app:app --reload --port 8000`
3. Change into the frontend directory: `cd frontend`
4. Install frontend packages: `npm install`
5. Start the frontend: `npm run dev`
6. Open a web browser and navigate to `http://localhost:5173` to view the React frontend
7. Interact with the frontend to send requests to the backend and view the responses.