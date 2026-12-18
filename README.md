# RefNet

RefNet is a referral networking platform with a FastAPI backend and React
frontend. It helps candidates connect with referrers, submit job descriptions,
and match opportunities through automated analysis.

## Prerequisites

- Python 3.10+
- Node.js 18+
- PostgreSQL
- Groq API key

## Backend setup

```bash
python -m venv venv
source venv/bin/activate
pip install -r requirements.txt
export DATABASE_URL="postgresql://user:password@localhost/refnet"
export SECRET_KEY="replace-with-a-long-random-value"
export GROQ_API_KEY="replace-with-your-groq-api-key"
python main.py
```

The API will be available at `http://localhost:8000`.

Optional integrations use `ADZUNA_APP_ID`, `ADZUNA_API_KEY`,
`GMAIL_USER`, and `GMAIL_APP_PASSWORD`.

## Frontend setup

```bash
cd frontend
npm install
npm start
```

The development frontend will be available at `http://localhost:3000`.

## Tests

Run the available parser and email tests from the repository root:

```bash
python test_parser.py
python test_email.py
```
