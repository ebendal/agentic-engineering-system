# Decisions

One file per significant choice, named `NNNN-short-title.md`. Keep it to one
screen: include a line only if leaving it out could lead to a different decision later.
To reverse a decision, add a new one and mark the old one as superseded.

## Where

- Affects one app: `docs/decisions` in that app.
- Affects both apps: this folder.

Each folder has its own numbering, and a number never changes.

## Template

```markdown
# NNNN: Title

Status: proposed | accepted | superseded by NNNN
Date: YYYY-MM-DD

## Context
What makes this choice necessary?

## Decision
What did we choose?

## Consequences
About three points: what gets easier, what gets harder.

Rejected: the alternatives, and why.
```
