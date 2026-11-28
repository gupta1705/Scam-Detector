# ScamShield: Detailed Build Guide (50 hours)

> Paste or upload a suspicious SMS, WhatsApp message, email or UPI request. ScamShield tells you how likely it is to be a scam, explains why with citations from official advisories (RBI, CERT-In, cybercrime.gov.in), and tells you what to do next.

**Project home:** `C:\dev\scamshield`
**This file:** `C:\dev\scamshield\docs\ROADMAP.md`

---

## How to use this guide

- **Write every line of code yourself.** This guide tells you *what* to build and *what to watch out for*, never the finished code. Install commands are given because they're setup, not learning.
- Each phase has:
  - **Goal** and **time budget**
  - **Learn first**: concepts plus the official docs to read (docs beat tutorials)
  - **Steps**: what to build, with hints and common mistakes
  - **Done when**: a checklist. Don't move on until every box is ticked
  - **Interview check**: questions you should be able to answer out loud
- **Time-box.** If a step takes more than twice its budget, write down the problem, take the simplest working path, and move on. Come back later.
- **Commit after every step**, with a meaningful message (`feat(api): add signup route`). Work on a branch per phase and merge it with a PR.
- Keep a `docs/LEARNINGS.md` file and write 3–5 bullet points after each phase. It becomes your interview prep notes.
- If you're stuck: read the error message fully, then the docs, then search, then ask. Before asking, write down what you expected and what actually happened.

---

## Final tech stack

| Layer | Tech |
|---|---|
| Frontend | **Next.js (App Router) + React + TypeScript**, Tailwind CSS, TanStack Query |
| Main backend | **Node.js 20 + Express + TypeScript**, Zod, JWT, bcrypt, express-rate-limit |
| Database access | Raw SQL with `pg` first, then **Prisma** |
| Database | **PostgreSQL 16 + pgvector** |
| AI service | **Python 3.11 + FastAPI**, Pydantic |
| Model training | pandas, scikit-learn, **PyTorch**, Hugging Face `transformers`/`datasets`, Jupyter, Google Colab, **MLflow** |
| RAG | pypdf, sentence-transformers, pgvector, Postgres full-text search, cross-encoder reranker, **Claude API**, written by hand |
| Agent | **LangGraph** |
| Streaming | Server-Sent Events (SSE) |
| Testing | Vitest + Supertest (Node), pytest (Python) |
| DevOps | Git/GitHub, Docker + Docker Compose, GitHub Actions, Vercel (web), Render (api + ai), Neon or Supabase (managed Postgres) |

### Architecture
```
Browser
  │
  ▼
Next.js (web, :3000)
  │  fetch + cookies, SSE
  ▼
Express API (api, :4000) ── users, auth, checks, feedback, cache
  │  HTTP + shared secret, SSE relay
  ▼
FastAPI AI service (ai, :8000)
  ├─ /classify  → your fine-tuned DistilBERT
  ├─ /explain   → RAG (hybrid search + rerank + Claude)
  └─ /analyze   → LangGraph agent (streams over SSE)
  │
  ▼
PostgreSQL + pgvector (db, :5432) ── shared by api (app tables) and ai (chunks table)
```

### Repo layout (you build this up phase by phase)
```
C:\dev\scamshield\
├─ web/            Next.js frontend              (Phase 2)
├─ api/            Express backend               (Phase 1)
├─ ai/             FastAPI service, RAG, agent   (Phases 4–6)
├─ training/       notebooks + training scripts  (Phase 3)
├─ data/
│  ├─ raw/         downloaded datasets (git-ignored)
│  ├─ processed/   cleaned CSVs (git-ignored if large)
│  └─ advisories/  PDFs for RAG (git-ignored)
├─ docs/           this guide, LEARNINGS.md, architecture diagram
├─ docker-compose.yml
├─ .gitignore
└─ README.md
```

---

## Phase overview

| # | Phase | Hours | Running total |
|---|---|---|---|
| 0 | Setup & fundamentals | 4 | 4 |
| 1 | Express API + database + auth | 7 | 11 |
| 2 | Next.js frontend | 7 | 18 |
| 3 | Model training | 9 | 27 |
| 4 | Python AI service | 3 | 30 |
| 5 | RAG pipeline | 7 | 37 |
| 6 | LangGraph agent + streaming | 4 | 41 |
| 7 | Integration | 4 | 45 |
| 8 | Testing, CI/CD, deploy, docs | 5 | 50 |

---

# Phase 0: Setup & fundamentals (0–4h)

**Goal:** tools installed, repo on GitHub, Postgres + pgvector running in Docker, and enough JavaScript/TypeScript to start Phase 1.

## Learn first
- What Git is: commits, branches, remotes. Read *Pro Git*, chapters 1–3 (git-scm.com/book)
- What Docker is: images vs containers, volumes, ports (docs.docker.com, "Get started")
- JavaScript: javascript.info, Part 1 (only the sections listed in step 0.4)
- TypeScript: typescriptlang.org, "TypeScript for JavaScript Programmers" (about 30 minutes)

## Steps

### 0.1 Install the tools (≈45 min)
- Node.js **20 LTS** (nodejs.org). Check with `node -v` and `npm -v`.
- Python **3.11** (python.org). **Tick "Add python.exe to PATH".** Check with `python --version`.
- Git (git-scm.com). During setup, pick "VS Code" as the editor and "main" as the default branch name.
- Docker Desktop. Enable the WSL2 backend when it asks, then restart Windows.
- VS Code extensions: ESLint, Prettier, Python, Pylance, Prisma, Tailwind CSS IntelliSense, Docker, Jupyter, Thunder Client (API testing).
- ⚠️ **Common problem:** `python` opens the Microsoft Store. Turn off "App execution aliases" for python in Windows Settings.

### 0.2 Set up Git and GitHub (≈20 min)
- `git config --global user.name` and `user.email`.
- Create an SSH key (`ssh-keygen -t ed25519`), add the public key to GitHub, and test with `ssh -T git@github.com`.
- Create an **empty** GitHub repo called `scamshield` (no README; you'll push yours).

### 0.3 Initialise the repo (≈15 min)
- In `C:\dev\scamshield`: `git init`. (The `docs/` folder with this guide already exists. Commit it too.)
- Create the top-level folders from the repo layout. Git ignores empty folders, so add a `.gitkeep` file to each one.
- Write a `.gitignore` covering: `node_modules/`, `.env`, `.venv/`, `__pycache__/`, `.next/`, `dist/`, `data/raw/`, `data/advisories/`, `*.pt`, `*.safetensors`, `mlruns/`, `.ipynb_checkpoints/`.
- Write a one-paragraph `README.md` describing the problem.
- First commit, add the remote, push.

### 0.4 JavaScript and TypeScript crash course (≈2h)
Do small exercises in a throwaway `playground/` folder (git-ignored), run with `node file.js` / `npx tsx file.ts`.
- **JavaScript:** `let`/`const`, functions vs arrow functions, objects and arrays, `map`/`filter`/`reduce`, destructuring, spread, template strings, `import`/`export`, truthy/falsy, `===`.
- **Async (the most important part):** the event loop (at a high level), Promises, `async`/`await`, `try`/`catch` with `await`, `Promise.all`.
- **TypeScript:** type annotations, `interface` vs `type`, union types (`"scam" | "safe"`), optional fields, generics (just `Array<T>` and `Promise<T>`), `unknown` vs `any`.
- **Exercise:** write a function that fetches `https://jsonplaceholder.typicode.com/posts`, types the response with an interface, and prints the titles of posts by user 1. Use `async`/`await` and handle errors.

### 0.5 Postgres + pgvector in Docker (≈30 min)
- Write `docker-compose.yml` with one service, `db`:
  - image: `pgvector/pgvector:pg16`
  - environment: user, password and database name, read from a root `.env` file (commit a `.env.example` with fake values)
  - port `5432:5432`
  - a **named volume** for `/var/lib/postgresql/data`, so data survives restarts
- Run `docker compose up -d`, then `docker compose ps` and `docker compose logs db`.
- Connect: `docker compose exec db psql -U <user> -d <db>`.
- Run `CREATE EXTENSION IF NOT EXISTS vector;` and `\dx` to confirm it's installed.
- Practise SQL by hand: create a `test` table, insert, select, update, delete, then drop it.
- ⚠️ If port 5432 is busy, a local Postgres install is already running. Stop it or map to `5433:5432`.

### 0.6 Git workflow practice (≈10 min)
- Create the branch `phase-0`, commit, push, open a PR on GitHub, merge it, then pull `main`.
- From now on: one branch per phase, merged with a PR.

## Done when
- [ ] `node -v`, `python --version`, `git --version` and `docker --version` all work
- [ ] The repo is on GitHub, with `.gitignore`, `README.md`, the folders and `docker-compose.yml`
- [ ] `docker compose up -d` starts Postgres and `\dx` shows `vector`
- [ ] The JS/TS exercise runs and handles errors
- [ ] You merged at least one PR

## Interview check
- What's the difference between an image and a container? Why use a volume?
- What does `await` do? What happens if you forget it?
- `interface` vs `type` in TypeScript?
- Why is `.env` git-ignored but `.env.example` committed?

---

# Phase 1: Express API + database + auth (4–11h)

**Goal:** a typed, tested REST API with secure cookie-based auth and Postgres storage. Checks return a **mock** verdict for now.

## Learn first
- HTTP basics: methods, status codes (200, 201, 400, 401, 403, 404, 409, 429, 500), headers, cookies (MDN, "HTTP overview")
- Express: expressjs.com, the "Guide" pages on routing, middleware, error handling
- Prisma: prisma.io/docs, "Getting started" and "Prisma schema"
- Auth concepts: password hashing (why bcrypt is slow on purpose), JWT structure (header.payload.signature), httpOnly / Secure / SameSite cookie flags (OWASP cheat sheets: "Password Storage", "Session Management")

## Target folder structure
```
api/
├─ src/
│  ├─ index.ts            starts the server
│  ├─ app.ts              builds the Express app (exported separately for tests)
│  ├─ config.ts           reads + validates env vars
│  ├─ db/                 pg pool (step 1.4), prisma client (step 1.5)
│  ├─ middleware/         logger, requireAuth, errorHandler, rateLimit
│  ├─ routes/             auth.routes.ts, checks.routes.ts
│  ├─ services/           business logic (no req/res here)
│  ├─ schemas/            Zod schemas
│  └─ utils/              HttpError class, etc.
├─ prisma/schema.prisma
├─ tests/
├─ .env.example
├─ package.json
└─ tsconfig.json
```
**Why separate `app.ts` from `index.ts`?** Tests import the app without opening a real port.

## Steps

### 1.1 Project setup (≈30 min)
- `cd api`, `npm init -y`.
- Install: `express cors cookie-parser zod dotenv`. Dev dependencies: `typescript tsx @types/node @types/express @types/cors @types/cookie-parser eslint prettier`.
- `npx tsc --init`. Set `strict: true`, `outDir: dist`, `rootDir: src`, a modern `target`, and the matching module settings.
- Scripts in `package.json`: `dev` (tsx watch), `build` (tsc), `start` (node dist), `test`, `lint`.
- `config.ts`: validate env vars **with Zod at startup** (PORT, DATABASE_URL, JWT_SECRET, AI_SERVICE_URL, AI_SHARED_SECRET, WEB_ORIGIN). Crash immediately with a clear message if one is missing. This is called "fail fast".

### 1.2 First server (≈20 min)
- `GET /health` returns `{ status: "ok" }`.
- Run it with `npm run dev` and hit it with Thunder Client.

### 1.3 Middleware (≈45 min)
- Order matters. Use: CORS (allow only `WEB_ORIGIN`, `credentials: true`), then JSON body parser (with a size limit, e.g. 50kb), then cookie parser, then **your own request logger** (method, path, status, duration in ms; hint: listen for the response's `finish` event), then routes, then 404 handler, then **error handler last**.
- Write an `HttpError` class with `status` and `message`. The error handler sends `{ error: { message } }` with the right status. It hides details for 500s in production and logs them instead.
- Express 4 doesn't catch errors from `async` handlers. Either use Express 5 or write a small `asyncHandler` wrapper yourself, and understand why it's needed.

### 1.4 Raw SQL first (≈1h)
- Install `pg` + `@types/pg`. Create a connection **pool** in `db/pool.ts`.
- Using `psql`, create a `users` table yourself: `id` (UUID primary key, default `gen_random_uuid()`), `email` (unique, not null), `password_hash`, `created_at` (default `now()`).
- Write two functions: `createUser(email, hash)` and `findUserByEmail(email)` using **parameterised queries** (`$1`, `$2`).
- Try a string-concatenated query on a test table with input like `' OR '1'='1` and see the injection happen. Then see the parameterised version block it.
- Add an index and run `EXPLAIN ANALYZE` on a lookup by email, with and without the index.
- Commit. This code gets replaced in the next step; it exists so you understand what the ORM does for you.

### 1.5 Move to Prisma (≈1h)
- `npm i prisma @prisma/client`, `npx prisma init`.
- Drop the hand-made table. Define the models in `schema.prisma`:
  - **User**: id (uuid), email (unique), passwordHash, createdAt, checks[]
  - **Check**: id, userId (relation), inputText, inputHash (indexed, for the cache in Phase 7), label (`scam` / `suspicious` / `safe`), score (Float), explanation (Text, nullable), sources (Json, nullable), status (`pending` / `done` / `failed`), createdAt. Index on `(userId, createdAt)`.
  - **Feedback**: id, checkId (unique: one feedback per check), userId, isCorrect (Boolean), comment (nullable), createdAt
- `npx prisma migrate dev --name init`. Open `prisma/migrations/.../migration.sql` and **read the SQL it generated**.
- Use `npx prisma studio` to look at the tables.
- Create one shared Prisma client (a singleton). Don't create a new client per request.

### 1.6 Auth (≈1.5h)
- Install `bcrypt` (or `bcryptjs` if native builds fail on Windows) and `jsonwebtoken` + types.
- Zod schemas: email format, password at least 8 characters.
- **`POST /auth/signup`:** validate, check whether the email exists (409 if so), hash with bcrypt (cost about 10–12), create the user, log them in (set the cookie), return 201 with `{ id, email }`. **Never return passwordHash.**
- **`POST /auth/login`:** validate, find the user, `bcrypt.compare`. On failure, return **the same 401 message** whether the email or the password was wrong (so attackers can't tell which emails exist). Sign a JWT with `{ sub: userId }` and a 7-day expiry. Set it as a cookie with `httpOnly`, `sameSite: "lax"`, `secure` in production, `path: "/"`, `maxAge`.
- **`POST /auth/logout`:** clear the cookie.
- **`GET /auth/me`:** returns the current user.
- **`requireAuth` middleware:** read the cookie, verify the JWT, attach `req.userId`, and return 401 otherwise. Learn how to extend Express's `Request` type in TS (declaration merging).

### 1.7 Check routes, mocked for now (≈1h)
- All routes use `requireAuth`.
- **`POST /api/checks`** with body `{ text }` (Zod: 5–5000 characters). Call a `mockAnalyze(text)` service that returns a fake label and score (e.g. "scam" if the text contains "KYC" or "urgent"). Save a Check, return 201 with the check.
- **`GET /api/checks?cursor=&limit=`**: the user's checks, newest first. Use **cursor pagination** (learn why it beats offset for feeds).
- **`GET /api/checks/:id`**: return 404 if the check doesn't exist **or belongs to another user**. Never leak other users' data. This bug class is called IDOR; look it up.
- **`POST /api/checks/:id/feedback`** with `{ isCorrect, comment? }`. Upsert so it's one feedback per check.
- Keep the logic in `services/` and keep routes thin (parse input, call the service, send the response).

### 1.8 Rate limiting (≈15 min)
- `express-rate-limit`: strict on `/auth/login` (e.g. 5 per minute per IP), moderate on `POST /api/checks` (e.g. 20 per minute). Return 429 with a clear message.

### 1.9 Tests (≈1h)
- Install `vitest supertest @types/supertest`.
- Use a **separate test database** (a second database in the same Postgres container, its own `DATABASE_URL` in `.env.test`). Reset the tables before each test file.
- Tests to write:
  - signup succeeds, then a duplicate signup returns 409
  - a wrong password returns 401
  - `GET /api/checks` without a cookie returns 401
  - you can create a check and read it back
  - user B gets 404 on user A's check
  - invalid input returns 400 with a helpful message

## Done when
- [ ] The whole flow works in Thunder Client: signup, then me, then create a check, then list, then feedback, then logout
- [ ] The password hash is never returned in any response
- [ ] Another user's check returns 404
- [ ] Login gets rate limited after repeated attempts
- [ ] `npm test` and `npm run lint` pass
- [ ] Phase branch merged with a PR

## Interview check
- Walk through what happens, step by step, when a request hits your Express app.
- Hashing vs encryption? Why bcrypt and not SHA-256?
- JWT in an httpOnly cookie vs in localStorage: what are the trade-offs (XSS vs CSRF)?
- What do `SameSite=Lax` and `httpOnly` protect against?
- What is SQL injection and how do parameterised queries prevent it?
- Cursor vs offset pagination?
- What is IDOR and how did you prevent it?
- When would you write raw SQL even with an ORM?

---

# Phase 2: Next.js frontend (11–18h)

**Goal:** a working, responsive UI against the mock API. React fundamentals first, Next.js features second.

## Learn first
- react.dev, "Learn" section: *Describing the UI*, *Adding Interactivity*, *Managing State* (the most important React reading)
- nextjs.org/docs, App Router: *Routing*, *Server and Client Components*, *Data Fetching*, *Rendering*, *Middleware*
- TanStack Query: "Overview", "Queries", "Mutations", "Query invalidation"
- Tailwind: "Utility-first fundamentals", "Responsive design"

## Target folder structure
```
web/
├─ app/
│  ├─ layout.tsx               root layout (navbar, providers)
│  ├─ page.tsx                 landing page
│  ├─ (auth)/login/page.tsx
│  ├─ (auth)/signup/page.tsx
│  ├─ (app)/check/page.tsx
│  ├─ (app)/history/page.tsx
│  ├─ (app)/history/[id]/page.tsx
│  └─ scams/page.tsx           server-rendered public page
├─ components/                 Button, Input, VerdictBadge, ScoreBar, SourceList, ...
├─ lib/api.ts                  typed fetch wrapper
├─ lib/types.ts                shared types (Check, User, ...)
├─ middleware.ts               route protection
└─ .env.local                  NEXT_PUBLIC_API_URL
```
`(auth)` and `(app)` are **route groups**: they organise folders without changing URLs. Look them up.

## Steps

### 2.1 Create the app (≈15 min)
- From the repo root: `npx create-next-app@latest web`, choosing TypeScript, ESLint, Tailwind and App Router, with no `src/` directory.
- Run it on :3000. Delete the boilerplate content.

### 2.2 React fundamentals, inside Next.js (≈1.5h)
Build these in a temporary `/playground` route, then delete it:
- A `Counter` component: `useState`, click handlers.
- A `MessageList` that takes `messages` as **props** and renders them with `.map` and stable **keys**.
- A **controlled form**: textarea plus a character counter plus a disabled submit button when the text is empty.
- `useEffect`: fetch from `/health` on mount and show the result. Learn the dependency array and cleanup, and **why you'll mostly use TanStack Query instead**.
- Lifting state up: two sibling components sharing state through their parent.
- Every component that uses state or effects needs `"use client"`. Notice the error when you forget it, and read why.

### 2.3 Layout and design basics (≈45 min)
- Root `layout.tsx`: page title and metadata, font, a navbar (logo, Check, History, Scam alerts, Login/Logout), a container.
- Build small reusable components with Tailwind: `Button` (variants: primary / secondary, loading state), `Input`, `Textarea`, `Card`, `VerdictBadge` (red scam / amber suspicious / green safe), `ScoreBar`.
- Mobile first: check at 375px width in the browser dev tools.

### 2.4 API client (≈30 min)
- `lib/api.ts`: one `apiFetch<T>(path, options)` function that:
  - prefixes `NEXT_PUBLIC_API_URL`
  - always sends `credentials: "include"` (otherwise cookies aren't sent cross-origin)
  - sets JSON headers
  - parses errors into a typed `ApiError` with status and message
- `lib/types.ts`: types matching your API's responses (`User`, `Check`, `Paginated<T>`).
- ⚠️ CORS: Express must allow origin `http://localhost:3000` with `credentials: true`, or the browser blocks responses. Read the CORS error in the console carefully.

### 2.5 TanStack Query setup (≈20 min)
- Create a `Providers` client component holding `QueryClientProvider` and wrap the app in it in `layout.tsx`.
- Learn query keys (`["checks"]`, `["check", id]`), `staleTime`, and invalidation.

### 2.6 Auth pages (≈1h)
- `/signup` and `/login`: controlled forms, client-side validation (matching your Zod rules), a disabled button while submitting, and the server error shown inline.
- Use a `useMutation` for login/signup. On success, redirect to `/check` with `useRouter`.
- A `useMe()` query hook (`GET /auth/me`) that drives the navbar (show the email and Logout when logged in).
- Logout: mutation, then clear the query cache, then redirect to `/login`.

### 2.7 Route protection (≈30 min)
- `middleware.ts`: for `/check` and `/history/*`, redirect to `/login?next=...` if the auth cookie is missing.
- ⚠️ The middleware only sees cookies sent to **Next's own domain**. Locally both apps are on `localhost`, so this works. In production the API is on a different domain, which is solved in Phase 8. For now, also handle a 401 from the API in the client by redirecting to login. **Defence in depth:** the API is the real gatekeeper; the middleware is only for user experience.

### 2.8 Check page (≈1h)
- Textarea (with character limit), a "Try an example" button that fills in a sample scam text, and a submit button.
- `useMutation` posting to `/api/checks`. While pending, show a skeleton loader. On success, show the **ResultCard**: verdict badge, score bar (percentage), explanation (placeholder text for now), sources list (empty for now), and "Was this right? 👍 👎" buttons.
- On success, invalidate `["checks"]` so the history page refreshes.
- Leave room in the design for Phase 7, when this page shows **live streaming steps** ("Classifying…", "Checking link…").

### 2.9 History pages (≈45 min)
- `/history`: `useInfiniteQuery` with your cursor pagination and a "Load more" button. Each row shows a short preview of the text, the badge, and the date. Handle the empty state ("No checks yet. Try one!") and the error state.
- `/history/[id]`: the full ResultCard with feedback buttons (`useMutation`, then invalidate `["check", id]`). Read the `id` from the route params.

### 2.10 Server-rendered page `/scams` (≈45 min)
- A **Server Component** (no `"use client"`) that fetches recent anonymised scam alerts from a new **public** Express route, `GET /public/alerts`. That route returns the latest 20 checks labelled `scam`, with **text truncated and phone numbers, UPI IDs and URLs masked**. Write the masking function in Express.
- Use `fetch` with `next: { revalidate: 300 }` so the page re-renders on the server at most every 5 minutes (incremental static regeneration). Learn this concept.
- Add `generateMetadata` / `metadata` (title, description) for SEO.
- View the page source in the browser: the content is in the HTML. Compare it with `/history`, where the content is filled in by JavaScript.

### 2.11 Polish (≈30 min)
- Landing page `/`: a one-line pitch, a "Check a message" call to action, and three "how it works" steps.
- Accessibility: every input has a `<label>`, buttons have visible focus styles, colours have enough contrast, and verdicts don't rely on colour alone (include text too).
- `loading.tsx` and `error.tsx` for the `(app)` group.

## Done when
- [ ] You can do the whole flow in the browser: signup, check a message, see the result, history, detail, feedback, logout
- [ ] Protected pages redirect to login when you're logged out
- [ ] `/scams` shows content in the page source (server-rendered) and masks personal details
- [ ] It works at 375px wide
- [ ] `npm run lint` and `npm run build` pass
- [ ] Phase branch merged

## Interview check
- What is a component, and what's the difference between props and state?
- Why do lists need keys?
- What does `useEffect` do, and what is the dependency array for?
- Server Components vs Client Components: when do you use each?
- SSR vs CSR vs SSG vs ISR, and which did you use where, and why?
- What is hydration?
- Why TanStack Query instead of `useEffect` + `useState` for fetching?
- What is CORS, and why did you need `credentials: "include"`?

---

# Phase 3: Model training (18–27h)

**Goal:** a trained, evaluated scam classifier with a clear write-up of why you chose it. This phase is the core of the "ML" in "AI/ML".

## Learn first
- Supervised classification, train/validation/test splits, overfitting (Google's *Machine Learning Crash Course*: "Classification", "Overfitting", "Datasets")
- Metrics: precision, recall, F1, confusion matrix, ROC/PR curves (scikit-learn user guide, "Model evaluation")
- How transformers work at a high level: tokens, embeddings, attention (Jay Alammar, *The Illustrated Transformer*)
- Hugging Face course (huggingface.co/learn), chapters 1–3: tokenizers, models, fine-tuning
- PyTorch "Learn the Basics" tutorial: tensors, `Dataset`/`DataLoader`, training loop

## Target folder structure
```
training/
├─ notebooks/
│  ├─ 01_explore.ipynb
│  ├─ 02_baseline.ipynb
│  ├─ 03_finetune_distilbert.ipynb   (run on Colab)
│  └─ 04_error_analysis.ipynb
├─ src/
│  ├─ prepare_data.py        raw → processed CSVs + splits
│  └─ text_utils.py          shared cleaning functions
├─ requirements.txt
└─ README.md                 results + decisions
```
Put reusable logic in `src/`. Notebooks are for exploring and presenting.

## Steps

### 3.1 Environment (≈15 min)
- `cd training`, `python -m venv .venv`, activate it (`.venv\Scripts\Activate.ps1`; if PowerShell blocks scripts, run `Set-ExecutionPolicy -Scope CurrentUser RemoteSigned`).
- Install: `pandas numpy scikit-learn matplotlib jupyter mlflow`. Run `pip freeze > requirements.txt`.
- **Don't install PyTorch locally yet.** Fine-tuning runs on Colab.

### 3.2 Collect the data (≈1.5h)
- **UCI SMS Spam Collection** (about 5.5k SMS, ham/spam).
- One or two **Kaggle** phishing/smishing datasets. Read each dataset's licence and description, and note them in `training/README.md`.
- **Your Indian scam set (most important):** about 200 scam messages plus about 200 normal ones. Sources: your own SMS inbox, news articles about scams, the patterns described in RBI/cybercrime awareness posts. Cover these types:
  - KYC / PAN / Aadhaar update links
  - electricity or gas disconnection threats
  - "wrong UPI transfer, please return" and UPI collect requests
  - fake job / work-from-home / "like YouTube videos" task scams
  - courier, customs and "FedEx parcel with drugs" scams
  - lottery, KBC, cashback, refund
  - loan app and credit card limit offers
  - Hinglish variants
- For the normal messages, include ones that **look like scams but are real** (genuine bank OTPs, real delivery updates, real bill reminders). These make the model learn the real differences rather than just the topics.
- ⚠️ **Privacy:** replace real names, numbers and account details with fake ones before saving.

### 3.3 Exploration (`01_explore.ipynb`, ≈1h)
- Load each source and look at 20 random rows from each.
- Check: class balance, message length distribution, duplicates, empty rows, language mix.
- Plot the most frequent words per class. Note what the model might learn as **shortcuts** (e.g. the word "free" or a URL alone).
- Write down 3 observations in markdown cells.

### 3.4 Prepare the data (`src/prepare_data.py`, ≈1h)
- Merge everything into one schema: `text, label (0 = safe, 1 = scam), source`.
- Cleaning: trim whitespace, normalise unicode, **remove exact and near duplicates** (lowercased, whitespace-collapsed). Keep the original casing in `text`, because capital letters and urgency can be useful signals.
- Split **70 / 15 / 15**, **stratified** by label. Set a fixed random seed.
- ⚠️ **Data leakage:** deduplicate *before* splitting, or the same message ends up in both train and test and your scores will be inflated.
- Make sure your Indian examples appear in **all three** splits. Also create a separate `test_india.csv` (only Indian test rows), because that's the score that matters most.
- Save to `data/processed/`. **From now on, don't look at the test set until step 3.9.**

### 3.5 Baseline (`02_baseline.ipynb`, ≈1h)
- `TfidfVectorizer` (try word n-grams 1–2 and character n-grams 3–5) + `LogisticRegression` (with `class_weight="balanced"`), wrapped in a scikit-learn `Pipeline`.
- Evaluate on **validation**: precision, recall, F1, confusion matrix, PR curve.
- Look at the top-weighted words for each class. Does it make sense?
- **MLflow:** run `mlflow ui` locally. Log params (n-gram range, C), metrics, and the confusion matrix image for each run. Try 3–4 configurations and compare them in the UI.
- Save the best pipeline with `joblib` as a fallback model.

### 3.6 Theory checkpoint (≈45 min)
Before fine-tuning, make sure you can explain:
- What a tokenizer does (subword tokens, `input_ids`, `attention_mask`, padding, truncation)
- What DistilBERT is (a smaller, distilled BERT) and what "pre-trained" means
- Fine-tuning: adding a classification head and training all the weights with a **small learning rate** on your labelled data
- Why transformers can beat TF-IDF (context, word order, meaning) and when they don't (small data, cost)

### 3.7 Fine-tune DistilBERT on Colab (`03_finetune_distilbert.ipynb`, ≈2.5h)
- Colab: Runtime → change runtime type → **T4 GPU**. Upload `data/processed/` or load it from Google Drive.
- Load `distilbert-base-uncased` with `AutoTokenizer` and `AutoModelForSequenceClassification(num_labels=2)`. (Optional: also try `distilbert-base-multilingual-cased` for Hinglish and compare.)
- Tokenise with `max_length` around 128. Check what share of messages get truncated.
- **Write the training loop yourself. Don't use `Trainer`:**
  - a PyTorch `Dataset` class, then a `DataLoader` (batch size 16–32, shuffled for training)
  - optimizer `AdamW`, learning rate about `2e-5`, a linear warm-up scheduler
  - for each epoch (2–4): forward pass, then loss, then `backward()`, then `optimizer.step()`, then `scheduler.step()`, then `zero_grad()`
  - after each epoch: evaluate on validation with `model.eval()` and `torch.no_grad()`, and log loss and F1
  - keep the **best checkpoint** by validation F1 (early stopping)
- Optionally log to a remote MLflow or W&B, or save the metrics to CSV and log them into local MLflow afterwards.
- ⚠️ Common errors: tensors on the wrong device (`.to(device)` on the model **and** the batch), forgetting `model.train()` and `model.eval()`, and running out of memory (lower the batch size).

### 3.8 Choose the threshold (≈30 min)
- Get the scam probability for each validation message.
- Plot precision and recall against the threshold.
- **Favour recall**: missing a scam is worse than a false alarm. Choose the threshold where recall is at least 0.95 and precision is still acceptable.
- Define **three bands** for the product: `safe` (below the low threshold), `suspicious` (in between), `scam` (above the high threshold). Write down the numbers.

### 3.9 Final test and error analysis (`04_error_analysis.ipynb`, ≈1h)
- **Now** evaluate both models once on `test.csv` and `test_india.csv`.
- Make a comparison table: precision, recall, F1, inference time per message, model size.
- Read 20 wrong predictions. Group them (e.g. "Hinglish", "very short", "legit bank OTP"). Write down what would fix each group.
- Decide which model to ship (most likely DistilBERT, with TF-IDF as the fallback) and write the reasons in `training/README.md`.

### 3.10 Export (≈15 min)
- `model.save_pretrained()` + `tokenizer.save_pretrained()`, then zip and download.
- Put it in `ai/models/scam-distilbert/` (**git-ignored**; record where to download it from in the README, e.g. Google Drive or a Hugging Face Hub repo).
- Write `ai/models/model_card.md`: data sources, metrics, thresholds, known weaknesses.

## Done when
- [ ] `prepare_data.py` rebuilds the splits reproducibly from raw data
- [ ] MLflow shows at least 4 logged runs
- [ ] The DistilBERT training loop is your own code
- [ ] You have a final comparison table on both test sets, plus written error analysis
- [ ] Thresholds and bands are chosen and documented
- [ ] The model is exported, with a model card

## Interview check
- Why is recall more important than precision here? What does it cost you?
- What is data leakage, and how did you avoid it?
- Why stratify the split?
- Walk through one iteration of your training loop.
- Why use a small learning rate for fine-tuning?
- How did you handle class imbalance?
- Your model scores 99% on UCI but 85% on Indian scams. Why, and what would you do?
- When would you choose TF-IDF + LR over a transformer in production?

---

# Phase 4: Python AI service (27–30h)

**Goal:** serve the model over HTTP from a FastAPI service that only the Express API can call.

## Learn first
- fastapi.tiangolo.com tutorial: *First steps*, *Request body*, *Response model*, *Dependencies*, *Lifespan events*, *Testing*
- Python virtual environments and `requirements.txt`
- The difference between `def` and `async def` endpoints in FastAPI ("Concurrency and async/await" page)

## Target folder structure
```
ai/
├─ app/
│  ├─ main.py             app + lifespan + routers
│  ├─ config.py           settings from env (pydantic-settings)
│  ├─ deps.py             auth dependency (shared secret)
│  ├─ schemas.py          Pydantic request/response models
│  ├─ ml/classifier.py    load + predict
│  ├─ rag/                (Phase 5)
│  └─ agent/              (Phase 6)
├─ models/                git-ignored model files
├─ scripts/               ingestion etc. (Phase 5)
├─ tests/
├─ requirements.txt
└─ Dockerfile
```

## Steps

### 4.1 Setup (≈20 min)
- `cd ai`, create a venv, install `fastapi uvicorn[standard] pydantic-settings torch transformers pytest httpx`.
- ⚠️ Install the **CPU** build of torch to keep it small (use the CPU index URL from pytorch.org's install selector).
- `config.py`: `MODEL_DIR`, `AI_SHARED_SECRET`, `DATABASE_URL`, `ANTHROPIC_API_KEY`, the two thresholds.

### 4.2 Classifier module (≈45 min)
- `ml/classifier.py`: a `ScamClassifier` class that loads the tokenizer and model **once**, sets `model.eval()`, and has a `predict(text) -> (label, score)` method that uses `torch.no_grad()`, a softmax, and **your thresholds from Phase 3** to return `safe` / `suspicious` / `scam`.
- Optional: a `predict_batch` method.

### 4.3 App and endpoints (≈45 min)
- **Lifespan event:** create the classifier at startup and store it on `app.state`. Learn why loading per request would make every request take seconds.
- `GET /health` returns `{ status, model_loaded }`.
- `POST /classify`: Pydantic request `{ text: str }` (with length limits), response `{ label, score, model_version }`.
- **Auth dependency:** require an `X-Internal-Secret` header equal to `AI_SHARED_SECRET`, and return 401 otherwise. Compare with `secrets.compare_digest` (look up why: timing attacks).
- Open `/docs` and try it in the Swagger UI.

### 4.4 Tests (≈30 min)
- pytest + FastAPI `TestClient`:
  - a missing or wrong secret returns 401
  - an obvious scam ("Your SBI KYC expires today, update at bit.ly/xyz") returns `scam`
  - an obvious normal message ("Mom, I'll be home by 8") returns `safe`
  - empty or too-long text returns 422
- Tip: use a fixture so the model loads once per test session.

### 4.5 Dockerfile (≈30 min)
- Base image `python:3.11-slim`. Copy `requirements.txt` first and run `pip install` (so Docker can cache that layer), then copy the code.
- Mount the model folder as a volume locally (don't bake 250MB into every build while developing).
- Add the `ai` service to `docker-compose.yml` (port 8000, `env_file`, depends on `db`).
- Run `docker compose up ai` and call it with curl.

## Done when
- [ ] `/classify` returns sensible results with the correct secret, and 401 without it
- [ ] The model loads once (check the startup log time vs the request time)
- [ ] pytest passes
- [ ] It runs in Docker Compose

## Interview check
- Why is the AI part a separate Python service instead of part of the Node API?
- Why load the model at startup? What would you do if the model were too big for one machine?
- `def` vs `async def` in FastAPI: which is right for CPU-heavy model inference, and why?
- How would you version the model and roll back a bad one?

---

# Phase 5: RAG pipeline (30–37h)

**Goal:** a hand-written, measured RAG pipeline: hybrid search, reranking, grounded answers with citations, and an evaluation that proves each part helps.

## Learn first
- What RAG is and why it's used instead of fine-tuning for knowledge (Anthropic docs, "Retrieval" and "Reduce hallucinations")
- Embeddings and cosine similarity (sentence-transformers docs, "Semantic search")
- pgvector README: vector types, distance operators (`<=>` for cosine), HNSW indexes
- Postgres docs, "Full Text Search": `tsvector`, `to_tsquery`, `ts_rank`
- Reciprocal Rank Fusion (the original Cormack et al. paper is 2 pages)
- Cross-encoders vs bi-encoders (sentence-transformers docs, "Cross-Encoders")
- Anthropic docs: Messages API, system prompts, streaming

## Target folder structure
```
ai/app/rag/
├─ loader.py        PDF/HTML → clean text + metadata
├─ chunker.py       two chunking strategies
├─ embedder.py      sentence-transformers wrapper
├─ store.py         SQL for insert + vector search + keyword search
├─ retriever.py     hybrid (RRF) + rerank
├─ generator.py     prompt building + Claude call
└─ pipeline.py      query → answer with citations
ai/scripts/ingest.py
ai/eval/
├─ questions.jsonl  your test set
└─ run_eval.py
```

## Steps

### 5.1 Collect sources (≈45 min)
- 15–30 documents from official sources, for example: RBI consumer awareness booklets ("BE(A)WARE"), RBI "Raju and the Forty Thieves", CERT-In advisories on phishing/smishing, cybercrime.gov.in safety tips, NPCI UPI safety pages, DoT/Sanchar Saathi guidance (Chakshu reporting), and your bank's fraud-awareness pages.
- Save them to `data/advisories/`. Make a `sources.csv`: `file, title, publisher, url, date`.
- ⚠️ Only use documents that are publicly published, and always link back to the original.

### 5.2 Load and clean (≈45 min)
- Extract text page by page with `pypdf`, **keeping page numbers** for citations.
- Clean: remove repeated headers and footers, page numbers, and hyphenated line breaks, then normalise whitespace.
- Look at the output for 3 documents. PDF extraction is messy, and bad text leads to bad retrieval.

### 5.3 Chunking (≈45 min)
Write two strategies:
- **A: fixed-size**: about 500 tokens with about 50 overlap (count tokens with the embedder's tokenizer, not characters).
- **B: structure-aware**: split on headings and paragraphs, then merge small pieces up to a maximum size.
- Each chunk keeps `doc_title, publisher, url, page, chunk_index, strategy`.
- Print 5 chunks from each strategy and compare them by eye: which ones would you want retrieved?

### 5.4 Database table (≈30 min)
- Owned by the AI service, created with a plain SQL migration file (`ai/migrations/001_chunks.sql`), not Prisma:
  - `id`, `content`, metadata columns, `strategy`
  - `embedding vector(384)` (the size matches `all-MiniLM-L6-v2`)
  - `content_tsv tsvector` **generated** from `content` (`GENERATED ALWAYS AS (to_tsvector('english', content)) STORED`)
  - **HNSW index** on `embedding` with `vector_cosine_ops`
  - **GIN index** on `content_tsv`
- Use `psycopg` (v3) with the `pgvector` Python adapter.

### 5.5 Ingestion script (≈45 min)
- `scripts/ingest.py --strategy A|B`: load, then chunk, then **embed in batches**, then insert.
- **Idempotent:** store a hash of each chunk's content plus its strategy, and skip chunks that already exist. Running it twice must not create duplicates.
- Ingest both strategies, so you can compare them in the evaluation.

### 5.6 Retrieval (≈1h)
- `vector_search(query, k, strategy)`: embed the query, `ORDER BY embedding <=> $1 LIMIT k`.
- `keyword_search(query, k, strategy)`: `websearch_to_tsquery`, order by `ts_rank`.
- `hybrid_search`: run both (k = 20 each) and merge with **Reciprocal Rank Fusion**, which you implement yourself: `score = Σ 1 / (60 + rank)`.
- `rerank`: score the top 20 (query, chunk) pairs with `cross-encoder/ms-marco-MiniLM-L-6-v2` and keep the top 5.
- Try queries: "fake KYC update SMS", "someone sent money by mistake on UPI asking to return", "electricity will be disconnected tonight call this number". Print the results of each method side by side.

### 5.7 Query rewriting (≈20 min)
- A raw scam message is a poor search query. Make a short Claude call (a small, fast model) that turns the message into 1–3 search queries describing the scam type ("UPI collect request refund scam").
- Retrieve with each query and merge the results.

### 5.8 Grounded generation (≈1h)
- `generator.py` builds a prompt with:
  - a **system prompt**: you are a scam-safety assistant; answer **only** from the provided sources; cite as [1], [2]; if the sources don't cover it, say so; never invent helpline numbers or URLs
  - the user message, the classifier verdict and score, and the numbered source chunks (title + publisher + page + content)
  - the output format: *Verdict*, *Why* (red flags in this specific message), *What to do* (steps), *Sources*
- Call Claude with the Anthropic Python SDK. Return the answer plus the list of sources actually cited.
- `POST /explain` with `{ text, label, score }` returns `{ explanation, sources[] }`.
- ⚠️ Check that every [n] in the answer matches a real source. Drop citations that don't.

### 5.9 Evaluation (≈1.5h)
- `eval/questions.jsonl`: **30** rows, each `{ query (a scam message or question), relevant_doc, relevant_page }`. Write them by hand, covering every scam type.
- `run_eval.py` measures **recall@5** (is the relevant document/page in the top 5?) and **MRR** for:
  1. vector only (strategy A)
  2. vector only (strategy B)
  3. keyword only
  4. hybrid (RRF)
  5. hybrid + rerank
  6. hybrid + rerank + query rewriting
- **Faithfulness:** for 10 generated answers, use an LLM-as-judge prompt ("Is every claim supported by the sources? yes/no + which claim isn't"), and check 5 of them by hand to confirm the judge agrees with you.
- Put the results table in `ai/eval/RESULTS.md` and later in the README. **This table is one of the strongest things you can show in an interview.**

## Done when
- [ ] Ingestion is idempotent and both chunking strategies are stored
- [ ] Vector, keyword, hybrid and rerank all work and are your own code
- [ ] `/explain` returns a grounded answer with valid citations
- [ ] You have an eval table with 6 configurations, and you can explain the winner
- [ ] Faithfulness was checked on 10 answers

## Interview check
- Explain RAG end to end. Why not just fine-tune the LLM on the advisories?
- How did you choose chunk size? What happens if chunks are too big or too small?
- What is an embedding? Why cosine similarity?
- What does an HNSW index trade off?
- Why does hybrid search beat vector-only for things like "UPI" or "1930"?
- Bi-encoder vs cross-encoder: why not use the cross-encoder for everything?
- How did you measure retrieval quality and answer faithfulness?
- How do you stop the model making up helpline numbers?

---

# Phase 6: LangGraph agent + streaming (37–41h)

**Goal:** move the analysis into a LangGraph agent with conditional routing, parallel tools, checkpointing and human-in-the-loop, and stream its progress over SSE.

## Learn first
- LangGraph docs (langchain-ai.github.io/langgraph): *Quickstart*, *State*, *Nodes and edges*, *Conditional edges*, *Tool calling*, *Persistence / checkpointers*, *Human-in-the-loop*, *Streaming*
- Agents vs chains vs plain code: when an agent is worth it
- Server-Sent Events: MDN, "Using server-sent events" (the `text/event-stream` format, `event:` and `data:` lines)

## Target folder structure
```
ai/app/agent/
├─ state.py        the typed state
├─ tools.py        url_check, rag_lookup, pattern_lookup
├─ nodes.py        classify, extract_entities, write_report, ...
├─ graph.py        builds + compiles the graph
└─ stream.py       turns graph events into SSE
```

## Steps

### 6.1 State and graph skeleton (≈30 min)
- Install `langgraph` (and `langchain-anthropic` if you want LangGraph's tool-calling helpers).
- `state.py`: a `TypedDict` with: `text`, `label`, `score`, `entities` (urls, phones, upi_ids, amounts), `url_results`, `rag_results`, `pattern_results`, `report`, `sources`.
- Build a graph with two dummy nodes and one edge, compile it, and run it. Print the state after each step.

### 6.2 Nodes (≈1h)
- `classify`: calls your Phase 4 classifier (reuse the module; don't make an HTTP call to yourself).
- `extract_entities`: **regex first** (URLs, Indian mobile numbers, UPI IDs like `name@okhdfc`, ₹ amounts), then an optional small LLM pass for anything the regex misses. Learn why deterministic code goes first: it's cheaper, faster and testable.
- `write_report`: wraps your Phase 5 generator, now fed with the tool results too.
- `short_report`: a quick, cheap response for safe messages (no RAG, maybe no LLM at all).

### 6.3 Tools (≈1h)
- `url_check`: no paid APIs needed. Use heuristics you write yourself: URL shorteners, lookalike domains (e.g. `sbi-kyc-update.xyz` vs `sbi.co.in`, using edit distance against a list of real bank domains), suspicious TLDs, IP-address URLs, `http` without `s`. Optionally add a free reputation API later.
- `rag_lookup`: your Phase 5 `pipeline` (query rewriting, then hybrid, then rerank).
- `pattern_lookup`: match against a small `scam_patterns.json` you write (scam type, typical phrases, advice), using keyword overlap or embeddings.

### 6.4 Wire up the graph (≈45 min)
- `START` → `classify` → **conditional edge**:
  - `safe` with high confidence → `short_report` → `END`
  - otherwise → `extract_entities` → **parallel fan-out** to `url_check`, `rag_lookup`, `pattern_lookup` → join → `write_report` → `END`
- Skip `url_check` when there are no URLs (another conditional).
- Draw the graph (`get_graph().draw_mermaid()`) and save the diagram to `docs/agent-graph.md`.

### 6.5 Checkpointing + human-in-the-loop (≈30 min)
- Add a checkpointer (`MemorySaver` for development; mention `PostgresSaver` as the production option) and run each analysis with a `thread_id` = the check ID.
- Add a `record_feedback(thread_id, is_correct)` function that updates the state of that run. Later this feeds your retraining data.
- Read about `interrupt` (pausing the graph for human approval) and write a note on where it *would* fit (e.g. a human reviewer before publishing an alert on `/scams`).

### 6.6 Streaming endpoint (≈45 min)
- `POST /analyze` with `{ text, check_id }` returns a `StreamingResponse` with `media_type="text/event-stream"`.
- Use LangGraph's `astream` (or `astream_events`) and map the events to your own SSE events:
  - `event: step` with `data: {"node": "classify", "status": "done", "label": "scam", "score": 0.97}`
  - `event: step` with `data: {"node": "url_check", "status": "running"}`
  - `event: token` with `data: {"text": "..."}` (report tokens as Claude streams them)
  - `event: done` with `data: {full final result}`
  - `event: error` with `data: {"message": "..."}`
- Test with `curl -N` and watch the events arrive one by one.
- ⚠️ Stream Claude's output too (`messages.stream` in the SDK), or the report arrives all at once at the end.

### 6.7 Compare (≈15 min)
- Write a short note in `docs/LEARNINGS.md`: what LangGraph gave you compared with the Phase 5 hand-written flow (routing, parallelism, persistence, streaming events, the diagram), and what it cost (a dependency, an abstraction, harder debugging).

## Done when
- [ ] A safe message takes the short path, and a scam message runs the full graph
- [ ] The three tools run in parallel (check the timings in the logs)
- [ ] `curl -N` shows step events, then tokens, then done
- [ ] The graph diagram is saved in `docs/`
- [ ] Feedback can be written back to a run's state

## Interview check
- What is an agent? How is your graph different from a free-roaming "ReAct" agent, and why did you choose it?
- What lives in LangGraph state, and how do nodes update it?
- How do conditional edges and parallel branches work?
- What is checkpointing for? Where would you store checkpoints in production?
- How would you add human approval before an action?
- SSE vs WebSockets: why SSE here?
- How do you stop an agent from looping forever or running up API costs?

---

# Phase 7: Integration (41–45h)

**Goal:** the real product working end to end across Next.js, Express, FastAPI and Postgres, replacing every mock.

## Learn first
- Node `fetch` with streaming response bodies (`response.body` as a ReadableStream)
- Express: writing SSE manually (`res.write`, `res.flushHeaders`, detecting a client disconnect with `req.on("close")`)
- In the browser: reading a streamed `fetch` response (`EventSource` only supports GET, so learn to read a `fetch` stream for POST)

## Steps

### 7.1 Express ↔ AI service client (≈45 min)
- `api/src/services/ai.client.ts`: functions to call `/classify` and `/analyze` with the `X-Internal-Secret` header, plus a **timeout** (`AbortController`, e.g. 60s for analyze).
- Map errors from the AI service to clean `HttpError`s (502 or 503 with a user-friendly message).

### 7.2 Streaming relay (≈1h)
- Change `POST /api/checks` (or add `POST /api/checks/stream`):
  1. validate the input, create the Check with status `pending`
  2. set the SSE headers on the Express response and flush them
  3. call the AI `/analyze` and **pipe each event through** to the browser as it arrives
  4. on the `done` event: update the Check (label, score, explanation, sources, status `done`)
  5. on an error or timeout: set status `failed` and send an `error` event
  6. if the browser disconnects: abort the request to the AI service (don't waste LLM tokens)
- ⚠️ Turn off compression and response buffering for this route, or events arrive in one batch.

### 7.3 Cache (≈30 min)
- Before calling the AI service: normalise the text (trim, collapse whitespace, lowercase), compute its **SHA-256** as `inputHash`, and look for a `done` check with the same hash from the last 24 hours.
- On a cache hit: create the user's own Check by copying that result, and send a single `done` event immediately. Note it in the logs.
- Write down why the cache is per-text and not per-user, and what the privacy implications are.

### 7.4 Frontend streaming (≈1h)
- On the check page: replace the mutation with a function that POSTs, then reads `response.body` with a reader + `TextDecoder`, and **parses the SSE lines yourself** (split on blank lines, read the `event:` and `data:` lines).
- UI:
  - a steps list showing ✓ / spinner per node ("Classifying", "Extracting details", "Checking links", "Searching advisories", "Writing report")
  - the verdict badge appears as soon as `classify` finishes
  - the report text appears token by token
  - sources show up at the end as links
- Afterwards, invalidate `["checks"]`.
- Handle errors in the middle of the stream and let the user retry.

### 7.5 Feedback loop (≈30 min)
- The feedback route also calls the AI service's `record_feedback` (or saves it only in Postgres and exports it later; either is fine, just write down which you chose).
- `training/src/export_feedback.py`: reads Check + Feedback from Postgres and writes `data/processed/feedback.csv` (`text, corrected_label`). If the user said "wrong", flip the label.
- Document the retraining procedure in `training/README.md`: merge the feedback, re-split (the test set stays fixed), retrain, compare in MLflow, and ship only if the metrics on `test_india` improve.

### 7.6 End-to-end testing (≈15 min)
- Run all four services. Sign up and check **5 real scam messages + 5 normal ones**. Leave feedback. Check that the history and `/scams` show the right data.
- Write down anything wrong and fix the important issues.

## Done when
- [ ] No mocks left anywhere
- [ ] Steps and tokens stream live in the browser
- [ ] Closing the tab mid-stream aborts the AI call
- [ ] A repeated message returns instantly from the cache
- [ ] Feedback exports to `feedback.csv`
- [ ] The 10-message end-to-end test passes

## Interview check
- Trace one request from browser to database and back, through all the services.
- How do you relay a stream between services? What breaks it (buffering, proxies, compression)?
- Why have timeouts and abort signals between services?
- What's your caching key, and what are the risks of caching LLM output?
- Explain your data flywheel: how does user feedback improve the model, safely?

---

# Phase 8: Testing, CI/CD, deploy, docs (45–50h)

**Goal:** a live, tested, documented project you can send to a recruiter.

## Learn first
- Docker multi-stage builds (Docker docs, "Multi-stage builds")
- GitHub Actions: *Quickstart*, *Workflow syntax*, *Using services containers* (for Postgres in CI)
- Render, Vercel and Neon/Supabase "deploy" guides
- Cookies across domains: `SameSite=None; Secure`, and why a shared parent domain (or a proxy) is easier

## Steps

### 8.1 Dockerfiles (≈45 min)
- `api/Dockerfile`, **multi-stage**: the build stage installs all dependencies and compiles TS; the runtime stage keeps only production dependencies plus `dist/` + Prisma. Run as a non-root user.
- `web/Dockerfile`: optional (Vercel builds it), but it's good practice. Use Next.js `output: "standalone"`.
- `ai/Dockerfile`: already done. Make sure it uses the CPU torch build and runs as non-root.
- Add a `.dockerignore` to each (`node_modules`, `.venv`, `.next`, data).

### 8.2 Full Docker Compose (≈30 min)
- Services: `db`, `ai`, `api`, `web`. Add `depends_on` with a **healthcheck** on db (`pg_isready`) so the API doesn't start before Postgres is ready.
- Services talk to each other by **service name** (`http://ai:8000`, `postgres://...@db:5432/...`), not localhost. Learn why.
- Test from scratch: `docker compose down -v`, then `docker compose up --build`, then run the migrations and ingestion. Everything should work.

### 8.3 CI with GitHub Actions (≈45 min)
- `.github/workflows/ci.yml`, triggered on PRs and on pushes to main. Jobs:
  - **api**: Node 20, `npm ci`, lint, type-check, Vitest with a **Postgres service container** (`pgvector/pgvector:pg16`), `prisma migrate deploy` before the tests
  - **web**: `npm ci`, lint, `npm run build`
  - **ai**: Python 3.11, install, pytest. ⚠️ The model isn't in git, so make tests that need it skip when it's missing, or use a tiny dummy model in CI. Note your choice.
- Cache npm and pip dependencies to speed up the jobs.
- Add the CI badge to the README.
- Turn on branch protection: CI must pass before merging into main.

### 8.4 Deploy (≈1.5h)
- **Database:** create a Neon or Supabase Postgres, enable `vector`, run the Prisma migrations + `ai/migrations/001_chunks.sql`, and run ingestion against it from your machine.
- **AI service → Render** (web service from the Docker image):
  - Model files: download them at build/start time from Google Drive or a Hugging Face Hub repo (private if you prefer, with a token).
  - ⚠️ **Memory:** DistilBERT + MiniLM + the cross-encoder may not fit the free tier's RAM. If it crashes:
    1. export DistilBERT to **ONNX** and use `onnxruntime` (smaller and faster)
    2. use dynamic **int8 quantisation**
    3. or pay for one small instance just for `ai`
    Write down which you did. That decision is a good interview story.
- **API → Render:** set the env vars, `WEB_ORIGIN` = your Vercel URL, `AI_SERVICE_URL` = the Render AI URL.
- **Web → Vercel:** import the repo with the root directory set to `web/` and `NEXT_PUBLIC_API_URL` = the Render API URL.
- **Cookies in production:** the web and API are on different domains, so the cookie needs `SameSite=None; Secure`. The cleaner option is **Next.js rewrites** (`/api/*` → the Render API) so the browser only ever talks to one domain, and the cookie stays first-party (and `middleware.ts` can see it). Implement the rewrite and explain why it's better.
- Lock CORS to your production domain only. Put all secrets in the platform's env settings, never in git.

### 8.5 Smoke test (≈15 min)
- On the live URL: sign up, check 3 messages, view the history, open `/scams`, leave feedback.
- Note: free-tier services "sleep" and the first request can take 30–60s. Mention it in the README so reviewers aren't confused.

### 8.6 README and docs (≈1h)
The README is what interviewers read first. Include:
- **The problem** (one paragraph, with an Indian scam statistic and its source)
- **Demo**: a GIF of the streaming check + the live link
- **Architecture diagram** (draw it in Excalidraw and export a PNG to `docs/`)
- **Tech stack, and why each piece** (one line each)
- **ML results**: the comparison table from Phase 3
- **RAG results**: the eval table from Phase 5
- **Agent graph** diagram from Phase 6
- **How to run locally** (`docker compose up` + the steps for the model and ingestion)
- **Security notes**: hashed passwords, httpOnly cookies, rate limiting, IDOR checks, internal shared secret, personal details masked on `/scams`
- **Limitations and next steps** (be honest. Interviewers like this)

### 8.7 Demo video (≈30 min)
- 2–3 minutes: the problem → a live check of a real scam message → the streaming steps → the sources → history → a quick tour of the architecture and the eval tables.
- Upload it (unlisted on YouTube is fine) and link it at the top of the README.

## Done when
- [ ] `docker compose up --build` runs the whole stack from a fresh clone
- [ ] CI is green on main, and branch protection is on
- [ ] The live URL works end to end
- [ ] The README has the demo, diagrams, both results tables, and setup steps
- [ ] The demo video is linked
- [ ] `docs/LEARNINGS.md` has notes from every phase

## Interview check
- What does your CI pipeline do, and what would you add for CD?
- Why multi-stage Docker builds? Why run as non-root?
- How did you handle the model's size in deployment?
- How do services find each other in Compose vs in production?
- Explain your cross-domain cookie problem and how you solved it.
- If traffic went up 100×, what breaks first and how would you fix it?

---

## After the 50 hours (backlog, in suggested order)
1. **Redis**: move the cache and rate limits from Postgres/memory to Redis
2. **Screenshot upload**: upload, then **OCR** (Tesseract), then storage in **S3 / Cloudflare R2**, then the same pipeline
3. **Chrome extension** in plain JS: right-click selected text in WhatsApp Web or Gmail and pick "Check with ScamShield"
4. **Job queue** (BullMQ or Celery) for ingestion and retraining
5. **Hindi/Hinglish**: a multilingual model + Hindi advisories
6. **Observability**: LangSmith or OpenTelemetry traces across all services
7. **Learn Next.js API routes / Server Actions** by moving a small feature (e.g. a contact form) into them

## Progress tracker
- [ ] Phase 0: Setup & fundamentals
- [ ] Phase 1: Express API + DB + auth
- [ ] Phase 2: Next.js frontend
- [ ] Phase 3: Model training
- [ ] Phase 4: Python AI service
- [ ] Phase 5: RAG pipeline
- [ ] Phase 6: LangGraph agent + streaming
- [ ] Phase 7: Integration
- [ ] Phase 8: Testing, CI/CD, deploy, docs
