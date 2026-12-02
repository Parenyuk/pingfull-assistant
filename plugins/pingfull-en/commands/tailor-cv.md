---
description: Tailor the CV to a vacancy (Pingfull prompt)
argument-hint: <vacancy id>
---

Apply the `pingfull-rules` skill.

Vacancy (id): $ARGUMENTS

1. Find the vacancy by id in `data/vacancies.json`. If it is missing, ask for the id from the page.
2. Check whether the user already applied; if so, warn them.
3. Read the CV from `cv/`. If there is none, ask the user to add it and stop.
4. Call the Pingfull MCP prompt for tailoring a CV (look for `tailor-cv` among the Pingfull MCP server prompts) with the vacancy id and the CV text. If there is no such prompt, say so.
5. Never invent experience, skills or numbers. If data is missing, ask.
6. Show the result and, after confirmation, write it to `cv/<company>-<id>.md`.
