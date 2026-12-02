---
description: Prepare the current folder: page, cv/ and letters/ folders, data/ files
---

Apply the `pingfull-rules` skill.

1. Make sure the current folder is the user's working folder, not the home or a system folder. If unsure, ask.
2. Show what you will create and wait for confirmation: `cv/`, `letters/`, `data/vacancies.json`, `data/tracker.json`, `data/data.js`, `index.html`, entries in `.gitignore`. Never overwrite existing files.
3. Initial content: `data/vacancies.json` is `{"updatedAt": null, "vacancies": []}`; `data/tracker.json` is `{"applications": []}`; `data/data.js` is `window.PINGFULL_DATA = {"updatedAt":null,"vacancies":[],"applications":[]};`.
4. Copy `index.html` from this plugin's `assets/index.html` (`${CLAUDE_PLUGIN_ROOT}/assets/index.html`; if the variable is missing, find the file under `~/.claude/plugins`, in the `pingfull-en` plugin folder).
5. Add the lines `cv/`, `letters/`, `data/` to `.gitignore` without duplicates.
6. Say what is next: put the CV in `cv/` and run `/pingfull-en:whats-new`.
