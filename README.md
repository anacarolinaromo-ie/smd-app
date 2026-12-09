
# smd-app

Personal finance ledger for the command line.

## Run it

    uv run ledger balance
    uv run ledger spending

## Author

<anacarolinaromo-ie>
- Export monthly reports to PDF

## Web dashboard (development)

Import the sample data once with `uv run ledger import`. Start the API with
`uv run fastapi dev src/ledger/api.py`. In another terminal, run
`uv run python -m http.server 5500 --directory frontend` and open
http://localhost:5500. The API documentation is at http://localhost:8000/docs.

## Run with Docker

1. Copy `.env.example` to `.env` and replace `change-me` with your own password
   (use URL-safe letters and numbers). Keep `.env` private; Git ignores it.
2. Start the API, PostgreSQL and nginx with `docker compose up --build`.
3. Open the dashboard at http://localhost:8080 and the API documentation at
   http://localhost:8000/docs.
4. Load the sample CSV once from your laptop (replace `<password>` with the
   password in `.env`):

   ```sh
   DATABASE_URL='postgresql://ledger:<password>@localhost:5432/ledger' uv run ledger import
   ```

`DATABASE_URL` and `CORS_ORIGINS` configure the API through environment variables.
Without them, development uses `ledger.db` and allows the page on port 5500.
Compose uses PostgreSQL at `db:5432` and allows http://localhost:8080.
The browser's API address stays in `frontend/config.js`.

Stop with `docker compose down`; restart with `docker compose up -d`.
The named volume `pgdata` preserves the database across container restarts.
`docker compose down -v` deletes that data. Check balances inside the API with
`docker compose exec api ledger balance`.

Build for cloud servers with
`docker buildx build --platform linux/amd64 -t ledger-api:amd64 .`.
