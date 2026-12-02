---
description: Mark a vacancy as applied
argument-hint: <vacancy id>
---

Apply the `pingfull-rules` skill.

Vacancy (id): $ARGUMENTS

1. Find the vacancy by id in `data/vacancies.json`. If it is missing, ask for the id from the page.
2. State what will change: the status "applied" in Pingfull and an entry in `data/tracker.json`. Wait for confirmation.
3. After confirmation, call `set_vacancy_status` on the Pingfull MCP server with the status "applied".
4. Add or update the entry in `data/tracker.json`: `id`, `company`, `title`, `url`, `status: "applied"`, `appliedAt` (today's date).
5. Rewrite `data/data.js` as described in the `pingfull-rules` skill and report that it is done.
