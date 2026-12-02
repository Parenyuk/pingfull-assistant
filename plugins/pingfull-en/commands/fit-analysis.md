---
description: Assess how well a vacancy fits the CV (Pingfull prompt)
argument-hint: <vacancy id>
---

Apply the `pingfull-rules` skill.

Vacancy (id): $ARGUMENTS

1. Find the vacancy by id in `data/vacancies.json` and read the CV from `cv/`.
2. Call the Pingfull MCP prompt for fit analysis (prompt `fit-analysis` on the Pingfull MCP server). If there is no such prompt, say so.
3. Show matches, gaps and what to clarify. Be honest about what the CV lacks. Write nothing to files.
