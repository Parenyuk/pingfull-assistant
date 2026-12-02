---
description: Позначити вакансію як «відгукнувся»
argument-hint: <id вакансії>
---

Застосуй skill `pingfull-rules`.

Вакансія (id): $ARGUMENTS

1. Знайди вакансію за id у `data/vacancies.json`. Не знайшов: попроси id зі сторінки.
2. Скажи, що зміниш: статус «відгукнувся» у Pingfull і запис у `data/tracker.json`. Дочекайся підтвердження.
3. Після підтвердження виклич `set_vacancy_status` на MCP-сервері Pingfull зі статусом «відгукнувся».
4. Додай або онови запис у `data/tracker.json`: `id`, `company`, `title`, `url`, `status: "applied"`, `appliedAt` (сьогоднішня дата).
5. Перезапиши `data/data.js` за правилом skill `pingfull-rules` і скажи, що готово.
