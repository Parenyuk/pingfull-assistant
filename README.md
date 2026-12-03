# Pingfull Assistant

Плагін для Claude Code: нові вакансії Pingfull, CV, супровідний лист, аналіз, підготовка до співбесіди й трекер відгуків. CV і листи лишаються на вашому комп'ютері.

Встановлення (українська версія):

```
/plugin marketplace add Parenyuk/pingfull-assistant
/plugin install pingfull-uk@pingfull
```

Далі в робочій папці виконайте `/pingfull-uk:setup`, покладіть CV в `cv/` і виконайте `/pingfull-uk:whats-new`. Відкрийте `index.html` у браузері: кнопки на картках копіюють готові команди.

Інтерактивні екрани (стрічка, урок налаштування, сповіщення, зміна профілю) працюють у claude.ai, Claude Desktop і Claude Code. Скажіть, наприклад: «Відкрий мою стрічку вакансій» або «Допоможи налаштувати Pingfull».

Підключення до claude.ai або Claude Desktop без плагіна: Settings → Connectors → Add custom connector → адреса `https://pingfull.com/mcp`, потім дозвольте доступ на сайті Pingfull. Особисті фільтри (профілі пошуку) за замовчуванням вимкнені: дозвіл «Читати й змінювати профілі пошуку» вмикається на екрані згоди.

Команди: `setup`, `whats-new`, `apply-latest`, `tailor-cv`, `cover-letter`, `fit-analysis`, `interview-prep`, `mark-applied`, `export-tracker`.

---

Claude Code plugin: new Pingfull vacancies, CV, cover letter, fit analysis, interview prep and an application tracker. Your CVs and letters stay on your computer.

Install (English version):

```
/plugin marketplace add Parenyuk/pingfull-assistant
/plugin install pingfull-en@pingfull
```

Then run `/pingfull-en:setup` in your working folder, put your CV in `cv/` and run `/pingfull-en:whats-new`. Open `index.html` in a browser: card buttons copy ready commands.

Interactive screens (feed, setup lesson, alerts, profile change) work in claude.ai, Claude Desktop and Claude Code. Say, for example: "Open my vacancy feed" or "Help me set up Pingfull".

Connect to claude.ai or Claude Desktop without the plugin: Settings → Connectors → Add custom connector → address `https://pingfull.com/mcp`, then allow access on the Pingfull site. Personal filters (search profiles) are off by default: the permission "Read and change search profiles" is a separate line on the consent screen.
