# Resume-to-Job Matching API

FastAPI service around a hybrid ranker. CPU only, no paid API keys.

## Setup
    python -m venv .venv
    source .venv/bin/activate      # Windows: .venv\Scripts\activate
    pip install -r requirements.txt

## Run
    uvicorn matcher.api.main:app --app-dir src

Swagger docs: http://127.0.0.1:8000/docs

## Endpoints
- `GET /healthz`: status and model version
- `POST /api/v1/match`: score a resume against a job

## Example (bash)
    curl -s -X POST localhost:8000/api/v1/match -H 'Content-Type: application/json' \
      -d '{"candidate_resume":"Skilled in Python, SQL, FastAPI.","candidate_years_exp":1.5,"job_title":"Junior AI Engineer","required_skills":["python","fastapi","sql","docker"],"preferred_skills":["pytest","redis"]}'

## Limits on input
- Resume: up to 50KB
- Skills: 1-100 required, up to 100 preferred, 100 characters each
- Years of experience: 0-60
- Unknown fields are rejected with 422

## Scoring
55% mandatory skills, 20% preferred, 15% TF-IDF similarity, 10% experience.
Capped at 55 if mandatory coverage is below 50%. Settings: `configs/ranking.json`.

## Tests
    pytest -q

## Benchmark
    python scripts/compare.py path/to/golden.jsonl

`data/smoke.jsonl` only checks that the script runs; it is not a benchmark.

## Known limitations
- `configs/corpus.txt` is a small placeholder.
- Negation ("no experience in Docker") is not detected.
- The request has no minimum experience, so experience always scores full points.
- TF-IDF does not recognise related skills such as Flask and FastAPI.
- No authentication or server-level body size limit.
