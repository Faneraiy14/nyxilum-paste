# Nyxilum Paste

*[Українською](README.uk.md)*

A text-snippet sharing service (like Pastebin), written **entirely in
[NyxilumLang](https://github.com/Faneraiy14/NyxilumLang)** — a custom
programming language with its own bytecode compiler and stack-based
VM. No external libraries, no PHP/Node/Python underneath — just
`httpServer` and `dbOpen` from the language's own standard library.

Part of [Nyxilum](https://github.com/Faneraiy14/portfolio/blob/main/NYXILUM.md), my personal software brand.

The flagship project of the Nyxilum ecosystem: it proves the language
can carry a real, robust web application, not just teaching examples.

## What it does

- `/` — home page with a form (JS `fetch`, no page reload)
- `POST /new` — creates a snippet from the request body, returns a
  short ID
- `/p/<id>` — view a snippet (HTML, escaped — no stored XSS)
- `/raw/<id>` — raw snippet text (`text/plain`, handy for `curl`)
- `/health` — `{"ok": true, "pastes": N}`
- Size limit (200 KB), protection against empty snippets (400/413)
- Data survives process restarts — [NyxilumDb](https://github.com/Faneraiy14/NyxilumDb) with WAL

## Running it

Requires a built [NyxilumNode](https://github.com/Faneraiy14/NyxilumNode) (`nx`):

```bash
nx main.nx
```

Port 8080 and `./data` by default. Configurable via environment
variables:

```bash
PORT=3000 NYXILUM_PASTE_DATA=/var/lib/nyxilum-paste nx main.nx
```

## What made this possible

Before this project, `httpServer(port, handler)` only passed
`(path, method)` into `handler` — no way to read a POST request body
at all. That meant any app more complex than "serve static text on
GET" was simply impossible in the language. The `httpServer`
extension — `handler(request)` with a `{path, method, body, query,
headers}` map and a `{status?, body?, contentType?}` response — was
built into NyxilumLang itself specifically for this project
([commit 0ca7688](https://github.com/Faneraiy14/NyxilumLang/commit/0ca7688)).

## Architecture

A single file (`main.nx`), no frameworks:

- **Routing** — plain `if`/`startsWith` on `path`/`method`, no
  dispatcher or magic
- **Storage** — `dbSet(db, "paste:"+id, content)` +
  `dbSet(db, "created:"+id, now())`, a separate key per field
  (NyxilumDb v1 only stores strings)
- **HTML escaping** — done by hand (`replace` for `&`/`<`/`>`/`"`),
  since a snippet's content is untrusted user input
- **ID generation** — 8 characters from `randomInt`, regenerated on
  collision (unlikely, but checked for)

## License

MIT — Faneraiy14.
