
# CareerMatch AI
### LLM-Powered Resume Analysis and Job Recommendation System

![Python](https://img.shields.io/badge/Python-Programming-blue)
![Gemini](https://img.shields.io/badge/Gemini-LLM-orange)
![Streamlit](https://img.shields.io/badge/Streamlit-Web_App-red)
![SQLite](https://img.shields.io/badge/SQLite-Database-blue)
![Status](https://img.shields.io/badge/Status-Working_Prototype-green)

## Project Overview

CareerMatch AI is an AI-powered career recommendation system that analyzes resumes, extracts technical skills, identifies relevant job opportunities, and provides personalized career development recommendations.

The system combines Large Language Models (LLMs), structured data extraction, function calling, and database-driven job ranking to help candidates understand their skill compatibility with different job roles.

## Problem Statement

Students and fresh graduates often struggle to identify suitable job roles, understand industry requirements, and recognize gaps in their technical skills.

CareerMatch AI addresses this problem by transforming unstructured resume information into structured candidate profiles and generating skill-based job recommendations.

## Key Features

- PDF resume upload and automated text extraction.
- LLM-powered resume analysis using Google Gemini.
- Structured JSON output using Pydantic.
- Prompt engineering for information extraction.
- Automatic LLM function calling.
- SQLite-based job database.
- Skill-based job matching and ranking.
- Matched and missing skill identification.
- Personalized career development recommendations.
- Interactive Streamlit dashboard.
- Basic password-protected application access.
- Environment-based API key management.
- Verification of LLM tool execution.

## Technology Stack

| Technology | Purpose |
|---|---|
| Python | Application development |
| Google Gemini API | LLM integration and recommendations |
| Prompt Engineering | Structured information extraction |
| LLM Function Calling | Execution of job ranking tools |
| Pydantic | Structured output validation |
| SQLite | Job database management |
| Pandas | Data processing |
| PyPDF | Resume text extraction |
| Streamlit | Interactive web interface |

## System Architecture

```mermaid
flowchart TD
    A[Resume PDF Upload] --> B[PDF Text Extraction]
    B --> C[Contact Detail Filtering]
    C --> D[Gemini LLM Analysis]
    D --> E[Pydantic Structured Profile]
    E --> F[Technical Skill Extraction]
    F --> G[Python Job Ranking]
    F --> H[Gemini Function Calling]
    I[(SQLite Job Database)] --> G
    H --> G
    G --> J[Skill Matching Scores]
    J --> K[Ranked Job Recommendations]
    J --> L[AI Career Guidance]
    K --> M[Streamlit Dashboard]
    L --> M
```

## Application Workflow

1. The candidate uploads a resume in PDF format.
2. PyPDF extracts readable resume text.
3. Common contact details are filtered before analysis.
4. Gemini extracts education, technical skills, projects, and experience.
5. Pydantic validates the structured candidate profile.
6. The Python ranking function retrieves job requirements from SQLite.
7. Candidate skills are compared against required job skills.
8. Gemini uses function calling to execute the ranking tool.
9. Ranked jobs, missing skills, and career guidance are displayed through Streamlit.

## LLM Function Calling

CareerMatch AI goes beyond conventional prompt-based text generation by integrating automatic LLM function calling.

The Gemini model is provided with a Python function named `rank_jobs()`.

This function:

- Retrieves job records from SQLite.
- Compares candidate skills with job requirements.
- Calculates skill compatibility scores.
- Identifies matched and missing skills.
- Returns ranked job recommendations.

The application also inspects the automatic function calling history to verify that the ranking tool was executed.

This approach combines LLM reasoning with deterministic Python calculations.

## Job Matching Algorithm

The application calculates skill compatibility using normalized exact skill matching.

**Match Score = (Matched Required Skills / Total Required Skills) × 100**

For example:

Candidate skills:

- Python
- SQL
- Pandas

Required job skills:

- Python
- SQL
- Pandas
- Docker

Result:

- Match score: 75%
- Matched skills: Python, SQL, Pandas
- Missing skill: Docker

Jobs are ranked in descending order of their compatibility scores.

## Sample Job Database

The prototype contains six fictional job records:

1. Software Engineering Intern
2. Machine Learning Intern
3. Data Analyst Intern
4. Biomedical Engineering Intern
5. AI Engineering Intern
6. Backend Developer Intern

The database is intended for demonstration and does not represent live job vacancies.

## Repository Structure

```text
CareerMatch-AI/
├── app.py
├── careermatch.db
├── requirements.txt
├── README.md
└── .gitignore
```

## Installation and Setup

### 1. Clone the repository

```bash
git clone https://github.com/uvaniyavetrivendan-bit/CareerMatch-AI.git
cd CareerMatch-AI
```

### 2. Create a virtual environment

```bash
python -m venv .venv
```

Activate the environment on Windows PowerShell:

```powershell
.\.venv\Scripts\Activate.ps1
```

For Linux or macOS:

```bash
source .venv/bin/activate
```

### 3. Install dependencies

```bash
pip install -r requirements.txt
```

### 4. Configure environment variables

Obtain a Gemini API key from Google AI Studio:

https://aistudio.google.com/

For Windows PowerShell:

```powershell
$env:GEMINI_API_KEY = "your_api_key"
$env:APP_PASSWORD = "your_application_password"
```

For Linux or macOS:

```bash
export GEMINI_API_KEY="your_api_key"
export APP_PASSWORD="your_application_password"
```

Never commit actual API keys or passwords to GitHub.

The prototype uses the Gemini model `gemini-3.5-flash-lite`. Model access depends on API availability.

### 5. Run the application

```bash
streamlit run app.py
```

Open the application at:

http://localhost:8501

Enter the configured application password to access the dashboard.

## Testing and Validation

The prototype was tested using sample resume data in Google Colab.

The following functionalities were successfully demonstrated:

- Resume PDF text extraction.
- Structured candidate profile generation.
- Technical skill identification.
- SQLite database retrieval.
- Job matching and ranking.
- Automatic LLM function execution.
- Personalized career recommendations.
- End-to-end Streamlit application workflow.

Independent clean-environment installation testing and broader evaluation are pending.

## Privacy and Security

- API credentials are managed through environment variables.
- Basic password protection is implemented.
- User consent is required before sending resume text to Gemini.
- Common contact details are filtered before processing.
- Resume text is not intentionally stored in the job database.

The contact filtering mechanism does not guarantee complete anonymization. Users should use synthetic or non-sensitive resumes for demonstration.

The current authentication mechanism is intended for prototype use, not production deployment.

## Limitations

- Uses a small fictional job database.
- Uses exact skill matching rather than semantic similarity.
- All required skills have equal importance.
- Requires internet connectivity and Gemini API access.
- Does not support scanned image-only resumes through OCR.
- Matching scores represent skill coverage, not hiring probability.
- Permanent deployment and large-scale validation are pending.

## Future Enhancements

- Semantic skill matching using embeddings.
- Retrieval-Augmented Generation (RAG).
- PostgreSQL database integration.
- Docker-based containerization.
- Real-time job listing integration.
- Weighted job recommendation algorithms.
- Personalized skill development roadmaps.
- Learning-based career opportunity simulation.
- Comprehensive performance evaluation.

## Project Status

Working prototype with successful end-to-end demonstration.

Developed as a learning-oriented AI engineering project exploring LLM integration, structured outputs, function calling, database management, and interactive application development.

## Application Demonstration

The application was successfully tested using a synthetic candidate resume.

### Demonstration Results

- Technical skills extracted: 11
- Job roles analyzed: 6
- Highest skill compatibility score: 100%
- LLM function calling: Verified
- Skill gap identification: Successful
- Personalized career recommendations: Generated

### View Application Output

[View Complete Application Demo (PDF)](CareerMatch%20AI%20web%20streamlit%20result.pdf)

Matching scores represent skill coverage, not hiring probability.

