# LinkedIn Profile Optimizer | AI-Powered Career Branding Assistant

<p align="center">
  <strong>Turn Your Professional Profile Into a Stronger Career Presence.</strong>
</p>

<p align="center">
  An AI-powered profile analysis system that extracts professional information, evaluates different aspects of your LinkedIn presence, and generates actionable recommendations using specialized AI evaluation workflows.
</p>

<p align="center">
  <a href="https://github.com/Rehman931/Multi_agents">GitHub Repository</a> •
  <a href="https://github.com/Rehman931/Multi_agents">Source Code</a>
</p>

---

## Overview

Your LinkedIn profile is more than an online resume. It represents your professional identity, technical capabilities, experience, and career positioning.

However, many professionals struggle to communicate their value effectively.

They often face questions such as:

- Does my headline communicate my professional identity?
- Is my About section engaging and relevant?
- Am I highlighting the right technical skills?
- Does my profile contain relevant industry keywords?
- How can I improve my professional branding?
- Is my profile structured effectively for recruitment systems?

**LinkedIn Profile Optimizer** is an AI-powered application designed to analyze these aspects through specialized evaluation workflows.

Users can upload a resume/profile PDF or paste their professional information. The system extracts structured profile data and sends it through multiple AI-powered evaluation stages to generate profile insights and scores.

The goal is to turn unstructured professional information into structured, actionable career branding feedback.

---

## Key Features

### 1. Multiple Input Methods

Analyze professional information through two input methods:

- **PDF Upload:** Upload a resume or profile PDF for automatic text extraction.
- **Direct Text Input:** Paste LinkedIn profile information, resume content, or professional biography.

### 2. Structured Profile Extraction

Uses LLM-powered structured output with Pydantic to identify and organize:

- Professional headline
- About section
- Technical and soft skills
- Industry-specific keywords
- Professional experience

### 3. Specialized AI Evaluation

Different evaluation nodes focus on different aspects of a professional profile.

| Evaluation | Responsibility |
|---|---|
| Headline Review | Evaluates clarity, positioning, and professional impact |
| About Review | Analyzes storytelling, readability, and value proposition |
| Branding Review | Evaluates personal branding and industry positioning |
| Networking Review | Examines professional approachability and outreach readiness |
| ATS Evaluation | Generates a profile optimization score based on keywords and structure |
| Overall Profile Evaluation | Produces an overall profile quality score |

### 4. ATS-Oriented Profile Scoring

Uses an LLM-powered evaluation workflow to assess:

- Industry-relevant keywords
- Technical skill representation
- Profile structure
- Professional information clarity

The application returns an ATS-oriented score on a 0–100 scale.

*Note: This is an AI-generated optimization estimate, not a score from an actual ATS platform or a guarantee of recruiter selection.*

### 5. Multi-Model Integration

Integrates two LLM providers:

- Groq through LangChain's ChatGroq integration.
- Google Gemini through ChatGoogleGenerativeAI.

Different evaluation tasks can use different model integrations.

### 6. Interactive Results Dashboard

The frontend presents:

- Extracted professional information.
- Headline and About feedback.
- Branding and networking recommendations.
- ATS-oriented score.
- Overall profile score.

---

## Technology Stack

| Category | Technologies |
|---|---|
| Language | Python |
| AI Framework | LangChain |
| Workflow Orchestration | LangGraph |
| LLM Providers | Groq, Google Gemini |
| Structured Output | Pydantic |
| PDF Processing | PyPDF |
| Backend API | Flask |
| API Integration | Flask-CORS |
| Frontend | HTML5, CSS3, JavaScript |
| Deployment Server | Gunicorn |
| Configuration | Python-dotenv |

---

## System Architecture

The application follows a modular architecture consisting of a browser-based frontend, Flask API, and LangGraph-powered AI processing pipeline.

```mermaid
flowchart TD
    A[User] --> B[HTML / CSS / JavaScript Frontend]

    B --> C[Flask REST API]

    C --> D{Input Type}

    D -->|PDF Upload| E[PDF Loader]
    D -->|Profile Text| F[Direct Text Input]

    E --> G[Profile Extraction]
    F --> G

    G --> H[Structured Profile Data]

    H --> I[LangGraph Evaluation Workflow]

    I --> J[Headline Review]
    I --> K[About Review]
    I --> L[Branding Review]
    I --> M[Networking Review]
    I --> N[ATS Evaluation]
    I --> O[Overall Profile Evaluation]

    J --> P[Evaluation Results]
    K --> P
    L --> P
    M --> P
    N --> P
    O --> P

    P --> Q[Flask JSON Response]
    Q --> R[Results Dashboard]
```

## LangGraph Workflow

One of the central engineering components is the graph-based AI evaluation pipeline.

Instead of sending the entire profile to one prompt and requesting a generic response, the application separates profile analysis into dedicated evaluation nodes.

### Workflow Stages

**Stage 1 — Input Routing**

The workflow determines whether the user provided a PDF file or direct text.

**Stage 2 — Document Processing**

For PDF input, PyPDF extracts text from the uploaded document.

Direct text input proceeds directly to extraction.

**Stage 3 — Profile Extraction**

An LLM processes the source content and returns structured information using a Pydantic schema.

The extracted state contains:

- Headline
- About
- Skills
- Keywords
- Experience

**Stage 4 — Specialized Evaluation**

The extracted profile context is passed to six independent evaluation nodes:

1. Headline reviewer
2. About section reviewer
3. Personal branding reviewer
4. Networking strategist
5. ATS-oriented evaluator
6. Overall profile evaluator

**Stage 5 — Results**

The evaluation results are returned through the Flask API as structured JSON and displayed in the frontend.

### LangGraph Execution Diagram

```mermaid
flowchart TD
    A([START]) --> B{Input Router}

    B -->|PDF| C[PDF Loader]
    B -->|Text| D[Profile Extractor]

    C --> D

    D --> E[Headline Review]
    D --> F[About Review]
    D --> G[Branding Review]
    D --> H[Networking Review]
    D --> I[ATS Score]
    D --> J[Overall Score]

    E --> K([END])
    F --> L([END])
    G --> M([END])
    H --> N([END])
    I --> O([END])
    J --> P([END])
```

The evaluation branches are independently defined in the graph. They are not a sequential chain in which every reviewer must wait for the previous reviewer.

---

## API Endpoints

The Flask backend exposes two main POST endpoints.

| Endpoint | Method | Purpose |
|---|---|---|
| `/formmodel` | POST | Accepts PDF file uploads |
| `/textmodel` | POST | Accepts direct professional text |

### PDF Analysis

`POST /formmodel`

Send a multipart/form-data request containing:

```text
user_file: profile.pdf
```

### Text Analysis

`POST /textmodel`

Send JSON:

```json
{
  "input_text": "Your professional profile information..."
}
```

### Example Response Structure

```json
{
  "headline": "Extracted headline",
  "about": "Extracted professional summary",
  "skills": ["Python", "React", "AI"],
  "keywords": ["Generative AI", "Full Stack"],
  "experience": {},
  "headline_review": "Headline evaluation",
  "about_review": "About section evaluation",
  "branding_review": "Branding feedback",
  "networking_review": "Networking feedback",
  "ats_score": 78,
  "final_score": 82
}
```

*Illustrative response structure only; scores and content are examples.*

---

## Project Structure

```text
Multi_agents/
│
├── main.py
│   └── Flask API and request handling
│
├── linkedin_agent.py
│   └── LangGraph workflow and AI evaluation nodes
│
├── index.html
│   └── Frontend application
│
├── styles.css
│   └── Application styling
│
├── script.js
│   └── Frontend interactions and API communication
│
├── requirements.txt
│   └── Python dependencies
│
└── .gitignore
```

---

## Getting Started

### Prerequisites

- Python 3.10+
- Groq API key
- Google Gemini API key

### 1. Clone the Repository

```bash
git clone https://github.com/Rehman931/Multi_agents.git

cd Multi_agents
```

### 2. Create a Virtual Environment

```bash
python -m venv venv
```

Activate on Windows:

```powershell
venv\Scripts\activate
```

### 3. Install Dependencies

```bash
pip install -r requirements.txt
```

### 4. Configure Environment Variables

Create a `.env` file in the root directory.

```env
GROQ_API_KEY=your_groq_api_key
GOOGLE_API_KEY=your_google_api_key
```

Use the provider credentials corresponding to your configured model integrations.

### 5. Start the Backend

```bash
python main.py
```

The Flask application starts locally on its configured development address.

### 6. Launch the Frontend

Open `index.html` in your browser.

Make sure the frontend API URL in `script.js` points to your running Flask backend.

---

## Engineering Concepts Demonstrated

This project demonstrates practical implementation of:

- Graph-based AI workflow orchestration.
- Specialized LLM evaluation tasks.
- Conditional routing using LangGraph.
- Structured data extraction using Pydantic.
- PDF document processing.
- Multiple LLM provider integrations.
- REST API development with Flask.
- Frontend and backend integration.
- JSON-based communication.
- Environment-based API configuration.

## Current Limitations

- Profile analysis depends on the quality of the supplied source content.
- PDF extraction may be affected by scanned documents or complex layouts.
- ATS scoring is an AI-generated estimate rather than an actual ATS compatibility test.
- Evaluation results depend on model behavior and prompt quality.
- The current workflow does not establish a verified prediction of recruiter responses or hiring outcomes.

## Future Enhancements

Potential improvements include:

- Editable AI-generated headline and About suggestions.
- Before-and-after profile comparisons.
- Job-description-based keyword matching.
- Resume-to-job compatibility analysis.
- LinkedIn profile section recommendations.
- Downloadable optimization reports.
- Persistent user history.
- Automated evaluation benchmarks.
- Improved error handling and input validation.
- Parallel execution monitoring and workflow observability.

---

## About the Developer

**Rehman — AI & Full-Stack Developer**

Interested in building practical AI applications, LLM-powered workflows, and intelligent software systems.

**Technical Interests**

- Generative AI and LLM applications
- LangChain and LangGraph
- Retrieval-Augmented Generation
- Python and backend development
- Full-stack application architecture

**Connect**

- GitHub: https://github.com/Rehman931
- LinkedIn: https://www.linkedin.com/in/sana-ur-rehman-537998285/

---

<p align="center">
  <strong>Building intelligent tools that make professional growth more accessible.</strong>
</p>
