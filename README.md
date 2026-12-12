# System Requirements — huddle-app-lite

| | |
|---|---|
| **Version** | 0.1 (draft) |
| **Date** | 2026-11-15 |
| **Status** | For review |
| **Architecture** | See the overview below |

---

## 1. Purpose

A lightweight, self-hosted group scheduling web app inspired by when2meet.com.
An organizer creates an event with proposed dates and a daily time window and
shares a link. Each participant paints the times they're free on a grid. The app
shows a group heatmap and suggests the best meeting times.

The app must **launch locally with one command** and feel **instant**.

---

## Architecture Overview

The browser uses a small vanilla JavaScript interface for grid editing and
heatmap rendering. A single uvicorn process serves the static frontend and
FastAPI routes, keeps scheduling logic separate from I/O, and persists all
application data in one local SQLite database.

```mermaid
flowchart LR
    subgraph Browser
        UI[HTML + CSS + vanilla JS<br/>grid painting, heatmap]
    end
    subgraph "Python process (uvicorn)"
        API[FastAPI routes<br/>main.py]
        SCHED[scheduling.py<br/>pure functions]
        DBL[db.py<br/>sqlite3]
    end
    FILE[(huddle.db<br/>single SQLite file)]

    UI -- "GET static files" --> API
    UI -- "JSON REST + polling" --> API
    API --> SCHED
    API --> DBL
    DBL --> FILE
```

---

## 2. Future Work

- Calendar import (.ics or Google) to auto-fill busy times. This reuses the interval-merge algorithm.
- "If needed" availability (a second, weaker state per slot)
- Organizer-only settings (lock, delete event)
- Optional Docker image for one-line deployment
