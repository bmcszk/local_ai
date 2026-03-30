# Local AI Stack

Privacy-focused AI search stack running on your own hardware.

## Services

| Service | URL | Purpose |
|---------|-----|---------|
| **Open WebUI** | http://localhost:3003 | Chat UI for Ollama |
| **Vane** | http://localhost:3004 | AI answering engine with web search |
| **SearXNG** | http://localhost:3005 | Web search (internal) |

All services connect to Ollama on the host at `host.docker.internal:11434`.

## Quick Start

```bash
docker compose up -d          # start all services
docker compose logs -f        # view logs
docker compose down           # stop all services
```

## Requirements

- Docker & Docker Compose
- Ollama running on host with at least one model (e.g., `glm-4.7-flash:latest`)

## Data

- `open-webui-data/` — SQLite DB, uploads, vectors (NEVER DELETE)
- `vane-data/` — SQLite DB, config
- `searxng/config/` — SearXNG settings

## Troubleshooting

| Symptom | Fix |
|---------|-----|
| Web search returns 403 | Ensure `json` is in `formats:` in searxng/config/settings.yml |
| "Connection refused" | Use `http://searxng:8080` between containers, not localhost |
| Model not found | Ensure Ollama is running on host at port 11434 |

## More Info

- [Open WebUI Docs](https://docs.openwebui.com/)
- [Vane GitHub](https://github.com/ItzCrazyKns/Vane)
- [SearXNG Docs](https://docs.searxng.org/)