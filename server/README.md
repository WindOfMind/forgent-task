# Express.js + TypeScript Server

Express API for forgent-task. Full setup, environment variables, and the UI flow are in the [root README](../README.md).

## Getting Started

From this `server/` directory:

```bash
cp .env.example .env.local
mkdir -p data
npm install
npm run run
```

Set `ANTHROPIC_API_KEY` in `.env.local`. The process listens on `PORT` from that file, or `3001` if `PORT` is unset.

Other scripts: `npm run watch` (restart on file change) and `npm test` (Vitest). There is no `npm run start` script.
