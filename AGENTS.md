# Local AI Stack

Docker Compose: Open WebUI (`:3003`) + Vane (`:3004`) + SearXNG (`:3005`).

## Docs

- [Open WebUI](https://docs.openwebui.com/) · [env vars](https://docs.openwebui.com/reference/env-configuration/) · [SearXNG setup](https://docs.openwebui.com/features/chat-conversations/web-search/providers/searxng/)
- [Vane](https://github.com/ItzCrazyKns/Vane) · [API](https://github.com/ItzCrazyKns/Vane/tree/master/docs/API)
- [SearXNG](https://docs.searxng.org/) · [settings.yml](https://docs.searxng.org/admin/settings.html) · [Docker install](https://docs.searxng.org/admin/installation-docker.html)

## Architecture

```
Ollama (host:11434) ──► Open WebUI (:3003) ──► SearXNG (:3005)
                         Vane (:3004)      ──► SearXNG (:3005)
```

- Network: `localstack` bridge (inter-container DNS via service names)
- Host access: `host.docker.internal` (via `extra_hosts`)
- All env vars UPPERCASE. PersistentConfig in DB overrides env vars after first launch.

## Commands

```bash
docker compose up -d                                      # start
docker compose down                                       # stop
docker compose up -d --force-recreate <service>           # recreate one
docker compose config --quiet                             # validate
docker logs <container> --tail 50                         # logs
docker exec <container> <command>                         # exec
```

## Layout

```
local_ai/
├── docker-compose.yml
├── AGENTS.md
├── open-webui-data/       # SQLite DB, uploads, vectors (NEVER DELETE)
├── vane-data/             # SQLite DB, config
└── searxng/
    ├── config/            # settings.yml (must have json in formats), limiter.toml
    └── data/              # cache
```

## Config

| Service | Image | Port | Key env vars |
|---------|-------|------|-------------|
| open-webui | `ghcr.io/open-webui/open-webui:main` | 3003→8080 | `OLLAMA_BASE_URL`, `ENABLE_RAG_WEB_SEARCH`, `RAG_WEB_SEARCH_ENGINE=searxng`, `SEARXNG_QUERY_URL=http://searxng:8080/search?q=<query>` |
| vane | `itzcrazykns1337/vane:latest` | 3004→3000 | `SEARXNG_API_URL=http://searxng:8080` |
| searxng | `searxng/searxng:latest` | 3005→8080 | `SEARXNG_BASE_URL=http://localhost:3005/` |

### Inter-container URLs (Docker network DNS)

- SearXNG → `http://searxng:8080` (NOT `localhost:3005`)
- Ollama → `http://host.docker.internal:11434` (NOT `localhost:11434`)

## DB Operations

No `sqlite3` in container — use Python. Auth in `auth` table (bcrypt), users in `user` table.

```bash
# Query config
docker exec open-webui python3 -c "
import sqlite3, json
conn = sqlite3.connect('/app/backend/data/webui.db')
cur = conn.cursor()
cur.execute('SELECT data FROM config')
d = json.loads(cur.fetchone()[0])
print(d['rag']['web']['search'])
conn.close()
"

# Query users
docker exec open-webui python3 -c "
import sqlite3
conn = sqlite3.connect('/app/backend/data/webui.db')
cur = conn.cursor()
cur.execute('SELECT id, email, name, role FROM user')
for r in cur.fetchall(): print(r)
conn.close()
"
```

## Troubleshooting

| Symptom | Cause | Fix |
|---------|-------|-----|
| Web search 403 | SearXNG missing `json` format | Add `- json` to `formats:` in `searxng/config/settings.yml` |
| Web search connection refused | Wrong SearXNG URL | DB `searxng_query_url` must be `http://searxng:8080/search?q=<query>` |
| SearxParameterException | Invalid language param | `searxng_language` must be single code (`en`, `all`) not comma-separated |
| Ollama not reachable | Wrong port / missing extra_hosts | Use `host.docker.internal:11434` |
| Config ignored after restart | PersistentConfig in DB | Update via Admin UI, or `ENABLE_PERSISTENT_CONFIG=false` |

## Rules

1. **NEVER delete** `open-webui-data/` — all accounts, chats, models live there
2. **NEVER touch admin account** — no password changes, no test accounts, no role changes
3. **Test as normal user** — not admin panel
4. **SearXNG needs `json` format** — without it all API calls return 403
5. **Use Docker DNS** — `searxng:8080` between containers, `host.docker.internal` for host
