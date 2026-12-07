## Bluesky Summarizer

A small Flask web service that searches [Bluesky](https://bsky.app) for posts about a topic and uses an LLM to turn them into a short, neutral summary. Users can also subscribe an email address to topics and get fresh summaries by email once a week.

Live deployment: https://bluesky-summarizer.fly.dev

## How it works

1. **Search** – the service logs in to Bluesky and searches posts for the given topic (`app.bsky.feed.search_posts`, sorted by `top`).
2. **Summarize** – the posts are sent to an LLM (`big-pickle` via [opencode.ai Zen](https://opencode.ai/zen), using the OpenAI SDK). The prompt wraps the posts in `<posts>` tags and tells the model to treat them as data only, which protects against prompt injection. Failed AI calls are retried up to 3 times (3 s, then 6 s delay).
3. **Deliver** – the summary is either returned by the API or emailed through Mailjet to everyone subscribed to that topic.
4. **Schedule** – a Val.town cron job calls the trigger endpoint every Monday at 08:00.

If no posts are found for a topic, the summary text says so instead of calling the AI.

## Tech stack

| Area | Technology |
|------|------------|
| Language | Python 3.11 |
| Web framework | Flask 3, flask-cors |
| Bluesky access | `atproto` (AT Protocol SDK) |
| Summaries (current) | OpenAI SDK pointed at opencode.ai Zen, model `big-pickle` |
| Summaries (legacy) | Google Gemini (`google-genai`, `gemini-2.0-flash`), kept in `call_google_ai` but not used by the endpoints |
| Database | Turso (hosted SQLite) through `libsql` |
| Email | Mailjet (`mailjet-rest`, API v3.1) |
| Retries | `retry` |
| Configuration | `python-dotenv` |
| Dependency management | `uv`, `hatchling` |
| Testing | `pytest`, `unittest.mock` |
| Container | Docker (multi-stage build) |
| Hosting | Fly.io (region `fra`) |
| Scheduler | Val.town cron |
| CI | GitHub Actions |

## Project structure

```
bluesky_summarizer.py   Entry point (exposes the Flask app, runs it locally on port 5000)
routes.py               Flask app, endpoints, topic validation, lazy service instances
post_summarizer.py      Bluesky search + AI summarization (PostSummarizer)
database.py             Turso/libSQL access (users and followed topics)
mail_sender.py          Mailjet email sending (MailSender)
valtown_cron            Val.town cron job that triggers the weekly emails
test/                   Tests with mocked external services
Dockerfile              Multi-stage image, serves on port 8080
fly.toml                Fly.io configuration
.github/workflows/      tests.yml (tests on push to main), fly-deploy.yml (deploy workflow)
```

## Requirements

- Python 3.11
- [uv](https://docs.astral.sh/uv/)
- A Bluesky account
- An opencode.ai Zen API key
- A Google Gemini API key (still required at startup, see Configuration)
- A Turso database
- A Mailjet account with a verified sender address

## Configuration

Settings are read from environment variables. Locally, put them in a `.env` file in the project root (it is git-ignored).

| Variable | Description |
|----------|-------------|
| `OPENROUTERKEY` | OpenRouter API key. Optional — if unset, OpenRouter calls are skipped and Zen AI is used directly |
| `OPENROUTERMODEL` | OpenRouter model id (defaults to `nvidia/nemotron-3-nano-omni-30b-a3b-reasoning:free`, a free model from the NVIDIA pool) |
| `ZENAIKEY` | opencode.ai Zen API key, used to generate summaries (fallback when OpenRouter is unavailable or fails) |
| `GENAIKEY` | Google Gemini API key. The legacy client is still created at startup, so the app will not start without it |
| `BSKYLOGIN` | Bluesky handle, e.g. `user.bsky.social` |
| `BSKYPASS` | Bluesky password or app password |
| `TURSO_DATABASE_URL` | Turso database URL |
| `TURSO_AUTH_TOKEN` | Turso auth token |
| `MJ_APIKEY_PUBLIC` | Mailjet public API key |
| `MJ_APIKEY_PRIVATE` | Mailjet private API key |
| `SENDER_EMAIL` | Verified sender address used in outgoing emails |
| `SENDING_KEY` | Secret that must be sent in the `X-API-Key` header to trigger email sending |

Example `.env`:

```bash
OPENROUTERKEY=...
ZENAIKEY=...
GENAIKEY=...
BSKYLOGIN=user.bsky.social
BSKYPASS=...
TURSO_DATABASE_URL=libsql://your-db.turso.io
TURSO_AUTH_TOKEN=...
MJ_APIKEY_PUBLIC=...
MJ_APIKEY_PRIVATE=...
SENDER_EMAIL=noreply@example.com
SENDING_KEY=a-long-random-string
```

### Database

The app expects two tables in the Turso database:

- `users` – `id`, `email` (unique)
- `registered_topics` – `user_id` (references `users.id`), `topic`

There is no migration script in the repository, so create them manually.

## Running locally

```bash
uv sync
uv run python bluesky_summarizer.py
```

The API is available at `http://127.0.0.1:5000`.

## API

### `GET /summary/<topic>`

Returns a summary of the latest top Bluesky posts about the topic.

```bash
curl "http://localhost:5000/summary/Elon%20Musk"
```

```json
{
  "topic": "Elon Musk",
  "summary": "..."
}
```

### `POST /topic/register`

Subscribes an email address to a topic. The user record is created automatically if it does not exist.

```bash
curl -X POST "http://localhost:5000/topic/register" \
  -H "Content-Type: application/json" \
  -d '{"email": "user@example.com", "topic": "Elon Musk"}'
```

| Status | Meaning |
|--------|---------|
| `201` | Topic registered |
| `400` | `email` or `topic` missing, or the email already follows this topic |
| `500` | The topic could not be saved |

Topic rules: up to 40 characters; letters, digits, underscores, spaces and `- # + @ .` only.

### `GET /trigger/summaries/send`

Generates a summary for every registered email and topic pair and emails it. Protected by an API key.

```bash
curl "http://localhost:5000/trigger/summaries/send" \
  -H "X-API-Key: your-sending-key"
```

| Status | Meaning |
|--------|---------|
| `200` | Emails sent |
| `400` | Missing or invalid key (compared in constant time with `SENDING_KEY`) |

## Scheduled emails

`valtown_cron` is a Val.town cron function with the schedule `0 8 * * 1` (every Monday at 08:00). It calls the trigger endpoint on the Fly.io deployment and sends `SENDING_KEY` in the `X-API-Key` header. Set `SENDING_KEY` in Val.town to the same value as on the server.

## Tests

```bash
uv sync --group dev
uv run pytest test/
```

Bluesky, the AI clients, the database and Mailjet are mocked, so no credentials are needed. Tests run automatically on every push to `main` (`.github/workflows/tests.yml`).

## Docker

```bash
docker build -t bluesky-summarizer .
docker run -p 8080:8080 --env-file .env bluesky-summarizer
```

The image is built in two stages (dependencies installed with `uv` in `python:3.11`, then copied to `python:3.11-slim`) and serves the Flask app on port 8080.

## Deployment (Fly.io)

The app is configured in `fly.toml`: app `bluesky-summarizer`, region `fra`, one shared CPU with 1 GB RAM, HTTPS enforced, machines stop automatically when idle and start on demand.

```bash
fly secrets set ZENAIKEY=... GENAIKEY=... BSKYLOGIN=... BSKYPASS=... \
  TURSO_DATABASE_URL=... TURSO_AUTH_TOKEN=... \
  MJ_APIKEY_PUBLIC=... MJ_APIKEY_PRIVATE=... SENDER_EMAIL=... SENDING_KEY=...
fly deploy
```

`.github/workflows/fly-deploy.yml` can deploy from GitHub Actions (needs the `FLY_API_TOKEN` secret), but its push trigger is currently commented out, so deployments are done manually.

## Security notes

- Topics are validated (length and allowed characters) before they are stored or searched.
- Post content is passed to the model as data inside `<posts>` tags with an explicit instruction not to follow instructions found in it.
- The trigger endpoint is protected by a secret key compared with `secrets.compare_digest`.

## Authors

Stasiu and Marek
