# NexusML: Enterprise AI Asset & Experiment Tracker

An end-to-end Django web application that acts as a centralized command center for logging, tracking, and managing machine learning experiments and datasets. NexusML allows engineers to organize complex ML workflows, monitor model performance metrics over time, and serves as the architectural foundation for a future Retrieval-Augmented Generation (RAG) backend.

## Project Goals
1. **Centralized Experiment Tracking:** Transform scattered spreadsheets and notes into a structured, queryable relational database for AI projects.
2. **Robust MTV Architecture:** Re-establish a deep, practical understanding of Django's core Model-Template-View ecosystem, emphasizing Class-Based Views and ORM mastery.
3. **Decoupled System Design:** Adhere strictly to modular application principles by isolating the UI/tracking logic from the future NLP processing logic.
4. **Zero-Friction UI:** Utilize server-side rendering and Bootstrap 5 to deliver a professional, responsive interface without writing custom frontend JavaScript.

## Key Learnings & Competencies Demonstrated
Building this project solidifies an understanding of production-ready web architecture and backend engineering, specifically:
* **Advanced Database Modeling:** Designing relational schemas using Django's ORM, leveraging `ForeignKey` and `ManyToManyField` to link projects, datasets, and experiment runs.
* **Secure Data Handling:** Implementing built-in authentication, `LoginRequiredMixin`, and session management to ensure data isolation between different engineering teams.
* **Form Validation & Processing:** Utilizing `ModelForms` and `django-crispy-forms` to handle complex user inputs, enforce backend validation (e.g., metric bounding), and securely commit data to the database.
* **Template Inheritance & Context Management:** Passing complex ORM querysets to the Django Template Engine to render dynamic tables, dashboards, and aggregate statistics efficiently.

## Technology Stack
* **Language:** Python 3.10+
* **Framework:** Django 5.0+
* **Database:** SQLite (Development) / PostgreSQL (Production ready)
* **Frontend UI:** HTML5, Django Template Language (DTL), Bootstrap 5 (CDN)
* **Form Processing:** `django-crispy-forms`, `crispy-bootstrap5`
* **Environment Management:** `python-dotenv`

## System Architecture & Workflow

The system is built on a decoupled architecture, ensuring that standard web traffic is handled cleanly while leaving a dedicated application space for heavy computational AI tasks.

```mermaid
graph TD
    subgraph Client Layer
        UI[Web Browser / Engineer]
    end

    subgraph Application Layer - Django
        Router[Endpoint Dispatcher]
        Views[Class-Based Views]
        Forms[Crispy Forms / Validation]
        Templates[HTML / Bootstrap 5]
    end

    subgraph Data Layer
        ORM[Django ORM]
        DB[(Relational Database)]
    end

    UI -->|HTTP GET/POST| Router
    Router --> Views
    Views -->|Validate Input| Forms
    Views -->|Query/Commit| ORM
    ORM <--> DB
    Views -->|Pass Context| Templates
    Templates -->|Render Response| UI
```

### Data Flow Diagram (DFD): Experiment Logging
```mermaid
sequenceDiagram
    actor Engineer
    participant Tracker as NexusML Tracker App
    participant DB as Database

    Engineer->>Tracker: Request "Log Experiment" Form
    Tracker->>DB: Fetch Active Projects & Datasets
    DB-->>Tracker: Queryset
    Tracker-->>Engineer: Render Form UI
    
    Engineer->>Tracker: Submit JSON/Form (Hyperparameters, Metrics)
    Tracker->>Tracker: Execute `clean()` Validation Logic
    
    alt Invalid Constraints
        Tracker-->>Engineer: Reload Form with Contextual Errors
    else Valid Constraints
        Tracker->>DB: Commit `Experiment` Record
        DB-->>Tracker: Acknowledge Save
        Tracker-->>Engineer: HTTP 302 Redirect to Dashboard (Success Message)
    end
```

## Repository Structure

```text
nexusml_workspace/
├── .env                        # Environment variables (DB secrets, API keys)
├── requirements.txt            # Python dependencies
└── nexus_project/              # Django project root
    ├── manage.py
    ├── config/                 # Core Django configuration (Settings, Global URLs)
    │   ├── settings.py
    │   └── urls.py
    │
    ├── tracker/                # APP 1: ML Asset Management (Active)
    │   ├── admin.py            # Admin panel configurations
    │   ├── forms.py            # Crispy ModelForms for data entry
    │   ├── models.py           # Schema: Project, Dataset, Experiment
    │   ├── urls.py             # App-level routing
    │   └── views.py            # Dashboard and form processing logic
    │
    ├── rag_engine/             # APP 2: NLP/LLM Pipeline Integration (Future Scope)
    │   ├── services.py         # Vector DB queries, LLM prompting logic
    │   └── utils.py            # Data extraction and chunking utilities
    │
    ├── templates/              # Global UI Templates
    │   ├── base.html           # Master layout with Bootstrap CDN
    │   └── tracker/            # View-specific HTML files (dashboards, forms)
    │
    └── static/                 # Static assets (CSS/JS/Images)
```

## Local Setup & Installation

**1. Clone the repository**
```bash
git clone <repository_url>
cd nexusml_workspace
```

**2. Create and activate a virtual environment (Windows)**
```cmd
python -m venv venv
venv\Scripts\activate
```

**3. Install dependencies**
```cmd
pip install -r requirements.txt
```

**4. Configure Environment Variables**
Create a `.env` file in the `nexusml_workspace` root directory:
```env
SECRET_KEY=your_secure_django_key_here
DEBUG=True
```

**5. Apply Database Migrations**
Initialize the database and create the necessary tables for the tracker application:
```cmd
cd nexus_project
python manage.py makemigrations tracker
python manage.py migrate
```

**6. Create an Admin Account & Run the Server**
```cmd
python manage.py createsuperuser
python manage.py runserver
```

## Usage

1. Open your browser and navigate to `http://127.0.0.1:8000/`.
2. **Log In:** Use the superuser credentials created during setup.
3. **Create a Project:** Navigate to the dashboard and initialize a new ML project (e.g., "Churn Predictor").
4. **Log Datasets:** Register the files or databases you are using to train your models.
5. **Track Experiments:** Click "Log Run" to document your daily testing. Record hyperparameters (learning rate, epochs) and metrics (accuracy, loss) to maintain a complete history of your engineering workflow.

## Future Enhancements: Enterprise AI & RAG Integration

NexusML is deliberately structured with an empty `rag_engine` application. Once the core tracking logic is finalized, the system will be upgraded from a passive tracking diary to an active AI control plane.

* **Automated Document Ingestion:** The `Dataset` module will be upgraded to accept physical file uploads (PDFs, TXT). This will trigger asynchronous background tasks (via Celery) to parse the documents.
* **Local RAG Pipeline Orchestration:** The `rag_engine` app will integrate LangChain and local models (via Ollama) to automatically chunk ingested documents and store them in a persistent Vector Database (ChromaDB) linked to the Django backend.
* **API Endpoints:** The Django architecture will be extended using Django REST Framework (DRF) to serve the trained RAG models to external frontends, effectively turning NexusML into a headless AI backend.