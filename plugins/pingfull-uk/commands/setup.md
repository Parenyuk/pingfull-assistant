---
description: Підготувати поточну папку: сторінка, теки cv/ і letters/, файли data/
---

Застосуй skill `pingfull-rules`.

1. Переконайся, що поточна папка — робоча папка користувача, а не домашня чи системна. Сумніваєшся: спитай.
2. Покажи, що створиш, і дочекайся підтвердження: `cv/`, `letters/`, `data/vacancies.json`, `data/tracker.json`, `data/data.js`, `index.html`, записи в `.gitignore`. Наявні файли не перезаписуй.
3. Початковий вміст: `data/vacancies.json` — `{"updatedAt": null, "vacancies": []}`; `data/tracker.json` — `{"applications": []}`; `data/data.js` — `window.PINGFULL_DATA = {"updatedAt":null,"vacancies":[],"applications":[]};`.
4. `index.html` скопіюй із файлу `assets/index.html` цього плагіна (`${CLAUDE_PLUGIN_ROOT}/assets/index.html`; якщо змінної немає, знайди файл у `~/.claude/plugins`, у теці плагіна `pingfull-uk`).
5. Додай у `.gitignore` рядки `cv/`, `letters/`, `data/` без дублів.
6. Скажи, що далі: покласти CV в `cv/` і виконати `/pingfull-uk:whats-new`.
