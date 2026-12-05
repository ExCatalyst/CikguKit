# CikguKit

Admin helper for Malaysian primary school teachers. The teacher enters a class list once, then uses it to produce:

- **RPH** (Rancangan Pengajaran Harian, daily lesson plan) as a PDF
- **PBD** (Pentaksiran Bilik Darjah, classroom assessment) TP 1–6 grid and class report as a PDF
- **Attendance**: one-click daily register, monthly totals and a monthly report as a PDF

Hackathon MVP. No login, no KPM integration. All data stays in one JSON file on the teacher's own PC.

## Stack

| Part | Tech |
|---|---|
| Front end | React 18 + Vite (`frontend/`) |
| Back end | Python 3.10+, FastAPI (`backend/`) |
| PDF | Jinja2 HTML templates rendered with xhtml2pdf |
| Storage | One local JSON file (default `~/CikguKit/cikgukit-data.json`) |

The app runs locally: the Python back end reads and writes the JSON file and builds the PDFs; the browser only talks to `localhost`. Nothing is sent to an outside server (PRD DATA-3).

## Run it (development)

Two terminals.

```bash
# 1. back end  (http://localhost:8000)
cd backend
python -m venv .venv
# Windows: .venv\Scripts\activate    macOS/Linux: source .venv/bin/activate
pip install -r requirements.txt
python -m app --reload
```

```bash
# 2. front end (http://localhost:5173, proxies /api to the back end)
cd frontend
npm install
npm run dev
```

## Run it (demo day, one command)

```bash
cd frontend && npm install && npm run build   # builds frontend/dist
cd ../backend && python -m app                # serves the built app at http://localhost:8000 and opens the browser
```

## Where the data lives

- Default file: `~/CikguKit/cikgukit-data.json` (a `.bak` copy of the previous save sits next to it)
- Override: set `CIKGUKIT_DATA=/path/to/file.json`
- On first run with no file, the app loads sample data (class 4 Bestari) so the demo has something to show.

## Tests

```bash
cd backend && pytest
```

## PRD coverage

| ID | Where |
|---|---|
| CS-1..CS-5 | `frontend/src/views/ClassesView.jsx` |
| RPH-1..RPH-7 | `frontend/src/views/RphView.jsx`, `backend/app/pdf/templates/rph.html` |
| PBD-1..PBD-5 | `frontend/src/views/PbdView.jsx`, `backend/app/pdf/templates/pbd.html` |
| PBD-6 (OQ) | TP distribution bars on screen and a TP count table in the PDF; mid-year/end-year and per-student reports not built |
| ATT-1..ATT-3 | `frontend/src/views/AttendanceView.jsx`, `backend/app/pdf/templates/attendance.html` |
| DATA-1..DATA-3 | `backend/app/storage.py`, `frontend/src/views/DataView.jsx` |

### Open questions and the choice this code makes for now

| Open question | Current choice | Where to change it |
|---|---|---|
| Overall TP entered or calculated | Teacher enters it; a "Fill from average" button suggests a value | `PbdView.jsx` |
| Language split | Screens and PDFs both follow the EN/BM switch | `frontend/src/i18n.js`, `backend/app/pdf/labels.py` |
| Saving the JSON file | Runs locally; Python writes the file; download/upload also offered | `backend/app/storage.py` |
| Attendance report format | Totals table + daily ✓/✗ grid | `attendance.html` |
| RPH template | Follows the practicum sample's sections | `rph.html` |
