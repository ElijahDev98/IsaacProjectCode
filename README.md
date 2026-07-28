# AI-Powered Resume Screening and Job-Resume Matching System

Production-oriented monorepo for candidate resume scoring and recruiter batch screening.

## Architecture

The backend follows clean layering:

Presentation -> API routes -> Services -> Repositories -> Database

AI and parsing are isolated under `backend/src/app/services/ai`:

- `DocumentParser`
- `ResumeParser`
- `JobParser`
- `SkillExtractor`
- `EducationExtractor`
- `ExperienceExtractor`
- `SemanticMatcher`
- `ScoreCalculator`
- `RecommendationGenerator`
- `MatchingEngine`

The score uses the requested weighted breakdown:

- Skills: 40%
- Semantic similarity: 25%
- Experience: 15%
- Education: 10%
- Projects: 10%

## Features

- JWT authentication with bcrypt password hashing
- PDF, DOCX, and TXT resume uploads
- Resume and job parsing
- Skill, education, experience, and project extraction
- AI semantic similarity with Sentence Transformers and a TF-IDF fallback
- Candidate match dashboard
- Recruiter job creation, batch resume screening, ranking table, and CSV shortlist export
- Normalized PostgreSQL schema with Alembic migration
- Unit tests for AI modules plus API smoke test

## Run Locally

Backend:

```bash
cd backend
cp .env.example .env
python -m venv .venv
.venv\Scripts\activate
pip install -e ".[dev]"
alembic upgrade head
uvicorn app.main:app --reload
```

Frontend:

```bash
cd frontend
npm install
npm run dev
```

Docker:

```bash
docker compose up --build
```

The frontend runs at `http://localhost:5173`; the API runs at `http://localhost:8000`.

## Tests

```bash
cd backend
pytest
```

```bash
cd frontend
npm run build
```

## Notes

For production, replace `JWT_SECRET_KEY`, configure durable object storage for uploads, and run the Sentence Transformers model on an appropriately sized worker or model service when throughput grows.
"# IsaacProjectCode" 
