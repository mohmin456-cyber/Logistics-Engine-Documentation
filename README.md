# 📦 Logistics Tracking & Dispatch Engine

A high-throughput backend system built to process real-time logistics events, manage carrier dispatch flows, and maintain strict transactional state isolation. 

> 🔒 **Note:** The core source code of this engine is kept in a private repository for intellectual property reasons. This public documentation serves as an architectural blueprint, detailing the system design, database models, and asynchronous processing workflows.

---

## 🏗️ System Architecture

The engine is decoupled into a micro-frontend tracking layout and an asynchronous backend core. Heavy simulation tasks are delegated away from the HTTP request-response cycle to ensure optimized API response times.

## 🎨 Frontend Dashboard Layout
The user interface is a single-page responsive tracking dashboard designed for clean data presentation and real-time state feedback.

*   **Framework:** Vanilla JavaScript (Fetch API) & HTML5
*   **Styling:** Tailwind CSS (via CDN)
*   **Key Features:** 
    *   Asynchronous payload fetching from the Django REST API.
    *   Dynamic UI state changes matching the carrier dispatch simulations (`PENDING` ➔ `IN_TRANSIT` ➔ `DELIVERED`).
