---
description: Move the applications table to Notion or your spreadsheet
---

Apply the `pingfull-rules` skill.

1. Read `data/tracker.json`. If it is empty, say so and stop.
2. Ask where to export and check which of the user's connectors are connected (Notion, spreadsheets). If none fits, say which connector is needed and offer a CSV at `data/tracker.csv`.
3. Show which rows and columns will be written: company, title, status, date, link. Do not send CVs or letters.
4. After confirmation, write through the user's connector. Never delete anything in the target table.
