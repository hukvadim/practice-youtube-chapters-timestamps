# AGENTS.md — Таймкоди й описи 10 відео

Завдання DevGuide: https://devguide.com.ua/practice/youtube-chapters-timestamps · starter v1.1.0 · категорія: video

1. Спільні правила DevGuide (робота, перевірка, паспорт рішення, прев'ю, здача) — прочитай на початку,
   перед перевіркою і перед здачею:
   https://raw.githubusercontent.com/hukvadim/devguide-practice-standard/main/v1/AGENTS.md
   Якщо адреса недоступна: веди PROGRESS.md, наприкінці створи devguide/solution.json і
   devguide/media/preview.webp (справжній скриншот), не записуй секретів і приватних даних.
2. Вимоги цього завдання — README.md.
3. Перевірки для `checks` у devguide/solution.json (id → що перевірити):

- `catalog-complete` — result.csv містить рівно 10 унікальних ID, усі потрібні поля заповнені.
- `titles-descriptions` — Унікальні назви до 70 символів і описи 300–500 символів.
- `chapters-valid` — 6–10 розділів на ролик, 00:00, порядок, межі тривалості, мінімум 10 секунд, назви до 5 слів.
- `video-seek` — Щонайменше 3 ролики × 3 моменти реально звірено з кадрами.
- `facts-tags` — Усі факти підтверджено; 8–12 тематичних тегів без дублів на ролик.
- `showcase` — Локальна showcase.html відтворює відео, клікабельні таймкоди, правильні метадані на вузькому й широкому екрані.

Паспорт: `task.slug` = `youtube-chapters-timestamps`, `task.version` = `1.1.0`.
