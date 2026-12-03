---
name: pingfull-chat
description: How to use Pingfull in the chat with its interactive screens. Apply when the user asks what Pingfull can do here, asks to open a feed, lesson, alerts or a profile change, or when a screen is not shown.
---

# Pingfull in the chat

Pingfull shows interactive screens in the chat when the application supports them (claude.ai, Claude Desktop, Claude Code with a host that renders them). Every screen has a text answer for the other cases: say the same thing in words and keep going.

## Screens and the phrases that open them

- Feed of new vacancies (save, hide, mark applied, open a card, group by company, compare 2 to 3): "Open my vacancy feed", "Compare these vacancies". Tools: `show_feed`, `compare_vacancies`.
- Setup lesson (connection, country, role, level, companies, Telegram): "Help me set up Pingfull". Tool: `show_onboarding`.
- Alerts (profiles on or off, create, test message to Telegram, at most 3 a day): "Show my alerts", "Send me a test alert". Tools: `show_alerts`, `send_test_alert`.
- Search profile change with before and after: "Add Czechia to my Frontend profile". Tools: `propose_profile_change`, then `upsert_search_profile` only after a yes.

## What it never does

- Never changes a profile, a status or a setting without showing the change and getting a yes in the conversation.
- Never shows ranking details, source lists or other users' data.
- Never sends the CV anywhere. Telegram sends the alerts; the chat sets things up and works with vacancies. Telegram is linked on the site.
- Personal filters need the permission "Read and change search profiles" (`filters:read`), off by default. If a tool says it is missing, point to the Pingfull assistant page.

## If a screen does not appear

Say so once, answer in text, and offer to try again. Limits apply to screen actions the same as to tool calls: if one says to wait, wait.
