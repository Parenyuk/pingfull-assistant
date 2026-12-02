---
description: Write a cover letter for a vacancy (Pingfull prompt)
argument-hint: <vacancy id>
---

Apply the `pingfull-rules` skill.

Vacancy (id): $ARGUMENTS

1. Find the vacancy by id in `data/vacancies.json` and check whether the user already applied.
2. Read the CV from `cv/`. If there is none, ask the user to add it and stop.
3. Call the Pingfull MCP prompt for a cover letter (prompt `cover-letter` on the Pingfull MCP server) with the vacancy id and the CV text. If there is no such prompt, say so.
4. The letter relies only on the CV and on what the user wrote in chat. Do not invent experience.
5. Show the letter and, after confirmation, write it to `letters/<company>-<id>.md`.
