# System Architecture

Fika is structured as a client-server application with a modular AI backend.

## 🧩 Architecture Components

- **Frontend (iOS App – SwiftUI):**  
  Handles task input, mood logging, scheduling display, and insights.

- **Backend (FastAPI in Python):**  
  Processes user data, runs scheduling logic, and exposes RESTful endpoints.

- **Database (PostgreSQL):**  
  Stores user profiles, tasks, stress logs, and AI-adjusted schedules.

- **AI Module:**  
  Uses reinforcement learning and historical trends to adapt user schedules.

## 🔄 Flow Diagram

```mermaid
graph LR
A[User Input] --> B[iOS App (SwiftUI)]
B --> C[FastAPI Backend]
C --> D[PostgreSQL DB]
C --> E[AI/ML Models]
E --> C
