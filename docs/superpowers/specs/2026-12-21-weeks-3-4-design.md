# Weeks 3 and 4 for Backend Dev / AI Engineering: design

## Intent

Write the week 3 and week 4 guides for the Backend Dev / AI Engineering
interns. They continue the applicant tracking system (ATS) from week 2,
which already tells interns "a database in week 3, login in week 4,
deployment in week 5". They also start the AI engineering part of the role
now, instead of waiting until after deployment.

## Goals

- Same format as weeks 1 and 2: goal, outcomes, schedule table, day by day
  (topics and practice), mini-project with a "finished when" list, Friday
  deliverables (pull request, video, MCQ).
- Week 3 picks up where week 2 ends: interns restart the server, the data is
  gone, and "week 3 solves this".
- Each week has one AI day, and it builds on that week's backend topic.

## Non-goals

- Deployment, Docker beyond running Postgres, CI: week 5.
- Agents, tool use, RAG pipelines, fine-tuning: later weeks.

## Anti-goals

- An AI day that feels bolted on and uses nothing from the rest of the week.
- Tests that call a paid API or need network access.
- Any API key committed to a repository.

## Approaches considered

1. **Pure backend in weeks 3–4, AI after deployment.** Keeps week 2's promise
   and leaves room in each week, but interns of an AI role touch no AI for
   five weeks. Not chosen.
2. **One AI day per week, tied to the week's topic (chosen).** Week 3:
   embeddings stored in Postgres with pgvector. Week 4: an LLM feature behind
   login, and prompt injection as a security topic. The backend order stays
   as promised.
3. **A separate AI week inserted between them.** Breaks the order week 2
   announced and separates AI from the backend it runs on. Not chosen.

## Decided

- The AI thread starts now (approach 2).
- LLM: Claude through Anthropic's official Python SDK (`anthropic`), using a
  key the mentor gives each intern. It is read from the `ANTHROPIC_API_KEY`
  environment variable and is never committed.

## Week 3: Databases, plus search by meaning

| Day | Topic |
| --- | --- |
| Mon | Why databases; PostgreSQL in Docker (one `docker run`); SQL by hand |
| Tue | Schema design for the ATS: keys, foreign keys, constraints, indexes |
| Wed | SQLAlchemy 2.0 (typed models, sessions), Alembic migrations, transactions, wiring into FastAPI |
| Thu | AI: embeddings, similarity, pgvector; "best-matching candidates for a job" endpoint |
| Fri | Testing against a real database, N+1 queries, wrap-up |

Mini-project: the ATS saves its data in Postgres. The week 2 rules are also
enforced by the database where possible (unique candidate-and-job pair,
foreign keys). Schema changes go through migrations. A matching endpoint
returns candidates ranked by similarity to a job.

## Week 4: Login and security, plus an LLM feature

| Day | Topic |
| --- | --- |
| Mon | Authentication vs authorization, password hashing, users table |
| Tue | Login, JWT access tokens, FastAPI security dependencies |
| Wed | Roles (recruiter, candidate) and ownership rules |
| Thu | AI: calling Claude from the backend; structured output validated with Pydantic; recruiter-only "screen this application" endpoint |
| Fri | Security: prompt injection, secrets in environment variables, SQL injection, CORS; testing auth and a fake LLM; wrap-up |

Mini-project: users sign up and log in; recruiters manage jobs and
applications; candidates see only their own applications; the screening
endpoint returns a fit summary in a fixed JSON shape, is recruiter-only, and
is tested with a fake LLM.

## Also in scope

- File names follow week 2: `week_3/week_3_goal.md`, `week_4/week_4_goal.md`.
- README links to weeks 2, 3 and 4.

## Calls made by the writer (check these)

- Postgres runs in Docker using the `pgvector/pgvector` image, so pgvector is
  already installed.
- Embeddings use a free local model (`sentence-transformers`): no key and no
  cost, and it works offline.
- Claude model in examples: `claude-opus-5-5`. A mentor who wants to lower
  cost can switch to `claude-haiku-5-5`, and the week says so.
- Password hashing with `pwdlib` (argon2); JWT with `PyJWT`.

## Left to the writer

Exact wording, practice exercises, and the MCQ topic list.
