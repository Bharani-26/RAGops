# 🚀 RAGOps — RAG Observability & Evaluation Platform

**Making Retrieval-Augmented Generation systems measurable, observable, and reliable.**

RAGOps is an AI observability and evaluation platform designed to monitor, analyze, and improve the reliability of Retrieval-Augmented Generation (RAG) applications. It combines document ingestion, semantic retrieval, grounded question answering, request tracing, latency analytics, estimated cost tracking, and retrieval evaluation in a unified dashboard.

Rather than focusing solely on generating AI responses, RAGOps provides visibility into how a RAG pipeline performs, helping developers identify retrieval issues, understand operational performance, and evaluate system quality.

---

## 📌 Table of Contents

- [Overview](#-overview)
- [Key Features](#-key-features)
- [Technology Stack](#-technology-stack)
- [System Architecture](#-system-architecture)
- [Evaluation Results](#-evaluation-results)
- [Project Structure](#-project-structure)
- [Getting Started](#-getting-started)
- [Environment Configuration](#-environment-configuration)
- [Running the Application](#-running-the-application)
- [API Documentation](#-api-documentation)
- [Testing](#-testing)
- [Current Limitations](#-current-limitations)
- [Future Improvements](#-future-improvements)
- [Contributing](#-contributing)
- [License](#-license)

---

## 🔍 Overview

RAG applications combine information retrieval with large language models to generate answers grounded in external knowledge. However, evaluating their reliability requires more than checking whether a response was generated.

RAGOps addresses this challenge by providing visibility into retrieval performance, request latency, errors, estimated AI costs, and evaluation results.

The platform supports document-based question answering while providing tools to inspect indexed content, evaluate retrieval behavior, and maintain a history of evaluation runs.

### 🎯 Project Objectives

- Monitor the operational performance of RAG pipelines.
- Evaluate document retrieval quality using a repeatable dataset.
- Track request latency, errors, and available token and cost metrics.
- Inspect vector database content and document metadata.
- Maintain evaluation history and machine-readable reports.
- Support configurable quality thresholds for regression detection.
- Distinguish measured results from unavailable evaluation metrics.

---

## ✨ Key Features

### 📄 Document Ingestion & Processing
- Upload PDF and TXT documents.
- Extract text and split documents into manageable chunks.
- Generate embeddings for semantic retrieval.
- Store document chunks, identifiers, and metadata persistently.

### 🔎 Vector Search & Document Explorer
- Persistent vector storage using ChromaDB.
- Similarity-based document retrieval.
- Explore indexed documents and their chunks.
- Inspect chunk previews and associated metadata.
- Search and filter document records.

### 🤖 Grounded AI Question Answering
- Google Gemini integration for embedding and response-generation operations.
- Retrieve relevant context from indexed documents.
- Generate context-grounded answers with source citations.

### 📊 AI Observability & Request Tracing
- Record request traces and processing stages.
- Monitor request and retrieval latency.
- Track errors and failed operations.
- Record available token-usage and estimated-cost metrics.
- Persist observability records for later analysis.

### ⏱️ Latency Analytics
- Measure retrieval and request performance where instrumented.
- Track p50 retrieval latency.
- Inspect evaluation-run performance.
- Identify potential performance bottlenecks.

### 💰 Estimated Cost Analytics
- Track estimated AI request costs where usage and pricing information are available.
- Record available token-usage metrics.
- Support operational cost visibility for AI workflows.

*Cost figures are estimates and depend on the availability and accuracy of usage data and pricing assumptions.*

### 🧪 RAG Evaluation Framework
- Execute repeatable evaluations using a version-controlled dataset.
- Measure retrieval relevance.
- Check expected-source matching.
- Track empty retrievals and source mismatches.
- Record retrieval latency and evaluation results.
- Maintain a dedicated evaluation corpus separate from the regular document collection.

### 📈 Evaluation Dashboard & Run History
- Review previous evaluation runs.
- Inspect evaluation reports and metric availability.
- Track dataset and evaluation-corpus versions.
- View retrieval performance metrics.
- Distinguish retrieval-only evaluations from full answer-generation evaluations.

### 🚦 Configurable Quality Gates
- Configure thresholds for supported evaluation metrics.
- Identify potential quality regressions.
- Represent disabled thresholds and unavailable metrics explicitly.
- Avoid reporting fabricated scores for metrics that have not been measured.

### 💾 Persistent Storage & Reporting
- ChromaDB for vector embeddings, document chunks, and metadata.
- SQLite for observability and evaluation records.
- JSON reports for evaluation outputs and inspection.

### 🩺 Health Checks & Reliability
- API health and readiness endpoints.
- Dependency checks for supported backend components.
- Validation and configuration management.

### ⚙️ Automated Testing & CI
- Backend regression testing with Pytest.
- GitHub Actions workflow for continuous integration.
- Frontend production-build validation.

---

## 🛠️ Technology Stack

| Category | Technologies |
|---|---|
| Programming Language | Python |
| Backend Framework | FastAPI |
| ASGI Server | Uvicorn |
| RAG Framework | LangChain, langchain-core |
| LLM & Embeddings | Google Gemini, langchain-google-genai |
| Vector Database | ChromaDB PersistentClient |
| Relational Database | SQLite |
| ORM | SQLAlchemy |
| Document Processing | PyPDF |
| Frontend Framework | React 19 |
| Frontend Language | TypeScript |
| Build Tool | Vite |
| Styling | Tailwind CSS, CSS theme tokens |
| Data Visualization | Recharts |
| Icons | lucide-react |
| Configuration | Pydantic Settings, python-dotenv |
| Backend Testing | Pytest |
| CI/CD | GitHub Actions |

---

## 🏗️ System Architecture

```text
                     ┌───────────────────────────┐
                     │     React + TypeScript    │
                     │       Web Dashboard       │
                     └─────────────┬─────────────┘
                                   │
                              HTTP / REST
                                   │
                     ┌─────────────▼─────────────┐
                     │       FastAPI Backend     │
                     │                           │
                     │  Document Processing      │
                     │  Retrieval Pipeline       │
                     │  Answer Generation        │
                     │  Evaluation Engine        │
                     │  Observability & Metrics   │
                     └──────┬──────────┬─────────┘
                            │          │
                 ┌──────────▼───┐  ┌───▼────────────┐
                 │  ChromaDB    │  │    SQLite     │
                 │              │  │               │
                 │ Documents    │  │ Request Traces│
                 │ Embeddings   │  │ Evaluations   │
                 │ Metadata     │  │ Metrics       │
                 └──────────────┘  └───────────────┘
                            │
                     ┌──────▼──────────┐
                     │  Google Gemini  │
                     │ Embeddings and  │
                     │ Answer Generation│
                     └─────────────────┘
```

### Request Flow

1. A user uploads documents through the frontend.
2. The backend extracts text and creates chunks.
3. Embeddings are generated and stored in ChromaDB.
4. A user submits a question.
5. The retrieval pipeline searches for relevant document chunks.
6. Retrieved context is passed to the configured generation model.
7. The backend returns the answer and available source citations.
8. Observability records capture supported request and performance information.
9. Evaluation runs measure retrieval behavior against the test dataset.

---

## 📊 Evaluation Results

The current retrieval evaluation was executed against a version-controlled dataset of 20 test cases.

| Metric | Result |
|---|---:|
| Evaluation Cases Processed | 20 |
| Empty Retrievals | 0 |
| Expected-Source Mismatches | 0 |
| Average Retrieval Relevance | 0.5529 |
| Retrieval Latency (p50) | 895.455 ms |
| Backend Tests Passed | 38 |

### Interpretation

- All 20 evaluation cases were processed.
- Every case retrieved evaluation-corpus content.
- No expected-source mismatches were recorded in this run.
- Average retrieval relevance was 0.5529 under the current evaluation implementation.
- The observed p50 retrieval latency was approximately 895 ms.

These results describe the current evaluation run and should not be interpreted as universal performance guarantees.

**Important:** A valid answer-generation evaluation report has not yet been produced. Faithfulness, answer correctness, and citation accuracy therefore remain unavailable. They are not treated as passing scores.

---

## 📁 Project Structure

The following is a representative structure. Adjust it to match the current repository.

```text
ragops/
├── backend/
│   ├── main.py
│   ├── ...
│   └── tests/
├── frontend/
│   ├── src/
│   ├── package.json
│   └── ...
├── tests/
├── .github/
│   └── workflows/
│       └── ragops-ci.yml
├── requirements.txt
├── README.md
└── .gitignore
```

The backend contains API routes and RAG functionality, while the frontend provides the dashboard and document exploration interface. The exact filenames and directories may differ in your implementation.

---

## 🚀 Getting Started

### Prerequisites

Install the following before running RAGOps:

- Python 3.10 or a compatible version supported by the dependencies.
- Node.js compatible with the frontend's Vite version.
- npm.
- Git.
- A Google Gemini API key for operations that require Gemini access.

### 1. Clone the Repository

Replace the placeholder with your actual GitHub repository URL.

```bash
git clone <YOUR_GITHUB_REPOSITORY_URL>
cd ragops
```

### 2. Set Up the Backend

Create and activate a Python virtual environment.

**Windows PowerShell**

```powershell
python -m venv .venv
.\.venv\Scripts\Activate.ps1
```

Install the backend dependencies:

```powershell
pip install -r requirements.txt
```

If your repository uses a different dependency file, follow the installation instructions defined in that file.

### 3. Configure Environment Variables

Create a local `.env` file using the variables required by your implementation.

Example:

```env
GOOGLE_API_KEY=your_gemini_api_key
```

The variable name must match the configuration used by your backend. Check your Pydantic Settings configuration before adding additional variables.

**Security:** Never commit `.env` files, API keys, credentials, uploaded private documents, or local database files to GitHub.

### 4. Set Up the Frontend

Open another terminal and navigate to the frontend directory:

```powershell
cd frontend
npm install
```

If the frontend directory is named differently, use the directory containing its `package.json`.

---

## ▶️ Running the Application

### Start the Backend

From the project root:

```powershell
python -m uvicorn backend.main:app --host 127.0.0.1 --port 8000 --reload
```

The API should be available at:

```text
http://127.0.0.1:8000
```

### Start the Frontend

In a separate terminal:

```powershell
cd frontend
npm run dev
```

Open the local URL printed by Vite in your terminal.

The frontend must be configured to communicate with the backend. If they run on different origins, configure CORS or a development proxy appropriately.

---

## 📚 API Documentation

FastAPI provides interactive API documentation when the backend is running.

- Swagger UI: `http://127.0.0.1:8000/docs`
- ReDoc: `http://127.0.0.1:8000/redoc`

The available endpoints depend on the current implementation.

---

## 🧪 Testing

### Backend Tests

From the project root, activate the virtual environment and run:

```powershell
python -m pytest
```

The current verified test run reported **38 passing backend tests**.

### Frontend Production Build

From the frontend directory:

```powershell
npm run build
```

A successful production build verifies that the frontend compiles with its configured TypeScript and Vite settings.

### Continuous Integration

The repository includes a GitHub Actions workflow intended to automate supported validation checks.

Check the repository's **Actions** tab to confirm the status of the latest remote workflow run.

---

## ⚠️ Current Limitations

- Full answer-generation evaluation metrics are unavailable until a valid generation-evaluation report is produced.
- Estimated costs depend on available usage information and configured pricing assumptions.
- Retrieval relevance scores depend on the dataset, scoring method, and retrieval configuration.
- The current evaluation results are based on a small 20-case test dataset and should not be generalized to all RAG workloads.
- Authentication, authorization, and tenant isolation should be implemented before exposing the application to untrusted users or production workloads.

---

## 🔮 Future Improvements

Potential directions for future development include:

- Complete automated evaluation of answer faithfulness and correctness.
- Citation-accuracy validation.
- Historical latency and cost trend analysis.
- Baseline comparisons and automated regression detection.
- Larger benchmark datasets and configurable evaluation suites.
- Authentication, authorization, and tenant-aware document isolation.
- Improved evaluation visualizations and downloadable reports.
- Deployment with production-grade monitoring and secrets management.

---

## 🤝 Contributing

Suggestions, bug reports, and contributions are welcome.

1. Fork the repository.
2. Create a feature branch.
3. Make your changes.
4. Run the relevant tests.
5. Open a pull request describing your changes.

---

## 📄 License

Choose and add an appropriate open-source license before describing this project as open source. If no license has been added, all rights remain reserved by default.

---

**Built to explore the engineering behind reliable RAG systems.**

⭐ If you find RAGOps interesting, consider starring the repository!
