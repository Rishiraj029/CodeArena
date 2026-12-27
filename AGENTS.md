# AGENTS.md

Instructions for every coding agent working on CodeArena. Read this fully before doing anything.

## Project
CodeArena is a browser coding-practice platform with collaborative sessions, being grown toward a LeetCode-style product.
Stack: React 19 + Vite (JavaScript/JSX), Express 5 (ES modules), MongoDB + Mongoose, Clerk, Judge0, Stream, Inngest.

## Start of every session
1. Read `docs/STATUS.md` (what was done last and what is next).
2. Read `docs/ROADMAP.md` and work only on the current stage.
3. Inspect the code you will touch. Code is the truth; the README and old docs may be out of date.

## How to work
- The owner is learning. Explain choices in plain language.
- Propose a short plan and wait for approval before changing code.
- One feature or refactor per branch and pull request. Keep changes small.
- Never mix a folder move with a behaviour change.
- Ask before adding a dependency, changing a schema, or changing an API response.
- Do not convert to TypeScript or change frameworks unless asked.

## Commands
Check the scripts in the root, `backend/` and `frontend/` `package.json` files. Do not invent commands.
When tests, Docker or CI are added, record the exact commands here.

## Security rules
- Never commit secrets or `.env` files. Keep `.env.example` current, with placeholders only.
- Never send hidden test cases, expected outputs or provider keys to the browser.
- The server decides verdicts, scores, ranks and paid access. Never trust these from the client.
- Protect every write route with authentication and ownership checks. Validate input.
- Rate-limit routes that run code or cost money.
- Verify webhook signatures and make webhook handlers safe to run twice.
- Payments stay in test mode unless the owner explicitly says otherwise.

## Definition of done
A feature is done only when all of these are true:
1. It works, and you ran it. Report the real results, including failures.
2. Lint and tests pass (once they exist).
3. `docs/features/<feature-name>.md` is written or updated.
4. `docs/STATUS.md` is updated.
5. README and `.env.example` are updated if setup changed.

## Feature doc template (`docs/features/<feature-name>.md`)
```
# <Feature name>
## What it does        (user's point of view)
## How it works        (request flow, key files)
## API                 (method, route, auth, request, response, errors)
## Data                (schema and index changes, migration steps)
## Config              (environment variables, services)
## How to test
## Limitations and next steps
```

## STATUS.md template
Update this before you stop, especially if the work is unfinished. Another agent may continue it.
```
# Status
Current stage:
Branch:
Done:
In progress (files touched):
Next step:
Open questions / known issues:
```

## Decisions
Record significant choices in `docs/decisions/NNN-title.md`: context, decision, reason, alternatives.