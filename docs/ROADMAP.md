# CodeArena Roadmap

Written from the project brief, design doc and folder list. The source code has not been reviewed yet, so Stage 0 verifies the assumptions.

## Principles
- One deployable backend (a modular monolith) plus one background worker. No microservices.
- Keep `backend/` and `frontend/` where they are.
- Add a tool only when a feature needs it.

## Stage 0: Audit and fix risks
- Check `submissionService.js`: does "accepted" require the output to match an expected output, or only that the code ran? If only that it ran, any program that runs counts as solved.
- Check which routes are unauthenticated, especially `/api/execute`, and the session cleanup routes.
- Check the session difficulty mismatch (`medium` vs `moderate`).
- Confirm no secrets are in git history.
- Fix the README (it says TypeScript; the code is JavaScript).

Done when: findings are written in `docs/STATUS.md` and the serious ones are fixed.

## Stage 1: Foundation
- `.env.example` files and startup validation of environment variables.
- Vitest + Supertest for the API; first tests cover auth, submissions and sessions.
- Dockerfile and `docker-compose.yml` for backend, frontend and MongoDB. Keep hosted Judge0: self-hosting it has special Linux requirements.
- GitHub Actions: install, lint, test, build.

Done when: a fresh clone starts from documented steps and CI passes.

## Stage 2: Restructure (no behaviour changes)
Move one feature at a time, running tests after each move.

```
CodeArena/
├── AGENTS.md
├── docker-compose.yml
├── Dockerfile
├── .github/workflows/ci.yml
├── docs/
│   ├── ROADMAP.md
│   ├── STATUS.md
│   ├── features/
│   └── decisions/
├── backend/
│   ├── src/
│   │   ├── app.js            # Express setup
│   │   ├── server.js         # startup only
│   │   ├── config/           # env, db, redis
│   │   ├── middleware/       # auth, errors, rate limit
│   │   ├── modules/
│   │   │   ├── sessions/     # routes, controller, service, model
│   │   │   ├── submissions/
│   │   │   ├── users/
│   │   │   ├── chat/
│   │   │   ├── problems/     # Stage 3
│   │   │   ├── rankings/     # Stage 5
│   │   │   └── billing/      # Stage 6
│   │   ├── integrations/     # judge0, stream, inngest
│   │   └── workers/          # Stage 4
│   └── tests/
└── frontend/src/
    ├── app/                  # providers, router
    ├── features/             # problems, submissions, sessions, profile, ...
    └── shared/               # components, hooks, lib
```

Create folders only when they have a file to hold.

## Stage 3: Problems and trusted judging
This is the step that makes it feel like LeetCode, and ranking depends on it.
- `Problem` model in MongoDB; seed it from `frontend/src/data/problems.js`.
- Keep existing problem IDs so old submissions still match.
- Sample tests are public; hidden tests stay on the server.
- A per-language test harness calls the user's function with each test input.
- "Run" uses sample tests; "Submit" uses all tests.
- Old submissions do not count towards ranking unless re-judged.

## Stage 4: Redis and a judging queue
- Add Redis to Docker Compose, and BullMQ.
- Submit saves a `pending` submission and queues a job; a worker judges it; the UI polls for the result.
- Retries, timeouts, no duplicate processing.
- Per-user rate limits for run and submit (a simple version can be added earlier if Stage 0 shows abuse risk).

## Stage 5: Ranking
Version 1:
- Points for the first accepted solution of each problem: easy 10, moderate 25, hard 50.
- Ties: whoever reached the score first ranks higher.
- MongoDB is the source of truth; a Redis sorted set serves the leaderboard and can be rebuilt from MongoDB.
- Leaderboard page and rank on the profile.

Later: Elo-style ratings, once battles have clear winner rules.

## Stage 6: Payments (Razorpay, test mode)
- One "Pro" plan. Suggested perks: higher run limits and extra analytics. Core practice stays free.
- Server creates the order or subscription; the browser opens Razorpay Checkout.
- Verify the signature; grant access from the verified webhook.
- Store payment events; ignore duplicates; handle failure, cancellation and expiry.
- Start with a one-time purchase, then add subscriptions.

## Stage 7: Production and portfolio
- Deploy, structured logs, error tracking, health checks, database backups.
- Security headers, CORS, request size limits.
- README with architecture diagram, screenshots, live demo and the trade-offs you made.

## Later ideas
Shared editor synchronisation, timed battles, contests, admin problem editor.

## Internship note
A working live demo matters more than a long list of tools. If time is short, finish Stages 0, 1, 3 and 5, then deploy.
