# Week 3: Databases, and search by meaning

## Goal

Last Friday you restarted your server and every job, candidate and
application disappeared. This week your data survives. You will store the
applicant tracking system (ATS) in PostgreSQL, design its tables so the
database itself refuses bad data, and change those tables safely as the
project grows.

On Thursday you take your first step into AI engineering: you turn text
into numbers that capture its meaning, and use them to find the candidates
whose profiles best match a job. By Friday you should be able to write SQL
by hand, explain every table and constraint in your schema, use SQLAlchemy
from FastAPI, change the schema with a migration, and explain what an
embedding is and what it cannot tell you.

## Outcomes

By the end of the week you can:

- Explain why applications keep their data in a database and not in memory
  or in files.
- Write SQL by hand: create tables, insert, select, filter, sort, join,
  group, update and delete.
- Design a schema with primary keys, foreign keys, `NOT NULL`, `UNIQUE` and
  `CHECK` constraints, and explain what each one protects.
- Use SQLAlchemy 2.0 with typed models, and give each request its own
  database session in FastAPI.
- Explain what a transaction is and when an operation must be one.
- Create and apply schema changes with Alembic migrations.
- Explain what an embedding is, compare two texts by the similarity of their
  embeddings, and store and search embeddings in PostgreSQL with pgvector.
- Test your API against a real database, and spot and fix an N+1 query.

## Schedule at a glance

| Day | Topic | Hands-on |
| --- | --- | --- |
| Monday | Why databases, PostgreSQL, SQL by hand | Run PostgreSQL in Docker, write queries in `psql` |
| Tuesday | Schema design: keys, constraints, indexes | Write the ATS schema by hand, get it reviewed, try to break it |
| Wednesday | SQLAlchemy, migrations, transactions | Move the ATS from memory to PostgreSQL |
| Thursday | AI: embeddings and search by meaning | Add a "best-matching candidates for this job" endpoint |
| Friday | Testing with a real database, N+1 queries, wrap-up | Open a pull request for the mini-project |

Every day: push your work and post your Slack update, as described in the
[intern daily workflow](../../../intern_daily_workflow.md).

## Day by day

### Monday: why databases, SQL by hand

Topics:

- Why memory is not enough: restarts, several server processes, more data
  than fits in memory, several clients changing the same data at once.
- What a relational database is: tables, rows, columns, and types.
- PostgreSQL, and running it in Docker so everyone has the same setup.
  You only need two Docker commands this week, `docker run` and
  `docker exec`. Week 5 covers Docker properly.
- SQL: `CREATE TABLE`, `INSERT`, `SELECT`, `WHERE`, `ORDER BY`, `LIMIT`,
  `UPDATE`, `DELETE`.
- Combining tables with `JOIN`, and summarising with `GROUP BY` and
  `COUNT`.

Practice:

- Install Docker Desktop (or Docker Engine on Linux), then start
  PostgreSQL. This image already includes the pgvector extension you will
  use on Thursday:

  ```bash
  docker run --name ats-db -e POSTGRES_PASSWORD=postgres -e POSTGRES_DB=ats -p 5432:5432 -d pgvector/pgvector:pg17
  ```

- Open a SQL prompt inside the container:

  ```bash
  docker exec -it ats-db psql -U postgres -d ats
  ```

- In `psql`, create a `jobs` table, insert five jobs, and write queries that
  answer: which jobs are open, which is the newest, and how many jobs are
  there in each location. Save every query in `week_3/queries.sql`.
- Add a `candidates` table and an `applications` table, and write a `JOIN`
  that lists each application with the job title and the candidate's name.
- Run `docker restart ats-db`, connect again, and check your rows are still
  there. Write two sentences in your README on why, and how that differs
  from last Friday.

### Tuesday: schema design

Topics:

- Primary keys, and why every table has one.
- Foreign keys: an application points to one job and one candidate.
- Relationships: one-to-many (a job has many applications) and
  many-to-many (candidates and jobs, linked through applications).
- Constraints as rules the database enforces for you: `NOT NULL`,
  `UNIQUE`, `CHECK`, and what `ON DELETE` does when a referenced row is
  deleted.
- Which of last week's business rules the database can enforce (one
  application per candidate per job) and which must stay in Python
  (an application cannot skip stages).
- Normalisation at a basic level: store each fact once.
- Indexes: what they speed up, what they cost, and reading `EXPLAIN`.

Practice:

- Write the full ATS schema by hand in `week_3/schema.sql`: tables,
  columns, types, keys and constraints. Add a comment above each
  constraint saying which rule it enforces.
- Get the schema reviewed by your mentor before you write any Python
  against it.
- Try to break every constraint with an `INSERT` or `UPDATE` that should
  fail, and keep the error messages in your notes.
- Run `EXPLAIN` on "all applications for job 3" before and after adding an
  index on `applications.job_id`, and write down what changed.

### Wednesday: SQLAlchemy, migrations, transactions

Topics:

- What an ORM (object-relational mapper) does for you, and what it hides.
- SQLAlchemy 2.0: the engine, sessions, typed models with `Mapped[...]`
  and `mapped_column`, relationships, and queries with `select()`.
- One session per request, provided through a FastAPI dependency
  (`Depends`).
- Transactions: commit and rollback. Why "submit an application" must
  either fully happen or not happen at all.
- Turning a database error into a clear API error. For example, a `UNIQUE`
  violation on a second application becomes a 409, not a 500.
- Reading the database address from a `DATABASE_URL` environment variable
  with `pydantic-settings`, instead of writing it in the code.
- Alembic migrations: why you never edit tables by hand once code depends
  on them; `alembic init`, `alembic revision --autogenerate`,
  `alembic upgrade head`, `alembic downgrade -1`. Always read a generated
  migration before you apply it.

Practice:

- Add `sqlalchemy`, `psycopg[binary]`, `alembic` and `pydantic-settings`
  to the project with `uv add`.
- Write the SQLAlchemy models to match Tuesday's reviewed schema, and
  create the first migration from them. Compare the generated migration
  with `schema.sql`.
- Replace the in-memory lists from week 2 with the database. Your business
  logic functions now take a session as an argument and still do not
  import FastAPI.
- Restart the server and confirm the data is still there.
- Add a column (for example `salary_range` on jobs) with a second
  migration. Apply it, roll it back, and apply it again.

### Thursday: AI, embeddings and search by meaning

Topics:

- The problem: a recruiter has fifty candidates and wants the ones whose
  profile is closest to the job. Keyword search misses "Python developer"
  when the job says "backend engineer".
- What an embedding is: a model turns a text into a fixed-length list of
  numbers, and texts with similar meaning get lists that are close
  together.
- Measuring closeness with cosine similarity.
- Generating embeddings locally with `sentence-transformers` and the
  `all-MiniLM-L6-v2` model. Each embedding has 384 numbers. The library
  downloads the model the first time you use it, and installs PyTorch,
  so the first install and run take a while. No API key is needed, and it
  costs nothing.
- pgvector: storing embeddings in PostgreSQL. Turn the extension on with
  `CREATE EXTENSION vector`, use a `vector(384)` column, and order rows
  by cosine distance with the `<=>` operator. The `pgvector` Python
  package provides the matching SQLAlchemy column type.
- When to compute embeddings: when a candidate or job is created or
  changed, not on every search.
- Limits: similar is not the same as suitable. Embeddings can reflect bias
  in the text they were trained on. A ranking is a suggestion for a
  person to check, never a decision.

Practice:

- In a short script, embed ten sentences of your choice and print the
  similarity of every pair. Note which results surprised you.
- Add `sentence-transformers` and `pgvector` with `uv add`.
- Write a migration that enables the `vector` extension and adds an
  embedding column to jobs and to candidates. The dimension must match the
  model: 384.
- Put the embedding code behind one function, for example
  `embed(text: str) -> list[float]`, so the rest of the code does not
  depend on the library and tests can replace it.
- Compute and store embeddings when jobs and candidates are created or
  updated.
- Add `GET /jobs/{job_id}/matches?limit=5`, which returns candidates
  ordered from most to least similar, each with its similarity score.
- Write in your README three results that looked wrong to you, and why
  you think the model ranked them that way.

### Friday: testing with a real database, wrap-up

Topics:

- Testing against PostgreSQL, not a different database: tests should
  behave like production, and pgvector only exists in PostgreSQL.
- A separate test database, created by the same migrations.
- Keeping tests independent: each test runs in a transaction that is
  rolled back at the end.
- Replacing slow parts in tests: a fake `embed` function that returns
  fixed vectors, so tests do not load the model.
- The N+1 problem: listing 50 applications sends 1 query for the list and
  50 more for their jobs. Turn on SQLAlchemy's `echo=True` to count the
  queries, then fix it with `selectinload` or a join.

Practice:

- Create a second database, `ats_test`, in the same container, and point
  your tests at it with an environment variable.
- Write a pytest fixture that gives each test a session and rolls it back
  afterwards. Your week 2 tests should pass against the database with only
  the setup changed.
- Add tests that prove the database rejects a duplicate application, and
  that the matching endpoint returns candidates in the right order with a
  fake `embed`.
- Find one N+1 query in your API, fix it, and write the query count before
  and after in your README.
- Run `ruff check`, `ruff format --check`, `mypy` and `pytest`, and fix
  what they report.
- Finish the mini-project and open a pull request.
- Record your video and take the MCQ.

## Mini-project

Move the ATS from week 2 into PostgreSQL and add candidate matching. Keep
the same API: a client should not be able to tell anything changed, except
that the data survives restarts and there is a new endpoint.

It is finished when:

- All data lives in PostgreSQL and survives a server restart.
- The schema is created only by Alembic migrations, and
  `alembic upgrade head` on an empty database builds it completely.
- The database enforces, with constraints:
  - every application points to a job and a candidate that exist;
  - a candidate cannot apply to the same job twice;
  - an application's stage is one of the allowed values.
- The rules from week 2 still hold, each with the same clear error as
  before, including when the database is the one that rejects the data.
- Submitting an application and moving it to a new stage each happen in a
  single transaction.
- `GET /jobs/{job_id}/matches` returns candidates ordered by similarity to
  the job, with a score, and returns 404 for a job that does not exist.
- Embeddings are computed when jobs and candidates are created or updated,
  never during a search.
- Listing a job's applications sends a fixed number of queries, whatever
  the number of applications.
- The database address comes from an environment variable, never from the
  code.
- Tests run against a PostgreSQL test database, use a fake `embed`, and
  `pytest` passes.
- Every function has type hints and `mypy` passes.
- `ruff check` and `ruff format --check` report nothing.
- Business logic lives in functions that do not import FastAPI.
- `docs/api.md` describes the new endpoint.
- The README explains how to start the database, run the migrations, start
  the API and run the tests.
- It is delivered as a pull request in your internship repository.

## Deliverables

Due Friday:

- Mini-project pull request in your internship repository.
- Video of the things you learned this week: explain them in your own
  words, walk through your schema table by table, explain what an
  embedding is, and demo the matching endpoint. Send it to your mentor.
- MCQ covering the week's topics.
