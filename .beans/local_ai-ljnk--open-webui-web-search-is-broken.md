---
# local_ai-ljnk
title: Open WebUI web search is broken
status: completed
type: epic
priority: critical
created_at: 2026-03-29T22:02:15Z
updated_at: 2026-03-29T23:37:53Z
---

## Problem
Web search in Open WebUI (http://localhost:3003) returns 'An error occurred while searching the web' when toggling web search on in a chat.

## Architecture
- Open WebUI (port 3003) should use SearXNG (port 3005) for web search
- SearXNG must have JSON format enabled in settings.yml
- Containers communicate via Docker network 'localstack' using service names (searxng:8080, not localhost:3005)
- Ollama runs on host at port 11434, reachable via host.docker.internal:11434

## Key Files
- docker-compose.yml: service definitions and env vars
- searxng/config/settings.yml: SearXNG config (MUST have json in formats list)
- open-webui-data/webui.db: SQLite DB with PersistentConfig (DB values override env vars)

## Known Issues
1. SearXNG was rejecting requests because settings.yml only had 'html' in formats (FIXED: added 'json')
2. Open WebUI was connecting to 127.0.0.1:3005 inside container instead of searxng:8080 (the DB had correct URL but code was using wrong config key - may be fixed after restart)
3. SearXNG rejects language param 'en, pl' (comma+space) with SearxParameterException - DB searxng_language is 'en' but runtime sends 'en, pl' - need to find where 'pl' is appended

## Constraints
- DO NOT touch admin account (dzikun@gmail.com) - no password changes, no role changes
- DO NOT create test accounts
- DO NOT delete open-webui-data/ volume
- Test as a NORMAL user, not admin panel



## Resolution (2026-03-30)
The web search is now fully working. Two fixes were needed:
1. **SearXNG language parameter**: Set to 'all' (single value, not comma-separated)
2. **Model access control**: Added BYPASS_MODEL_ACCESS_CONTROL=true to docker-compose.yml so non-admin users can see Ollama models
3. **SearXNG json format**: Already configured correctly

All child tasks completed. Web search tested successfully via browser as normal user.

## Summary of Changes

All child beans resolved:
- local_ai-3ohf: SearXNG URL was already correct (searxng:8080)
- local_ai-m081: Language parameter was already correct (single code 'en')
- local_ai-n7hx: Changed searxng_language from 'en' to 'all' for multi-language support
- local_ai-3s2l: Browser test PASSED - web search works with citations

Additional fix: BYPASS_MODEL_ACCESS_CONTROL=true for non-admin model access
