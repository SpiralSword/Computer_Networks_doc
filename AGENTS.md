# Repository Guidelines

## Project Structure & Module Organization

This repository is a Chinese, practice-first computer networking course written in Markdown. `README.md` is the course entry point and curriculum map. Keep learner guidance in `guide/`, numbered hands-on exercises in `labs/week-XX/`, milestone work in `projects/`, reusable learning records in `notes/`, and concise lookup material in `reference/`.

Add a lab using the established pattern `labs/week-06/11-tcp-echo.md`: two-digit week directories and a two-digit, globally ordered lab prefix. Keep relative navigation links at the bottom of sequential labs. Do not place generated captures, credentials, or large binary assets in the repository.

## Development and Validation

There is no build system, package manifest, or automated test suite in this checkout. Author Markdown directly and validate changes before proposing them:

```bash
rg --files -g '*.md'              # list course documents
rg -n '\]\([^)]*\.md' .          # inspect Markdown links
sed -n '1,220p' labs/week-01/02-listening-ports.md
```

Open every changed relative link, verify heading hierarchy, and run the documented lab commands only in a safe local or disposable environment. Preserve expected output as examples, but do not claim a command is universal across operating systems.

## Writing Style & Naming

Use UTF-8 Chinese Markdown, direct second-person instructional prose, and short sections with descriptive `##` headings. Keep commands in fenced `bash` blocks and use backticks for commands, paths, ports, states, and protocol terms. Prefer observable claims: state what the learner should predict, run, see, record, and explain. Name new documents in lowercase kebab-case English with the local numeric prefix, for example `12-tcp-lifecycle.md`.

## Testing and Safety

Each lab should include a goal, prerequisite or permission note, prediction, reproducible commands, evidence to retain, an acceptance checklist, and cleanup steps. Follow `guide/05-safety.md`: bind examples to loopback where practical, avoid scanning or attacking systems you do not control, and never commit private IP inventories, packet captures, tokens, or certificates.

## Commits and Pull Requests

This checkout has no accessible Git history, so no repository-specific commit convention can be inferred. Use concise imperative subjects such as `docs: add TCP lifecycle cleanup check`. Keep a change focused on one lab, guide, template, or reference topic. Pull requests should explain the learner-facing change, list verification performed, identify changed commands or prerequisites, and include screenshots only when rendered formatting is relevant.
