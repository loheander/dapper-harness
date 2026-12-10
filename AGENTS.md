# Agent notes for dapper-harness

## Response style

Be concise. Prefer short sentences and plain words.

## What this repo is

A reusable agent harness (see README.md). It is a library: consumers add an import
and YAML configuration. Do not add study-specific or task-specific code here.

## Decisions

Decisions are ADRs in `docs/adr/`, named `NNNN-short-title.md`, with Status, Date,
Context, Decision and Consequences. Read the Accepted ADRs before changing behaviour
they cover. Change a decision with a new ADR that amends or supersedes the old one.

## Rules

- Public surface: the Python package API and the YAML schemas. Version both.
- A new tool is an extension: a Python class registered by name, named in YAML.
  Do not special-case tools in the loop.
- Anything that changes what the model sees is an option, off by default, and traced.
- Guard stops are results, not errors. Record the stop reason.
- Keep project-specific names, paths and credentials out of the repo.
- Tests use fakes for the model endpoint and the container; no network in unit tests.

## Checks

```sh
uv run pytest
uvx ruff check .
```

## Git

Work on a branch and merge to main. Commit messages say why, not only what.
