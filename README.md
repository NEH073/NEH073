# Neha R
### Software Engineer | Python Backend | Generative AI

I build Python applications and practical AI-powered workflows, with a focus on reliable APIs, agent orchestration, and evidence-grounded LLM applications.

I have around **2 years of professional software engineering experience at Capgemini**, working across backend development and Generative AI applications.

- **Core:** Python, FastAPI, REST APIs, SQL, PostgreSQL
- **AI engineering:** LLM integration, RAG, LangChain, LangGraph, Gemini, tool calling
- **Application development:** React, Pydantic, SQLAlchemy
- **Engineering practices:** Pytest, Docker, GitHub Actions, API validation

[LinkedIn](https://www.linkedin.com/in/neha-r-006735253/) · [Repositories](https://github.com/NEH073?tab=repositories)

---

## Featured projects

### 1. [AI-Powered Release Readiness & Evidence Agent](https://github.com/NEH073/ai-release-readiness-evidence-agent-)
**Python · LangGraph · Gemini · Jira REST API · Pytest**

An evidence-grounded agent that investigates Jira issues, comments, and linked work items to assess software release requirements.

- Uses scoped Jira tools to retrieve release evidence.
- Evaluates each requirement as `PASS`, `FAIL`, or `INSUFFICIENT_EVIDENCE`.
- Applies conservative decision rules so missing evidence is not treated as success.
- Produces a Markdown assessment report and JSON investigation trace.
- **43 tests passed** in the latest documented test run.

### 2. [Event Deep Research](https://github.com/NEH073/event-deep-research)
**Python · LangGraph · LangChain · Tavily · Firecrawl · Pydantic**

A multi-stage research workflow that searches web sources, extracts page content, identifies events, and merges duplicate or overlapping findings into a structured chronology.

- Supervisor-based workflow orchestration.
- Separate research, crawling, chunk-processing, and merge workflows.
- Structured event extraction and deduplication.

### 3. [Enterprise Incident Management](https://github.com/NEH073/enterprise-incident-management)
**React · FastAPI · PostgreSQL · SQLAlchemy · JWT · Docker**

A full-stack incident management application with user and admin workflows.

- REST APIs for incident creation, updates, filtering, and assignment.
- JWT authentication and role-based authorization.
- Docker Compose development setup and GitHub Actions CI.
- **10 backend tests passed** in the documented test run.

### 4. [Customer Churn Prediction](https://github.com/NEH073/customer-churn-prediction)
**Python · Pandas · Scikit-learn · PyTorch · FastAPI · Streamlit**

A telecom churn prediction project with model comparisons, a Streamlit interface, and a FastAPI inference endpoint.

- Compared Logistic Regression, Random Forest, and a PyTorch neural network.
- Evaluated precision, recall, and F1-score with class-imbalance considerations.
- [Try the Streamlit demo](https://customer-churn-prediction-csqj96dngmlavnwust3gsg.streamlit.app/).

### 5. [SevaSathi – AI-Assisted Certificate Workflow](https://github.com/NEH073/sevasathi-ai-certificate-workflow)
**React · TypeScript · FastAPI · PostgreSQL · Pydantic**

A Kannada-first workflow prototype for organizing certificate applications, document scrutiny, field-verification reports, and human-reviewed decisions.

> Demonstration project only. It is not an official government service and has no live government-system integration.

---

## Technical toolkit

| Area | Tools |
|---|---|
| Languages | Python, JavaScript, TypeScript, SQL |
| Backend | FastAPI, REST APIs, Pydantic, SQLAlchemy |
| AI / GenAI | Gemini, LangChain, LangGraph, RAG, embeddings, tool calling |
| Frontend | React, HTML, CSS |
| Data | PostgreSQL, pgvector, MongoDB, Pandas, NumPy |
| Quality & delivery | Pytest, Docker, Git, GitHub Actions |

## Engineering principles

- Design small, understandable components with clear responsibilities.
- Validate API inputs and model outputs with explicit schemas.
- Ground AI-generated answers in retrieved evidence where possible.
- Treat missing or conflicting evidence explicitly instead of guessing.
- Test important behavior and failure paths, not only happy paths.
- Document setup steps, assumptions, trade-offs, and limitations.

---

*Open to AI Engineer, GenAI Engineer, and Python Backend opportunities.*
