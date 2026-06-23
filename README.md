# dev-errors

A personal knowledge base for development errors, fixes, and debugging patterns.

## Purpose

This repository collects development errors found during real work and study.

The goal is not just to save error messages. The goal is to understand:

* what failed
* why it failed
* how it was fixed
* how to prevent it next time

Over time, this becomes a personal debugging playbook.

## Structure

```text
dev-errors/
├── django/
├── drf/
├── pytest/
├── python/
├── database/
├── git/
├── docker/
└── linux/
```

## Note Format

Use one note per reusable error pattern.

````markdown
# Short reusable error title

## Category

Django / DRF / Pytest / Python / Database / Git / Docker / Linux

## Symptom

What failed?

```text
Paste the safe error message here.
````

## Context

Where did it happen?

```python
Paste the smallest useful code snippet here.
```

## Root Cause

Why did it happen?

## Fix

What fixed it?

```python
Paste the corrected code here.
```

## Prevention Rule

What rule prevents this next time?

## Layer

View / Service / Repository / Serializer / Model / Test / URL / Config

## Related Concepts

* Concept 1
* Concept 2
* Concept 3

## Tags

#django #drf #pytest

````

## Rules

- One note per reusable error pattern.
- Do not store secrets, tokens, passwords, API keys, or private production data.
- Separate the symptom from the root cause.
- Keep notes short, searchable, and practical.
- Prefer prevention rules over long explanations.
- Store the smallest useful code snippet, not the whole file.
- Document the layer where the error belongs.

## Example Notes

```text
reverse-url-with-path-kwargs.md
api-client-redirect-response-has-no-data.md
api-view-method-missing-self.md
repository-should-hide-model-exceptions.md
database-error-wrapping-with-safe-application-error.md
many-to-many-query-needs-distinct-before-get.md
unexpected-keyword-argument-in-keyword-only-function.md
````

## License

This repository is licensed under Creative Commons Zero v1.0 Universal.

You may copy, modify, distribute, and reuse the contents without permission.
Attribution is appreciated but not required.
