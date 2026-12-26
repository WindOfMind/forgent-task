# forgent-task

Upload PDF tender documents, add questions, and submit them so the server can answer from the uploaded files.

The repo has two packages and no root `package.json`:

- `server/` — Express API (default port `3001`)
- `app/` — Next.js UI (default port `3000`)

There is no root install or start script. Run each package from its own directory.

## Prerequisites

- [Node.js](https://nodejs.org/en) 18.18 or newer (the Next.js app requires this). `npm run watch` also needs a Node release that supports `--experimental-strip-types` (Node 22.6 or newer)
- An Anthropic API key if you want file upload and question answering to succeed

## Server

From `server/`:

```bash
cp .env.example .env.local
```

Edit `server/.env.local` and set `ANTHROPIC_API_KEY`. The server loads `.env.local` from the `server/` working directory.

| Variable | Used by the server | Notes |
| --- | --- | --- |
| `PORT` | Yes | Defaults to `3001` if unset |
| `ANTHROPIC_API_KEY` | Yes | Required for PDF upload and answering questions |
| `ANTHROPIC_MAX_TOKENS` | Yes | Defaults to `1024 * 1024 * 1024` if unset. `.env.example` sets `1024` |
| `ANTHROPIC_MODEL` | No | Present in `.env.example`. The Anthropic helper always uses `claude-sonnet-4-20250514` |

The JSON store is `server/data/db.json`. That `data/` directory is gitignored and is not in the repo. Create it before the first start, or database initialization fails:

```bash
mkdir -p data
npm install
npm run run
```

The API listens at [http://localhost:3001](http://localhost:3001). Scripts in `server/package.json`:

| Command | What it does |
| --- | --- |
| `npm run run` | Start the server with `ts-node` |
| `npm run watch` | Start with Node `--experimental-strip-types --watch` |
| `npm test` | Run Vitest |

There is no `npm start` / `npm run start` script.

`server/start-server.sh` installs dependencies and runs `npm run watch`. The file is not executable, and it `cd`s into `server/` relative to the current directory. From the repo root, after `server/.env.local` and `server/data/` exist, run `bash server/start-server.sh`.

### API

The UI calls these routes under `/api`:

| Method | Path | Purpose |
| --- | --- | --- |
| `POST` | `/api/tender/file` | Upload one PDF (`multipart` field `file`) |
| `GET` | `/api/tender/files` | List stored files |
| `POST` | `/api/tender/question` | Add a question (`{ "question": "..." }`) |
| `GET` | `/api/tender/questions` | List questions and any answers |
| `DELETE` | `/api/tender/question/:id` | Delete a question |
| `POST` | `/api/tender/submit` | Answer questions that do not yet have an answer |

Only `application/pdf` uploads are accepted. The database keeps the three most recently added files. Submit sends every stored Anthropic file id with each unanswered question. Submit returns `404` when no files are stored.

### Tests

`npm test` currently posts to `/api/question/add`. That route does not exist; adding a question is `POST /api/tender/question`. The suite fails against the current server.

## Client

`app/.env.local` is already in the repo:

```
NEXT_PUBLIC_API_URL=http://localhost:3001/api
```

If the API is not on port `3001`, change that URL (keep the `/api` suffix) and restart the Next.js dev server.

From `app/`, in a second terminal:

```bash
npm install
npm run dev
```

Open [http://localhost:3000](http://localhost:3000).

On that page you can:

1. Select a PDF and upload it
2. Add questions, and delete them if needed
3. Click **Submit** to request answers for questions that do not have one yet
4. Expand a question to read its answer

Client scripts: `npm run dev`, `npm run build`, `npm start` (production server after a build), `npm run lint`.
