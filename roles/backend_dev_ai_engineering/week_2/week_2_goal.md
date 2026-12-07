# Week 2: The web and your first API

## Goal

Understand what happens when one program talks to another over the web, and
build your first API. Last week your mini-project called someone else's API.
This week you build one of your own. By Friday you should be able to explain
an HTTP request line by line, design a small API, build it with FastAPI,
validate what clients send, and prove it works with tests.

## Outcomes

By the end of the week you can:

- Explain what a client, a server, a port and a connection are, and read a
  raw HTTP request and response.
- Design an API: choose URLs, HTTP methods and status codes, and give a
  reason for each choice.
- Build endpoints with FastAPI and run them with Uvicorn.
- Use Pydantic models to validate input and shape output, and return clear
  errors for bad requests.
- Write tests with pytest, including tests for the failure cases.
- Keep your business logic separate from your HTTP code.

## Schedule at a glance

| Day | Topic | Hands-on |
| --- | --- | --- |
| Monday | How the web works: connections and HTTP | Send requests by hand, write a tiny server with no framework |
| Tuesday | API design, first FastAPI endpoints | Design your API on paper, get it reviewed, build the first two endpoints |
| Wednesday | Request data, validation and errors | Add the endpoints that accept data; make bad input fail clearly |
| Thursday | Testing with pytest, project structure | Test every endpoint; split the code into modules |
| Friday | API documentation, mini-project, vide[?64;1;2;4;6;17;18;21;22co, MCQ | Open a pull request for the mini-project |

Every day: push your work and post your Slack update, as described in the
intern daily workflow.

## Day by day

### Monday: how the web works

Topics:

- Client and server; IP addresses and ports.
- A TCP connection: one program listens, another connects, both send bytes.
- HTTP is text sent over that connection: request line, headers, body.
- Responses: status line, headers, body.
- Tools for looking at requests: `curl -v` and the browser's network tab.

Practice:

- Run `curl -v` against a public website and label every line of the
  output in your README.
- Write a Python server using only the `socket` module that answers any
  request with a valid HTTP response. Open it in your browser.
- Change the status code and the `Content-Type` header and note what the
  browser does differently.
- Guided version, if you are on Linux or WSL2:
  [lesson 01](../request-handling-and-capacity/lesson-01-one-tcp-connection/)
  and [lesson 02](../request-handling-and-capacity/lesson-02-http-by-hand/).

### Tuesday: API design and first endpoints

Topics:

- Resources and URLs: nouns, not verbs.
- HTTP methods and what each one promises: GET, POST, PUT, PATCH, DELETE.
- Status codes: the 2xx, 4xx and 5xx families, and the common ones in each.
- JSON as the format for requests and responses.
- What a web framework does for you, compared with Monday's server.
- FastAPI and Uvicorn: creating an app, path operations, path parameters.

Practice:

- On paper, design the API for the mini-project (below): one row per
  endpoint with method, URL, request body, success status and error
  statuses. Save it as `docs/api.md`.
- Get the design reviewed by your mentor before you write any code.
- Create the project with `uv`, add FastAPI, and build the first two GET
  endpoints. Call them with `curl`.

### Wednesday: request data, validation and errors

Topics:

- Pydantic models: the type hints from week 1 now check data at run time.
- Request bodies, path parameters and query parameters.
- Separate models for what comes in and what goes out.
- What FastAPI does with a bad request before your function runs.
- Choosing between 400, 404, 409 and 422.
- Raising errors, and one error format for the whole API.

Practice:

- Add the endpoints that create and change data.
- Send requests with a missing field, a wrong type and an id that does not
  exist. Each should return the right status and a message that tells the
  client what to fix.
- Add one business rule that can be broken (for example, applying to a
  job that is closed) and return a clear error for it.

### Thursday: testing with pytest, project structure

Topics:

- Why automated tests: change code without fear.
- pytest basics: test functions, `assert`, running one test or all of them.
- Fixtures for setup that tests share.
- Testing an API with FastAPI's test client.
- Testing the failure cases, not only the success case.
- Structure: routers, one module per resource, and business logic in plain
  functions that know nothing about HTTP.

Practice:

- Write at least one success test and one failure test for every endpoint.
- Write tests for your business logic that do not use HTTP at all.
- Split your routes into one file per resource. The tests should still
  pass without being changed.

### Friday: API documentation, wrap-up

Topics:

- The OpenAPI page FastAPI generates at `/docs`, and where it gets its
  information.
- Making it useful: response models, descriptions, examples.

Practice:

- Compare `/docs` with your `docs/api.md` and fix any differences.
- Restart your server and notice your data is gone. Write two sentences in
  your README on why. Week 3 solves this.
- Run `ruff check`, `ruff format --check`, `mypy` and `pytest`, and fix
  what they report.
- Finish the mini-project and open a pull request.
- Record your video and take the MCQ.

## Mini-project

Build the API for an applicant tracking system (ATS): the tool a company
uses to post jobs and follow each candidate through hiring. Keep the data
in memory, in Python lists or dictionaries. There is no database yet.

It has three kinds of data:

| Resource | What it is | Example fields |
| --- | --- | --- |
| Job | An open position | title, description, location, status (open or closed) |
| Candidate | A person who can apply | name, email, skills |
| Application | One candidate applying to one job | job, candidate, stage, date applied |

An application moves through stages: applied, screening, interview, offer,
then hired or rejected.

This project is not thrown away. You will keep building on it for the rest
of the internship: a database in week 3, login in week 4, deployment in
week 5. Design it with care.

You may propose a different idea to your mentor. It needs at least three
kinds of data that relate to each other, and at least one business rule
that can be broken.

It is finished when:

- A client can list, fetch, create, update and delete jobs, and filter the
  list by status.
- A client can create a candidate and submit an application for a job.
- A client can list the applications for a job and move an application to
  its next stage.
- These rules are enforced, each with a clear error when it is broken:
  - a candidate cannot apply to a closed job;
  - a candidate cannot apply to the same job twice;
  - an application cannot skip stages or leave hired or rejected.
- Invalid input never causes a 500 response.
- Every error response has the same JSON shape.
- Every endpoint has at least one success test and one failure test, and
  `pytest` passes.
- Every function has type hints and `mypy` passes.
- `ruff check` and `ruff format --check` report nothing.
- Business logic lives in functions that do not import FastAPI.
- `docs/api.md` matches what the API does.
- It has a README explaining what it does, how to run it and how to run
  the tests.
- It is delivered as a pull request in your internship repository.

## Deliverables

Due Friday:

- Mini-project pull request in your internship repository.
- Video of the things you learned this week: explain them in your own
  words, walk through one request from client to response, and demo the
  mini-project. Send it to your mentor.
- MCQ covering the week's topics.

