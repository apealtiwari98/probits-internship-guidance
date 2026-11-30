# Intern Daily Workflow

How you record and share your work during the internship. This applies every
working day, from day 1, whatever your role.

## Your internship repository

On your first day, create a git repository named:

```
probits-internship-their-name
```

Replace `their-name` with your own name, in lowercase with hyphens between
words. For example, Jane Doe creates `probits-internship-jane-doe`.

- Create it under the GitHub account or organisation your mentor tells you.
- Give your mentor access.

This repository is the single place for everything you produce during the
internship.

## What goes in it

- **Practice code**: every exercise and experiment you write, including the
  ones that did not work.
- **Learning notes in the README**: add a dated entry each day describing what
  you learned, in your own words.
- **Research**: links you read, short summaries of them, and questions you
  still have.

Suggested layout:

```
probits-internship-their-name/
├── README.md        learning log, one dated entry per day
├── week_1/          code and notes for week 1
├── week_2/
└── ...
```

A README entry can be as simple as:

```
## 2026-12-01 (Week 1, Monday)
- Learned: how git add / commit / push fit together
- Practised: FizzBuzz, temperature converter
- Research: https://docs.python.org/3/tutorial/ (sections 3 and 4)
- Open questions: when should I use a tuple instead of a list?
```

Never commit passwords, API keys or any other credentials.

## Push every day

- Push your changes before the end of every working day, even when the work is
  unfinished. Unfinished work that is pushed can be reviewed; work that stays on
  your laptop cannot.
- Commit in small steps with messages that say what changed, for example
  `Add word frequency exercise` rather than `update`.

## Daily Slack update

At the end of each day, post an update in the Slack channel your mentor tells
you. Use this template:

```
Daily update – <date>
Done today:
Learned:
Blockers / questions:
Plan for tomorrow:
Repo: <link to today's commits>
```

Keep it short. If you are blocked, say so here and do not wait for the next
day to ask.
