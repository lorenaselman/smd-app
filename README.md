# ledger

Reference version of `ledger`, the application built step by step in the labs of **Software Management & Development** (IE University, MFT & MCSDI). The labs and notes are at [ami232/ie-smd](https://github.com/ami232/ie-smd).

`ledger` reads a CSV file of transactions and prints the balance of each account and the spending by category.

## Versions

Each tag is the state of the project **at the start of a session**, which is also the solution of the previous lab:

| Tag | Start of | Contents |
|---|---|---|
| `s05-start` | session 5 (Git) | the result of Lab 4: Python 3.14 project with uv, `rich` for the table, Ruff as a development dependency, a VS Code debug configuration |

If you fall behind, copy the files of the tag for your session into your own repository (on GitHub: switch to the tag, then **Code → Download ZIP**). Don't fork or clone this repository as your own: your repository must have your own history.

## Run it

```bash
uv run ledger balance
uv run ledger spending
```

## Run it with Docker

The API, PostgreSQL and the web page start together with Docker Compose.

```bash
cp .env.example .env        # then edit .env and choose your own POSTGRES_PASSWORD
docker compose up --build
```

- The web page: <http://localhost:8080>
- The API: <http://localhost:8000> (documentation at <http://localhost:8000/docs>)
- The data is in PostgreSQL, in the named volume `pgdata`: it survives `docker compose down`, and `docker compose down -v` deletes it.

To load the CSV file into the database in the container, from your computer (use your own password from `.env`):

```bash
DATABASE_URL=postgresql+psycopg://ledger:<password>@localhost:5432/ledger uv run ledger import
```

`.env` holds the password and is never committed; `.env.example` is the template.
