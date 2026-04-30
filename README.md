# Jnanik AI — Industrial Intelligence Platform

An agentic AI system for real-time industrial machine monitoring, predictive maintenance, and automated alerting. Built for the Hackmalenadu Hackathon.

## What It Does

Jnanik AI continuously monitors industrial machines (CNC units, pumps, conveyors) using a full **Observe → Analyze → Decide → Act → Notify → Learn** pipeline:

- Detects anomalies (spikes, drifts, multi-sensor failures) in real time
- Calculates risk scores and predicts time-to-failure
- Automatically assigns technicians and schedules maintenance
- Sends push notifications via ntfy.sh, Gmail, and Telegram
- Learns machine baselines over time using online EMA updates
- Role-based access for Managers, Technicians, and Operators

## Tech Stack

**Backend** — Python, FastAPI, Uvicorn, NumPy, Pandas, SSE (Server-Sent Events)  
**Frontend** — React 19, Vite, Tailwind CSS v4, Recharts, Framer Motion, Zustand

## Project Structure

├── backend/ │ ├── main.py # Core AI agent — observe, analyze, decide, act │ ├── notifier.py # Multi-channel notifications (ntfy, Gmail, Telegram) │ ├── notify_config.py # Notification credentials config │ ├── data.csv # Historical sensor data (40k+ rows) │ └── requirements.txt └── industrial-dashboard/ └── src/ ├── pages/ # Dashboard, Planner, FleetCenter, Analytics, AI Assistant ├── components/ # Navbar, RoleLogin, charts └── store/ # Zustand state management


## Getting Started

### Prerequisites
- Python 3.10+
- Node.js 18+

### Backend

```bash
cd backend
pip install -r requirements.txt
pip install httpx
python -m uvicorn main:app --port 8000
Frontend
Open a second terminal:

cd industrial-dashboard
npm install
npm run dev
Then open http://localhost:5173

Roles
| Role | Access | |------|--------| | Manager | Full access — all pages, AI assistant, analytics | | Technician | Dashboard + Maintenance Planner | | Operator | Live dashboard only |

Data Modes
Switch between modes from the dashboard:

Simulation — AI-generated sensor data with realistic degradation patterns
Real — Replay from historical CSV dataset (40k+ rows)
Notifications
Configure backend/notify_config.py to enable:

ntfy.sh — Free push notifications to any device
Gmail — Email alerts to the manager
Telegram — Bot messages to a chat