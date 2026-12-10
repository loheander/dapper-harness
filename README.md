# dapper-harness

A reusable harness for running LLM agents in research studies: an agent session loop
over any model API through LiteLLM (Anthropic, OpenAI, vLLM, Ollama, DeepSeek and more), a sandboxed workspace, a base set of
tools, guards that end a session, and verbatim traces and counters.

Status: pre-alpha. No code yet. The first work is a set of ADRs (`docs/adr/`) that
fix the decisions and requirements.

## Goal

One package that two projects can use by adding a dependency and writing YAML:

- a study pipeline in which agents resolve tasks (roles, steps, gates, retries),
- a research-society runner that launches studied pipelines from a frozen design.

Both supply configuration (models, roles, prompts, limits, tools, harness options).
Neither forks the loop.

## Planned scope

- **Session loop**: tool-calling turns, one iteration cap and a repeated-call stop,
  one final answer turn when a guard fires, optional JSON-schema answers.
- **Base tools**: read, search, list, edit, write, bash. The set is configured per role.
- **Plug-in tools**: a user adds a tool with a small Python class and names it in YAML.
- **Workspace**: container-backed working tree, diff against a base tree snapshot,
  stable for CRLF files.
- **Options that change what the model sees** (a status footer, attempt logs) are
  off by default and named in configuration.
- **Telemetry**: verbatim spans with GenAI attribute names, token counters with the
  cached-input split, a stop signal read between model calls.

## Origin

Ported and generalised from earlier harnesses used in agentic-review-codehealth,
agentic-retrospective and the BASDLC RQ1 pipeline. The lessons that shaped the guard
and footer design are recorded in the ADRs once they are written.

## Development

```sh
uv sync
uv run pytest
uvx ruff check .
```

## Layout

```
docs/adr/   decisions (one file per ADR, numbered)
src/        package (not yet created)
tests/      tests (not yet created)
```
