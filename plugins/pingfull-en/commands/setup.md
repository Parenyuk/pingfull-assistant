---
description: Prepare the current folder and start the setup lesson in the chat
---

Apply the `pingfull-rules` skill.

1. Offer the setup lesson first: call the tool `show_onboarding` (Pingfull MCP). If the chat shows the screen, tell the user to follow the steps there. If there is no screen, walk the user through the steps from the tool's answer in order, one at a time: explain, ask, check with `get_onboarding`, then `finish_onboarding_step`. If the tool says the permission to read search profiles is missing, send the user to the Pingfull assistant page to allow it. Never create or change a search profile without showing the change and getting a yes.
2. Make sure the current folder is the user's working folder, not the home or a system folder. If unsure, ask.
3. Show what you will create and wait for confirmation: `cv/`, `letters/`, `data/vacancies.json`, `data/tracker.json`, `data/data.js`, `index.html`, entries in `.gitignore`. Never overwrite existing files.
4. Initial content: `data/vacancies.json` is `{"updatedAt": null, "vacancies": []}`; `data/tracker.json` is `{"applications": []}`; `data/data.js` is `window.PINGFULL_DATA = {"updatedAt":null,"vacancies":[],"applications":[]};`.
5. Copy `index.html` from this plugin's `assets/index.html` (`${CLAUDE_PLUGIN_ROOT}/assets/index.html`; if the variable is missing, find the file under `~/.claude/plugins`, in the `pingfull-en` plugin folder).
6. Add the lines `cv/`, `letters/`, `data/` to `.gitignore` without duplicates.
7. Say what is next: put the CV in `cv/` and run `/pingfull-en:whats-new`. To see new vacancies on a screen, ask: "Open my vacancy feed".
