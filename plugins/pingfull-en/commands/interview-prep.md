---
description: Prepare for an interview for a vacancy (Pingfull prompt)
argument-hint: <vacancy id>
---

Apply the `pingfull-rules` skill.

Vacancy (id): $ARGUMENTS

1. Find the vacancy by id in `data/vacancies.json` and read the CV from `cv/`.
2. Call the Pingfull MCP prompt for interview preparation (prompt `interview-prep` on the Pingfull MCP server). If there is no such prompt, say so.
3. Show likely questions, weak spots and what to say about the user's experience. Take examples only from the CV and the chat.
4. Write files only if the user asks.
