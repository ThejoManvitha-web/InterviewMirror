# Interview Mirror

AI-powered technical interview platform that analyzes your GitHub repository and conducts a personalized coding interview based on your actual code.

## Architecture

```
┌──────────────┐    ┌──────────────────┐    ┌─────────────┐
│  React SPA   │───▶│  FastAPI Backend  │───▶│ PostgreSQL  │
│  (Vite)      │    │                  │    │ + pgvector  │
└──────────────┘    │  ┌────────────┐  │    └─────────────┘
                    │  │ Agent Loop │  │
                    │  │ LLM Tools  │  │    ┌─────────────┐
                    │  └────────────┘  │───▶│   AWS S3    │
                    └──────────────────┘    │ (PDF reports)│
                                           └─────────────┘
```

**Key technologies:** FastAPI, React, PostgreSQL + pgvector, SQLAlchemy (async), OpenRouter LLM (Gemini 2.5 Flash), boto3 (S3), ReportLab, JWT auth

## Features

- **Agentic AI Interviewer** — LLM autonomously decides which code to inspect, what questions to ask, when to follow up, and when to stop
- **RAG Pipeline** — Code chunks embedded with text-embedding-3-small, stored in pgvector, retrieved via cosine similarity
- **LLM Function Calling** — 5 tools: `search_codebase`, `get_file_content`, `record_evaluation`, `decide_next_question`, `end_interview`
- **OpenRouter LLM** — Access any model (Gemini, GPT, Claude, Llama) via a single OpenRouter API key
- **PDF Reports** — Generated with ReportLab, uploaded to S3, downloaded via 15-minute presigned URLs
- **JWT Authentication** — Stateless auth with bcrypt password hashing

## Prerequisites

- Python 3.11+
- Node.js 18+
- PostgreSQL 15+ with pgvector extension
- AWS account (for S3 PDF storage)
- OpenRouter API key (get one at https://openrouter.ai/keys)
- GitHub personal access token (optional, for higher rate limits)

## Local Development Setup

### 1. Clone and configure

```bash
git clone <your-repo-url>
cd InterviewMirror
```

### 2. Backend setup

```bash
cd backend
python -m venv venv
source venv/bin/activate  # Windows: venv\Scripts\activate
pip install -r requirements.txt

# Copy and fill environment variables
cp .env.example .env
# Edit .env with your actual values
```

### 3. Database setup

```bash
# Create the database
createdb interview_mirror

# Enable pgvector extension (run in psql)
psql interview_mirror -c "CREATE EXTENSION IF NOT EXISTS vector;"

# Run migrations
alembic upgrade head
```

### 4. Frontend setup

```bash
cd frontend
npm install
cp .env.example .env
# Set VITE_API_URL=http://localhost:8000
```

### 5. Run locally

```bash
# Terminal 1: Backend
cd backend
uvicorn app.main:app --reload --port 8000

# Terminal 2: Frontend
cd frontend
npm run dev
```

## Environment Variables

### Backend (`backend/.env`)

| Variable | Description | Example |
|---|---|---|
| `DATABASE_URL` | PostgreSQL connection string | `postgresql+asyncpg://user:pass@localhost/interview_mirror` |
| `JWT_SECRET` | Secret key for JWT tokens | `your-secret-key-here` |
| `JWT_ALGORITHM` | JWT algorithm | `HS256` |
| `GITHUB_TOKEN` | GitHub PAT (optional) | `ghp_xxxxxxxxxxxx` |
| `OPENROUTER_API_KEY` | OpenRouter API key | `sk-or-v1-...` |
| `OPENROUTER_CHAT_MODEL` | Chat/interview model | `google/gemini-2.5-flash` |
| `OPENROUTER_EMBEDDING_MODEL` | Embedding model | `openai/text-embedding-3-small` |
| `AWS_ACCESS_KEY_ID` | AWS IAM access key | `AKIA...` |
| `AWS_SECRET_ACCESS_KEY` | AWS IAM secret key | `wJal...` |
| `AWS_REGION` | AWS region | `us-east-1` |
| `AWS_S3_BUCKET` | S3 bucket name | `interview-mirror-reports` |
| `FRONTEND_URL` | Frontend URL for CORS | `http://localhost:5173` |

### Frontend (`frontend/.env`)

| Variable | Description |
|---|---|
| `VITE_API_URL` | Backend API base URL |

## AWS S3 Setup

### 1. Create S3 bucket

```bash
aws s3 mb s3://interview-mirror-reports --region us-east-1
```

### 2. Block public access (required)

```bash
aws s3api put-public-access-block \
  --bucket interview-mirror-reports \
  --public-access-block-configuration \
  BlockPublicAcls=true,IgnorePublicAcls=true,BlockPublicPolicy=true,RestrictPublicBuckets=true
```

### 3. Create IAM policy

Save as `s3-policy.json`:

```json
{
  "Version": "2012-10-17",
  "Statement": [
    {
      "Effect": "Allow",
      "Action": [
        "s3:PutObject",
        "s3:GetObject",
        "s3:HeadObject"
      ],
      "Resource": "arn:aws:s3:::interview-mirror-reports/*"
    }
  ]
}
```

```bash
aws iam create-policy \
  --policy-name InterviewMirrorS3 \
  --policy-document file://s3-policy.json
```

### 4. Create IAM user and attach policy

```bash
aws iam create-user --user-name interview-mirror-app
aws iam attach-user-policy \
  --user-name interview-mirror-app \
  --policy-arn arn:aws:iam::<ACCOUNT_ID>:policy/InterviewMirrorS3
aws iam create-access-key --user-name interview-mirror-app
```

Save the `AccessKeyId` and `SecretAccessKey` — these go in `backend/.env`.

### 5. S3 CORS configuration (for presigned URL downloads)

```json
[
  {
    "AllowedHeaders": ["*"],
    "AllowedMethods": ["GET"],
    "AllowedOrigins": ["https://your-frontend-domain.vercel.app", "http://localhost:5173"],
    "ExposeHeaders": ["Content-Disposition"],
    "MaxAgeSeconds": 3600
  }
]
```

```bash
aws s3api put-bucket-cors \
  --bucket interview-mirror-reports \
  --cors-configuration file://cors.json
```

## Testing

```bash
cd backend

# Run all tests
pytest -v

# Run specific test files
pytest tests/test_auth.py -v
pytest tests/test_storage.py -v    # Storage unit tests for local report & snapshot storage
```

All storage tests use temporary directories — no external services or credentials required.

## Deployment

### Backend (Render)

1. Create a new Web Service on Render
2. Set build command: `pip install -r requirements.txt`
3. Set start command: `uvicorn app.main:app --host 0.0.0.0 --port $PORT`
4. Add all environment variables from `backend/.env`

### Frontend (Vercel)

1. Import the `frontend/` directory on Vercel
2. Framework: Vite
3. Set `VITE_API_URL` to your Render backend URL

### Database (Neon)

1. Create a PostgreSQL database on Neon
2. Enable pgvector: `CREATE EXTENSION IF NOT EXISTS vector;`
3. Run migrations: `alembic upgrade head`

## API Examples

### Register

```bash
curl -X POST http://localhost:8000/api/auth/register \
  -H "Content-Type: application/json" \
  -d '{"email": "user@example.com", "username": "devuser", "password": "pass123"}'
```

### Import repository

```bash
curl -X POST http://localhost:8000/api/repositories/ \
  -H "Authorization: Bearer <token>" \
  -H "Content-Type: application/json" \
  -d '{"github_url": "https://github.com/owner/repo"}'
```

### Start interview

```bash
curl -X POST http://localhost:8000/api/interviews/start \
  -H "Authorization: Bearer <token>" \
  -H "Content-Type: application/json" \
  -d '{"repository_id": 1}'
```

### Submit answer

```bash
curl -X POST http://localhost:8000/api/interviews/1/answer \
  -H "Authorization: Bearer <token>" \
  -H "Content-Type: application/json" \
  -d '{"answer_text": "I used the repository pattern to..."}'
```

### Generate and download PDF report

```bash
# Generate
curl -X POST http://localhost:8000/api/reports/1/generate \
  -H "Authorization: Bearer <token>"

# Download (returns a presigned URL, valid 15 minutes)
curl http://localhost:8000/api/reports/1/download \
  -H "Authorization: Bearer <token>"
```

## Example Interview Flow

1. User pastes `https://github.com/user/fastapi-todo-app`
2. Backend fetches repo tree, downloads priority files, chunks them, generates embeddings, stores in pgvector
3. User clicks "Start Interview"
4. AI agent uses `search_codebase("authentication flow")` → inspects files → asks: *"I see you're using JWT with HS256. Why did you choose symmetric signing over RS256 for this application?"*
5. User answers, AI calls `record_evaluation` (scores across 5 dimensions), then `decide_next_question`
6. After 5-10 questions, AI calls `end_interview` with a summary and overall score
7. User generates a PDF report → uploaded to S3 → downloaded via presigned URL

## Project Structure

```
InterviewMirror/
├── .gitignore
├── README.md
├── backend/
│   ├── .env.example
│   ├── requirements.txt
│   ├── render.yaml
│   ├── alembic.ini
│   ├── alembic/
│   │   ├── env.py
│   │   ├── script.py.mako
│   │   └── versions/
│   │       └── 001_initial_schema.py
│   ├── app/
│   │   ├── __init__.py
│   │   ├── config.py
│   │   ├── database.py
│   │   ├── main.py
│   │   ├── models/
│   │   │   ├── __init__.py
│   │   │   ├── user.py
│   │   │   ├── repository.py
│   │   │   ├── analysis.py
│   │   │   ├── interview.py
│   │   │   └── report.py
│   │   ├── schemas/
│   │   │   ├── user.py
│   │   │   ├── repository.py
│   │   │   ├── interview.py
│   │   │   └── report.py
│   │   ├── llm/
│   │   │   ├── __init__.py
│   │   │   ├── base.py
│   │   │   ├── openrouter_provider.py
│   │   │   └── tools.py
│   │   ├── services/
│   │   │   ├── auth_service.py
│   │   │   ├── github_service.py
│   │   │   ├── analyzer_service.py
│   │   │   ├── embedding_service.py
│   │   │   ├── s3_service.py
│   │   │   ├── interview_service.py
│   │   │   ├── agent_service.py
│   │   │   └── report_service.py
│   │   └── api/
│   │       ├── deps.py
│   │       ├── auth.py
│   │       ├── repositories.py
│   │       ├── interviews.py
│   │       ├── reports.py
│   │       ├── dashboard.py
│   │       └── history.py
│   └── tests/
│       ├── conftest.py
│       ├── test_auth.py
│       ├── test_repositories.py
│       ├── test_interview.py
│       ├── test_reports.py
│       └── test_s3.py
└── frontend/
    ├── .env.example
    ├── package.json
    ├── vite.config.js
    ├── tailwind.config.js
    ├── postcss.config.js
    ├── vercel.json
    ├── public/
    │   └── favicon.svg
    └── src/
        ├── index.css
        ├── main.jsx
        ├── App.jsx
        ├── api/
        │   └── client.js
        ├── context/
        │   └── AuthContext.jsx
        ├── components/
        │   ├── Layout.jsx
        │   ├── ProtectedRoute.jsx
        │   ├── Navbar.jsx
        │   ├── LoadingSpinner.jsx
        │   ├── CodeBlock.jsx
        │   └── ScoreChart.jsx
        └── pages/
            ├── Landing.jsx
            ├── Login.jsx
            ├── Register.jsx
            ├── Dashboard.jsx
            ├── ImportRepo.jsx
            ├── AnalysisProgress.jsx
            ├── Interview.jsx
            ├── Report.jsx
            ├── History.jsx
            └── Settings.jsx
```

## Security Notes

- AWS credentials exist only on the backend — never exposed to the frontend
- S3 bucket is not publicly readable — all access via presigned URLs (15-min expiry)
- IAM policy scoped to the single application bucket (least privilege)
- Passwords hashed with bcrypt via passlib
- JWT tokens in Authorization header, not cookies
- CORS restricted to the configured frontend origin
- PostgreSQL is the source of truth — S3 stores only PDF binaries and repo snapshots
