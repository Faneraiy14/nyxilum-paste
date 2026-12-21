# Nyxilum Paste

*[English](README.md)*

Сервіс для шеринга текстових сніпетів (як Pastebin), написаний
**повністю на [NyxilumLang](https://github.com/Faneraiy14/NyxilumLang)** —
власній мові програмування з компілятором у байткод і стековою VM.
Жодної зовнішньої бібліотеки, жодного PHP/Node/Python під капотом —
лише `httpServer` і `dbOpen` зі стандартної бібліотеки самої мови.

Частина [Nyxilum](https://github.com/Faneraiy14/portfolio/blob/main/NYXILUM.uk.md) — мого особистого бренду програм.

Флагманський проєкт екосистеми Nyxilum: доводить, що мова тягне
реальний, robust веб-застосунок, а не лише навчальні приклади.

## Що вміє

- `/` — головна сторінка з формою (JS `fetch`, без перезавантаження)
- `POST /new` — створити сніпет із тіла запиту, повертає короткий ID
- `/p/<id>` — переглянути сніпет (HTML, з екрануванням — без stored XSS)
- `/raw/<id>` — сирий текст сніпета (`text/plain`, зручно для `curl`)
- `/health` — `{"ok": true, "pastes": N}`
- Ліміт розміру (200 КБ), захист від порожніх сніпетів (400/413)
- Дані переживають перезапуск процесу — [NyxilumDb](https://github.com/Faneraiy14/NyxilumDb) з WAL

## Запуск

Потрібен зібраний [NyxilumNode](https://github.com/Faneraiy14/NyxilumNode) (`nx`):

```bash
nx main.nx
```

За замовчуванням — порт 8080, дані в `./data`. Налаштовується змінними
середовища:

```bash
PORT=3000 NYXILUM_PASTE_DATA=/var/lib/nyxilum-paste nx main.nx
```

## Чому це стало можливим

`httpServer(port, handler)` до цього проєкту передавав у `handler`
лише `(path, method)` — жодного способу прочитати тіло POST-запиту.
Це означало, що будь-який застосунок складніший за "віддати статичний
текст на GET" був неможливий мовою взагалі. Розширення `httpServer` —
`handler(request)` з мапою `{path, method, body, query, headers}` і
відповіддю `{status?, body?, contentType?}` — зроблено в самому
NyxilumLang саме заради цього проєкту
([коміт 0ca7688](https://github.com/Faneraiy14/NyxilumLang/commit/0ca7688)).

## Архітектура

Один файл (`main.nx`), без фреймворків:

- **Роутинг** — звичайні `if`/`startsWith` по `path`/`method`, ніякого
  диспетчера чи магії
- **Зберігання** — `dbSet(db, "paste:"+id, content)` +
  `dbSet(db, "created:"+id, now())`, окремий ключ на кожне поле
  (NyxilumDb v1 зберігає лише рядки)
- **HTML-екранування** — вручну (`replace` для `&`/`<`/`>`/`"`), бо
  вміст сніпета — недовірений ввід користувача
- **Генерація ID** — 8 символів з `randomInt`, перегенерація при
  колізії (малоймовірно, але перевіряється)

## Ліцензія

MIT — Faneraiy14.
