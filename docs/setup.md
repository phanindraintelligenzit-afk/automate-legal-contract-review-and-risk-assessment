# Setup Guide — Automate Legal Contract Review And Risk Assessment

## Prerequisites

- Python 3.11+
- Docker (optional)
- Git

## Installation

```bash
git clone https://github.com/phanindraintelligenzit-afk/automate-legal-contract-review-and-risk-assessment.git
cd automate-legal-contract-review-and-risk-assessment
python -m venv .venv
source .venv/bin/activate
pip install -e ".[dev]"
```

## Run Tests

```bash
pytest tests/ -v
```

## Run Locally

```bash
uvicorn src.pipeline:app --reload
```

## Deploy with Docker

```bash
docker build -t automate-legal-contract-review-and-risk-assessment .
docker run -p 8000:8000 automate-legal-contract-review-and-risk-assessment
```
