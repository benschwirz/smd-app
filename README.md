# smd-app

Personal finance ledger for the command line: balances, spending and monthly reports from a CSV file.

## Run it

    uv run ledger balance
    uv run ledger spending

## Roadmap

- Monthly report of income and spending
- A database instead of a CSV file
- A web API and a dashboard

## Author

benschwirz

## Running with Docker

1. Copy `.env.example` to `.env` and choose your own database password:
   `cp .env.example .env`
2. Start the whole application (API, PostgreSQL and the web page):
   `docker compose up --build`
3. Open the page at http://localhost:8080 and the API at http://localhost:8000/api/accounts
   (API docs at http://localhost:8000/docs).
4. Load the CSV file into PostgreSQL, with your password from `.env`:
   `DATABASE_URL=postgresql://ledger:<password>@localhost:5432/ledger uv run ledger import`

Stop it with `docker compose down`. The data stays in the volume `pgdata`;
`docker compose down -v` would delete it.
