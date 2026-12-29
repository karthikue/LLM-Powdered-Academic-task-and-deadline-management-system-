# 🎓 CampusFlow AI
### Turn academic chaos into a clear plan.

<p align="center">
  <strong>An LLM-powered academic task planning & deadline management system</strong><br/>
  Convert college announcements into actionable tasks, prioritize what matters, detect schedule conflicts, and build a study plan that adapts when life changes.
</p>

<p align="center">
  <img alt="Python" src="https://img.shields.io/badge/Python-3.11+-3776AB?style=for-the-badge&logo=python&logoColor=white" />
  <img alt="FastAPI" src="https://img.shields.io/badge/FastAPI-Backend-009688?style=for-the-badge&logo=fastapi&logoColor=white" />
  <img alt="React" src="https://img.shields.io/badge/React-18-61DAFB?style=for-the-badge&logo=react&logoColor=black" />
  <img alt="Gemini" src="https://img.shields.io/badge/Google_Gemini-LLM-8E75B2?style=for-the-badge&logo=googlegemini&logoColor=white" />
  <img alt="PostgreSQL" src="https://img.shields.io/badge/PostgreSQL-Database-4169E1?style=for-the-badge&logo=postgresql&logoColor=white" />
</p>

<p align="center">
  <a href="#-why-campusflow-ai">Why CampusFlow</a> ·
  <a href="#-features">Features</a> ·
  <a href="#-architecture">Architecture</a> ·
  <a href="#-getting-started">Get Started</a> ·
  <a href="#-documentation">Documentation</a>
</p>

---

## 💡 Why CampusFlow AI?

Assignments arrive in PDFs. Exam dates appear in circulars. Deadlines are shared in messages. Keeping track of everything manually is difficult—and missing one important date can be costly.

**CampusFlow AI brings academic work into one intelligent workspace.**

Upload or process academic announcements and let the system help extract structured tasks, identify dates, and organize the work ahead. Its AI-assisted understanding is paired with deterministic scheduling and validation logic, so planning decisions are not left entirely to an LLM.

## ✨ Features

| Capability | What it does |
|---|---|
| 📄 **Announcement understanding** | Processes academic documents and announcements to identify useful task information. |
| 🧠 **LLM-powered extraction** | Uses Google Gemini to turn natural-language instructions into structured academic activities. |
| 🔎 **Retrieval-Augmented Generation** | Uses ChromaDB-backed retrieval to provide relevant document context and source-aware answers. |
| 🛡️ **Four-layer guardrails** | Adds input checks, output grounding, human review, and scheduling safeguards. |
| 🎯 **Task prioritization** | Calculates a weighted priority score to help students decide what needs attention first. |
| ⚠️ **Conflict detection** | Identifies overlapping sessions, competing deadlines, and timetable clashes. |
| 🗓️ **Personalized study planner** | Builds priority-aware study blocks with breaks around college availability. |
| 🔄 **Dynamic rescheduling** | Replans affected sessions when tasks change while preserving completed work. |
| 🔔 **Automated reminders** | Uses APScheduler to manage background reminder jobs. |
| 📊 **Progress tracking** | Presents completion indicators, workload summaries, and academic progress views. |
| 👤 **User accounts** | Provides authentication and user-specific academic data. |

## 🧮 How task priority is calculated

CampusFlow AI uses a weighted scoring model documented in the project:

`P = (0.40 × U) + (0.25 × I) + (0.20 × D) + (0.15 × W)`

Where the factors represent the project's urgency, importance, difficulty, and workload inputs. The resulting score helps the planner rank tasks consistently.

## 🏗️ Architecture

The application separates AI-assisted understanding from deterministic planning logic.

```mermaid
flowchart TD
    A[Student] --> B[React + Vite Frontend]
    B --> C[FastAPI Backend]
    C --> D[Document Processing / OCR]
    D --> E[Gemini LLM Extraction]
    E --> F[Guardrails + Human Review]
    C --> G[RAG Service]
    G --> H[ChromaDB Vector Store]
    F --> I[Validated Academic Tasks]
    I --> J[PostgreSQL]
    I --> K[Priority & Conflict Engines]
    K --> L[Study Planner]
    L --> M[APScheduler Reminders]
    M --> B
```

### Design principles

- **AI for language, code for decisions:** Gemini assists with interpreting unstructured content; Python services handle scoring, date calculations, conflict checks, and schedule generation.
- **Validation before persistence:** Extracted information passes through guardrails and review workflows before it becomes trusted academic data.
- **User-aware data:** Authenticated user context is used to isolate academic records and retrieval data.
- **Modular backend:** API routers, services, schemas, and database models are organized by responsibility.

## 🧰 Tech Stack

| Layer | Technologies |
|---|---|
| Frontend | React 18, Vite 5, Tailwind CSS, React Router, Axios, Lucide React, Recharts |
| Backend | Python 3.11+, FastAPI, Uvicorn, Pydantic v2 |
| LLM | Google GenAI SDK, Gemini model configured through environment variables |
| RAG & embeddings | ChromaDB, sentence-transformer embeddings |
| Document processing | PyMuPDF, Pillow, Tesseract OCR |
| Database | PostgreSQL, SQLAlchemy 2, Alembic; SQLite fallback for isolated tests |
| Scheduling | APScheduler |
| Testing | Pytest, HTTPX |

## 🚀 Getting Started

### Prerequisites

- Python 3.11 or later
- Node.js 18 or later and npm
- A Google Gemini API key
- PostgreSQL for the primary database (the project also documents an SQLite fallback for local development/testing)
- Tesseract OCR installed and available on your system if OCR is required

### 1. Clone the repository

```bash
git clone https://github.com/karthikue/LLM-Powdered-Academic-task-and-deadline-management-system-.git
cd LLM-Powdered-Academic-task-and-deadline-management-system-
```

### 2. Configure the backend

Create your local environment file from the example:

**Windows PowerShell**
```powershell
Copy-Item backend/.env.example backend/.env
```

**macOS / Linux**
```bash
cp backend/.env.example backend/.env
```

Edit `backend/.env` and set your own values. At minimum, configure a secure JWT secret and your Gemini API key:

```env
DATABASE_URL=postgresql+psycopg2://USER:PASSWORD@localhost:5432/campusflow_db
USE_SQLITE_FALLBACK=true
JWT_SECRET=replace-with-a-long-random-secret
GEMINI_API_KEY=your-gemini-api-key
GEMINI_MODEL=gemini-3.5-flash-lite
```

Do not commit your real `.env`, API keys, passwords, or production secrets.

### 3. Install backend dependencies

```bash
python -m venv .venv
```

Activate the virtual environment:

**Windows PowerShell**
```powershell
.\.venv\Scripts\Activate.ps1
```

**macOS / Linux**
```bash
source .venv/bin/activate
```

Install dependencies and set the project root on the Python path:

```bash
pip install -r backend/requirements.txt
```

### 4. Start the backend

Run from the repository root:

```bash
```powershell
$env:PYTHONPATH = "."
python -m uvicorn backend.app.main:app --reload --host 127.0.0.1 --port 8000
```

API documentation:
- Swagger UI: http://127.0.0.1:8000/docs
- ReDoc: http://127.0.0.1:8000/redoc

### 5. Install and start the frontend

Open a second terminal:

```bash
cd frontend
npm install
npm run dev
```

Open the local URL printed by Vite (typically http://localhost:5173).

### 6. Run tests

From the repository root, with the backend dependencies installed:

```bash
python -m pytest backend/tests -v
```

Optional evaluation scripts included in the project:

```bash
python dataset/evaluate_prompts.py
python dataset/evaluate_dataset.py
```

## 📈 Project Results & Evaluation

CampusFlow AI was evaluated using the **CAAD (CampusFlow Academic Announcement Dataset)** benchmark, containing **100 realistic academic circulars across six core categories**. The project report records the following results using Gemini 3.5 Flash-Lite.

### Academic announcement understanding

| Metric | Target | Measured result | Outcome |
|---|---:|---:|---|
| Task identification precision | ≥ 80.00% | **82.17%** | Exceeded |
| Task identification recall | ≥ 85.00% | **88.33%** | Exceeded |
| Task identification F1-score | ≥ 80.00% | **85.14%** | Exceeded |
| Category classification accuracy | ≥ 90.00% | **94.34%** | Exceeded |
| Deadline exact-match / grounding accuracy | ≥ 75.00% | **77.78%** | Exceeded |
| Ambiguity detection performance | ≥ 75.00% | **80.00%** | Exceeded |
| Structured JSON validity | 100.00% | **100.00%** | Perfect |

### RAG impact: retrieval-augmented vs. isolated context

The evaluation report compares document-grounding performance with and without ChromaDB-backed retrieval.

| Evaluation metric | Non-RAG | RAG-augmented | Difference |
|---|---:|---:|---:|
| Contextual grounding accuracy | 42.50% | **91.20%** | **+48.70 percentage points** |
| Hallucination rate | 28.40% | **2.10%** | **−26.30 percentage points** |
| Missing-date ambiguity flagging | 65.00% | **89.50%** | **+24.50 percentage points** |
| Source document attribution | 0.00% | **100.00%** | **+100.00 percentage points** |

### Automated testing

<badge color="success">24 / 24 tests passed</badge>

The project's testing report records **24 passing Pytest tests, zero failures, and zero warnings**, with an execution time of **7.95 seconds**. Coverage includes authentication, announcement extraction, guardrails, task prioritization, conflict detection, study planning, RAG retrieval and isolation, API routes, and an end-to-end workflow.

Run the tests locally:

```bash
python -m pytest backend/tests -v
```

### What these results demonstrate

- The announcement benchmark exceeded the stated target for all reported task extraction, classification, deadline grounding, and ambiguity metrics.
- RAG-augmented retrieval showed stronger contextual grounding and source attribution in the reported comparison.
- The automated test suite passed all 24 tests in the recorded evaluation run.

*Results above are taken from the project's included evaluation report and benchmark documentation. They are reported project results, not an independent reproduction or guarantee of performance in every deployment. Re-run the evaluation scripts and test suite to verify them in your environment.*

## 📁 Project Structure

```text
.
├── backend/
│   ├── app/
│   │   ├── core/          # Configuration, dependencies, security
│   │   ├── database/      # Database connection and base
│   │   ├── models/        # SQLAlchemy models
│   │   ├── routers/       # FastAPI endpoints
│   │   ├── scheduler/     # Reminder jobs
│   │   ├── schemas/       # Pydantic schemas
│   │   └── services/      # AI, RAG, planning, priority, guardrails
│   ├── alembic/           # Database migrations
│   ├── tests/             # Automated tests
│   └── requirements.txt
├── frontend/
│   └── src/
│       ├── components/    # Shared UI components
│       ├── context/       # React context
│       ├── pages/         # Application screens
│       └── services/      # API client
├── dataset/               # Dataset and evaluation scripts
├── docs/                  # Technical project documentation
└── README.md
```

## 📚 Documentation

Explore the detailed project documents:

- [Project overview](docs/project_overview.md)
- [System architecture](docs/system_architecture.md)
- [Database design](docs/database_design.md)
- [Algorithm design](docs/algorithm_design.md)
- [LLM methodologies](docs/llm_methodologies.md)
- [Prompt engineering](docs/prompt_engineering.md)
- [RAG implementation](docs/rag_implementation.md)
- [Guardrail implementation](docs/guardrail_implementation.md)
- [API documentation](docs/api_documentation.md)
- [Testing and evaluation](docs/testing_and_evaluation.md)
- [Requirements traceability](docs/requirements_traceability.md)
- [Development status](docs/development_status.md)

## 🔐 Security Notes

- Keep `backend/.env` out of version control.
- Use a unique, strong `JWT_SECRET` outside local experiments.
- Restrict database credentials and API keys to the minimum required access.
- Review uploaded documents and extracted data before relying on generated deadlines.
- Configure CORS and deployment settings for your own environment before exposing the application publicly.

## 🛣️ Future Improvements

Potential next steps include deployment automation, richer observability, expanded document-format support, stronger end-to-end test coverage, and additional integrations with academic platforms.

## 🤝 Contributing

Contributions, bug reports, and suggestions are welcome. For substantial changes, open an issue first to discuss the proposal, then submit a pull request with a clear description and relevant tests.

## 📄 License

No license file was included in the supplied project archive. Unless a license is added, the project is not explicitly open-sourced for reuse. Add a license that reflects the project owner's intentions before inviting reuse or redistribution.

---

<p align="center">
  <strong>Built to help students spend less time tracking deadlines—and more time learning.</strong><br/>
  ⭐ If CampusFlow AI is useful to you, consider starring the repository.
</p>
