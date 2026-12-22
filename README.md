# 30 days of data engineering

Day 3: Docker and Docker Compose

## How to start the database

```bash
docker compose up -d     # start Postgres + pgAdmin in the background
docker compose ps        # check both are "Up"
docker compose down      # stop them (data stays in the pgdata volume)
```

- pgAdmin: http://localhost:5050 (admin@example.com / pg), server host `postgres`
- From Windows tools (DBeaver, Python): host `localhost`, port 5432, user `postgres`, password `pg`
- Data: the 9 Olist CSVs in `data/` (not committed), loaded into the `public` schema
