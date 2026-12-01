# AI Resume Analyzer

An AI-powered resume analysis application that helps job seekers understand how well their resumes match job descriptions. It uses embeddings, RAG-based semantic matching and an LLM to provide ATS scores, identify missing skills and suggest improvements.

## Features

- **Resume Text Extraction:** Extracts text from uploaded resumes.
- **Semantic Job Matching:** Uses embeddings and PostgreSQL with pgvector to compare resumes with job descriptions.
- **AI Resume Analysis:** Uses the Groq LLM API to generate ATS scores, identify missing skills and provide recommendations.
- **JWT Authentication:** Provides secure user authentication.
- **Stripe Payments:** Supports subscription plans and payment integration.
- **Frontend and Backend Deployment:** Frontend hosted on Firebase and backend deployed on Render.

## Tech Stack

| Technology | Purpose |
|---|---|
| Python, FastAPI | Backend API |
| React | Frontend |
| PostgreSQL | Database |
| pgvector | Vector storage and similarity search |
| Groq | LLM-based resume analysis |
| JWT | Authentication |
| Stripe | Subscription payments |
| Firebase | Frontend deployment |
| Render | Backend deployment |

## How It Works

1. The user uploads a resume.
2. The application extracts the resume text.
3. The extracted text is converted into embeddings.
4. The embeddings are compared with job description embeddings using pgvector.
5. Relevant information is used in the RAG-based analysis process.
6. The Groq LLM analyzes the resume and generates an ATS score, missing skills and recommendations.
7. The results are displayed to the user.

## Project Architecture

```text
             User
              |
              v
        React Frontend
              |
              v
        FastAPI Backend
              |
       +------+------+
       |             |
       v             v
 Resume Parser   JWT Authentication
       |
       v
 Text Processing
       |
       v
    Embeddings
       |
       v
 PostgreSQL + pgvector
       |
       v
 Semantic Matching
       |
       v
  RAG + Groq LLM
       |
       v
 ATS Score, Missing Skills
   and Recommendations

       Stripe Payments
       for Subscriptions
```

## Installation and Setup

### Prerequisites

- Python
- Node.js and npm
- PostgreSQL with pgvector extension
- Groq API key

### Backend Setup

```bash
git clone YOUR_GITHUB_REPOSITORY_URL
cd YOUR_PROJECT_FOLDER
```

Create and activate a virtual environment:

```bash
python -m venv venv
```

Install dependencies:

```bash
pip install -r requirements.txt
```

Configure the required environment variables in a `.env` file according to your backend configuration.

Start the FastAPI server:

```bash
uvicorn main:app --reload
```

### Frontend Setup

```bash
cd frontend
npm install
npm run dev
```

## Environment Configuration

Configure the following values using the variable names expected by your application:

- Groq API key
- PostgreSQL database URL
- JWT secret
- Stripe secret key
- Stripe webhook secret
- Backend API URL

Never commit API keys, passwords or secret credentials to GitHub.

## Deployment

- **Frontend:** Firebase
- **Backend:** Render
- **Database:** PostgreSQL with pgvector


