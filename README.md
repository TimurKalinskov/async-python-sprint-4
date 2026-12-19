# URL shortener and redirect analytics

This FastAPI service stores a long URL, generates or accepts a shorter representation and counts visits to a redirect endpoint. It answers two questions for each saved link. How often was it followed, and which requests contributed to that count?

**The working redirect route uses the record's UUID.** A create response contains both `id` and `url_short`. Use `id` in the API calls below. The generated string in `url_short` is stored and used to join statistics. The application does not register a public route that resolves its six-character suffix.

## A local deployment

The [Compose file](docker-compose.yml) starts PostgreSQL 15 and an API container built with Python 3.11. The API runs `alembic upgrade head` before starting Uvicorn. The database is reachable as `db:5432` inside Compose and on port `5434` from the host.

1. Install Docker with Compose. Work from the repository root in an isolated development environment.
2. Keep `src/.env` local. Add `/src/.env` to `.git/info/exclude` and `src/.env` to a root `.dockerignore` before building. The [Dockerfile](Dockerfile) copies the source directory into the image, and Compose already supplies these settings at runtime.
3. Create `src/.env` with the following development settings. Replace both occurrences of `replace_me` with the same disposable, URL-safe database password.

```dotenv
POSTGRES_USER=links
POSTGRES_PASSWORD=replace_me
POSTGRES_DB=links
DATABASE_DSN=postgresql+asyncpg://links:replace_me@db:5432/links
DOMAIN_PREFIX=go.example/
LENGTH_URL=6
ECHO_QUERIES=false
```

4. Start the stack and inspect startup logs.

```sh
docker compose up --build -d
docker compose logs web
curl -i http://localhost:8080/api/v1/inspect/ping
```

A healthy probe executes `SELECT version()` and returns `status` set to `connected` with database information. The API exposes [Swagger UI](http://localhost:8080/api/docs) and the [OpenAPI document](http://localhost:8080/api/docs.json). If the initial migration runs before PostgreSQL accepts connections, check `docker compose logs db` and restart the web service after the database is ready.

## Create a link and follow it once

Use a POSIX shell with `curl` or send the equivalent requests in Swagger UI. The create endpoint expects **an array**, even for a single URL.

```sh
base=http://localhost:8080/api/v1/url_shorts
curl -i -X POST "$base/" -H 'Content-Type: application/json' \
  -d '[{"url":"https://example.org/articles/first"}]'
```

A successful `201` response contains an array of records with `id`, `url`, `url_short` and `created_at`. Copy the first `id` into the variable below. The generated representation inherits the source scheme, appends `DOMAIN_PREFIX` and uses a random alphanumeric suffix. Set the prefix without a scheme and include the trailing slash. You can also supply an explicit HTTP(S) `url_short` in the request.

```sh
id='paste-the-returned-uuid-here'
curl -s "$base/$id/status"
curl -i "$base/$id"
curl -s "$base/$id/status?full_info=true&skip=0&limit=10"
```

For a fresh record the first count should be zero. The middle request records the visit and responds with `307 Temporary Redirect` and a `Location` header. Without `-L`, curl stops there. The final request should show `uses_count` of one and a `statistics` entry with `used_at`, `client_host` and `client_port`.

## HTTP behavior

All paths below are relative to `/api/v1/url_shorts`.

| Method and path | Behavior |
| --- | --- |
| `GET /` | List active records. `skip` defaults to 0 and `limit` to 100. |
| `POST /` | Insert a batch in one transaction. Duplicate original or short URLs can produce `400`. |
| `GET /{id}` | Record a visit and redirect to the original URL. A missing UUID returns `404` and a retired one returns `410`. |
| `GET /{id}/status` | Return link metadata and a count. With `full_info=true`, `skip` and `limit` apply to the visit rows. |
| `DELETE /{id}` | Set the deletion flag and return `204`. A missing UUID returns `404`. |

## Storage and request flow

- [The router](src/api/v1/urls_shorts.py) validates input through [Pydantic schemas](src/schemas/short.py) and obtains an async SQLAlchemy session for each request.
- [The short-link repository](src/services/short.py) generates missing values and filters retired links. [The migration](src/migrations/versions/75069fe98e13_01_initial_db.py) enforces uniqueness on both URL columns. A soft deletion leaves the row in place, so those values remain reserved.
- [Statistics queries](src/services/short_statistic.py) join `url_statistics` to `url_shorts` by short URL. The redirect handler commits the visit **before** sending the redirect. A failed statistics write can prevent the redirect. A count records requests to this service, not confirmed page loads at the destination.

## Tests and project boundaries

Run the suite only against a disposable PostgreSQL instance. [The fixtures](src/tests/conftest.py) append `_test` to the DSN and [the helper](src/tests/db_utils.py) drops and recreates that database. The test role needs database creation rights.

```sh
docker compose exec web python -m pytest -v tests
docker compose down
```

[API tests](src/tests/test_api.py) exercise batch creation, redirect responses, usage counts, deletion and database inspection. [The service test](src/tests/test_services.py) checks that generated URLs parse. Compose retains the database in a named volume after a normal shutdown.

This is a development service. There is no account boundary around link management or client metadata. Before opening it to other users, add authorization, define a retention policy for request details and implement a resolver for the generated suffix. The collision retry should also rebuild its lookup query when it chooses a new value.

[Original Sprint 4 assignment in Russian](https://github.com/TimurKalinskov/async-python-sprint-4/blob/9e0b7a65f10a1f99850b2875ab85a140f6f95ed9/README.md)
