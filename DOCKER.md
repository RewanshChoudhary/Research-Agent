# Run Research-Agent locally

Use Docker with Docker Compose. Run these commands from the repository root. The images include Java 25 and Python 3.14.

## 1. Set up your local settings

If you do not have a `.env` file yet, copy the [example](.env.example).

```bash
cp .env.example .env
```

Edit `.env` before starting the containers. Keep this file private.

| Setting | What to enter |
| --- | --- |
| `GROQ_API_KEY` | Your Groq API key. The Python worker uses it to call the model. |
| `LLM_MODEL` | A model ID available to your Groq account. Replace the local model name in the example. |
| `WORKER_TOKEN` | A fresh random secret. Compose sends the same value to the API and worker. |
| `DB_PASSWORD` | A separate password for a new PostgreSQL database. |

For example, run `openssl rand -hex 32` to generate a secret. Use a different value for each setting. Keep these values out of the website and source control.

The [Compose file](docker-compose.yml) does not pass `LLM_PROVIDER` or `GEMINI_API_KEY` to the worker. The [model client](AIProject-Worker/worker/core/llm.py) therefore selects Groq and uses its own Groq URL. Changing only `LLM_BASE_URL` in the example will not switch providers.

## 2. Start the services

```bash
docker compose up --build -d
docker compose ps
```

Wait for the API to start. Open [the website](http://localhost:3000) and submit a question. To try the API directly, use the [request examples](AIproject/README.md).

| Service | Default address on your machine |
| --- | --- |
| Website | http://localhost:3000 |
| Spring API | http://localhost:8080 |
| PostgreSQL | `localhost:5432` |
| Redis | `localhost:6379` |
| Weaviate | HTTP on `localhost:8081` and gRPC on `localhost:50051` |

**Keep these ports private.** Compose publishes them without a host IP. The website has no login and Weaviate allows anonymous access. For a local setup, bind published ports to `127.0.0.1` or remove the mappings you do not need. Containers can still use service names such as `api:8080`.

## 3. Check a problem

```bash
docker compose logs --tail=80 api worker
```

| Symptom | What to check |
| --- | --- |
| The worker gets a 401 from the Spring API | Check [how the token is sent](AUTHENTICATION.md). Recreate both services after changing it. |
| The model provider rejects a request | Check the provider key and model ID. They are separate from the worker token. |
| A job stays pending | Check the API logs for a Redis error and the worker logs for the job ID. Restarting a worker may leave older messages pending. |
| A job fails with insufficient source content | Try a broader question. The worker usually needs two readable pages. |

After editing `.env`, run `docker compose up -d --force-recreate api worker` when no jobs are running.

## Stop the services

```bash
docker compose down
```

This keeps the named volumes. Adding `-v` deletes the stored PostgreSQL, Redis and Weaviate data.

## Run the app outside Docker

For development, [run-local.sh](run-local.sh) starts the data services in Docker and runs the API, worker and website on your machine. You need Bash, Java 25, uv with Python 3.14, Node.js and curl. Use the default ports and the same local settings as above.

```bash
bash run-local.sh
```

Press Ctrl+C to stop the local processes. Run `docker compose stop postgres redis weaviate` to stop the data services.
