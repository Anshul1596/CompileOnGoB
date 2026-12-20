# CompileOnGo — Backend

Express API that powers [CompileOnGo](https://github.com/Anshul1596/CompileOnGoF): multi-language code execution plus AI debugging.

## Features

- Run code in Python, JavaScript, C, C++ and Java locally via `compile-run`, with stdin support
- Optional self-hosted [Piston](https://github.com/engineer-man/piston) executor with 14 mapped languages (adds TypeScript, Go, Rust, Ruby, PHP, Bash, Kotlin, Swift, Lua)
- AI debugging via the Groq API with three modes: `normal` (explain the error), `fix` (return corrected code), and `bro` (explain it like a friend)
- Docker image with the required language toolchains (Python, gcc/g++, JDK) preinstalled

## API

| Endpoint | Description |
|---|---|
| `GET /` | Health check |
| `GET /api/languages` | List supported languages for the active executor |
| `POST /api/run` | Run code. Body: `{ language, code, stdin }` → `{ stdout, stderr, exitCode }` |
| `POST /api/ai` | AI help. Body: `{ language, code, stdout, stderr, mode }` where mode is `normal`, `fix`, or `bro` |

## Configuration

Set these in a `.env` file (never commit real keys):

| Variable | Purpose |
|---|---|
| `PORT` | Server port (default `5000`) |
| `GROQ_API_KEY` | API key for AI debugging |
| `GROQ_MODEL` | Groq model to use (default `openai/gpt-oss-120b`) |
| `EXECUTOR` | `compile-run` (default, local toolchains) or `piston` |
| `PISTON_URL` | Your self-hosted Piston execute endpoint (Piston mode only) |
| `PISTON_SECRET` | Optional shared secret sent as `X-Piston-Secret` (Piston mode only) |

## Run locally

Requires Node.js plus the toolchains for the languages you want to run (Python, gcc/g++, JDK).

```bash
npm install
npm start        # or: npm run dev  (auto-restart on changes)
```

## Run with Docker

```bash
docker build -t compileongo-backend .
docker run -p 5000:5000 --env-file .env compileongo-backend
```

## Security note

This service executes submitted code. Before exposing it publicly, run it in an isolated environment and add authentication, rate limiting, and execution timeouts — or use the Piston executor, which sandboxes runs.
