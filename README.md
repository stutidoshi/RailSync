# RailSync-AI

<img width="1280" height="620" alt="1" src="https://github.com/user-attachments/assets/487d77e4-3ce4-415a-841f-f291ad0e1775" />


AI-powered automatic block planning and operations control centre prototype built for **Smart India Hackathon 2026** (Transportation & Logistics).

## The Problem
Maintenance activities across Indian Railways departments are often scheduled independently. Without a shared timeline, teams run into overlapping track block conflicts, wasted maintenance windows, and unplanned delays.

## What RailSync-AI Does
Brings departmental maintenance requests onto a single platform using priority scoring and constraint-based scheduling so planners can visualize conflicts, manage critical blocks, and replan in real time.

### Key Features
- **Operations Dashboard:** Overview of maintenance blocks, conflicts, and asset availability.
- **Interactive Gantt Schedule:** Timeline view for tracking and adjusting allocated blocks.
- **Priority Engine & Optimizer:** Ranks and schedules requests while reducing overlaps.
- **Critical & Replanning Views:** Dedicated workflows for high-priority blocks and schedule adjustments.
- **Request Intake:** Form-based flow to submit new departmental maintenance requests.

## Tech Stack
- **Backend:** Python (`main.py`, `database.py`, `optimizer.py`, `priority_engine.py`)
- **Frontend:** React + Vite (`Dashboard`, `Gantt`, `Schedule`, `Critical`, `Replanning`, `AddRequest`)

## Project Structure
```text
RailSync/
├── backend/
│   ├── main.py
│   ├── database.py
│   └── services/
│       ├── optimizer.py
│       └── priority_engine.py
└── frontend/
    └── src/
        ├── components/Sidebar.jsx
        └── pages/
            ├── Dashboard.jsx
            ├── Gantt.jsx
            ├── Schedule.jsx
            ├── Critical.jsx
            ├── Replanning.jsx
            └── AddRequest.jsx
