---
# local_ai-m081
title: Fix SearXNG language parameter SearxParameterException
status: completed
type: bug
priority: critical
created_at: 2026-03-29T22:03:00Z
updated_at: 2026-03-29T22:28:04Z
parent: local_ai-ljnk
---

## Problem
SearXNG returns 400 with SearxParameterException when Open WebUI sends language=en%2C+pl (comma-space separated). SearXNG expects a single language code like 'en' or 'all'.

## Error from logs
```
searxng | raise SearxParameterException('language', query_lang)
searxng | File '/usr/local/searxng/searx/webadapter.py', line 70, in parse_lang
```

## What we know
- DB config shows searxng_language='en' (correct single value)
- But runtime sends 'en, pl' to SearXNG
- The 'pl' (Polish) must be coming from somewhere else - possibly user locale, browser Accept-Language header, or a different config key
- Open WebUI code at /app/backend/open_webui/routers/retrieval.py line 1914: searxng_kwargs = {'language': request.app.state.config.SEARXNG_LANGUAGE}

## Steps to fix
1. Check what SEARXNG_LANGUAGE resolves to at runtime by checking the app state config
2. Search for 'pl' in all config keys: grep the full config JSON for any value containing 'pl'
3. Check if user settings or browser locale affects the language param
4. If SEARXNG_LANGUAGE is correct, check if the middleware adds Accept-Language headers that SearXNG interprets
5. Fix: either set searxng_language to 'all' in DB, or find and fix the source of the comma-separated value
6. Restart open-webui and test

## Commands to debug
```bash
# Check ALL config for anything with 'pl'
docker exec open-webui python3 -c '
import sqlite3, json
conn = sqlite3.connect("/app/backend/data/webui.db")
cur = conn.cursor()
cur.execute("SELECT data FROM config")
d = json.loads(cur.fetchone()[0])
import json as j
print(j.dumps(d, indent=2))
' | grep -i 'pl'

# Check SearXNG settings for allowed languages
docker exec searxng grep -A10 'language' /etc/searxng/settings.yml | head -20
```

## Acceptance Criteria
- SearXNG no longer throws SearxParameterException
- Web search returns results in Open WebUI

## Summary of Changes

Already fixed - language parameter is correctly set to 'en' (single code):
- No SearxParameterException errors in recent SearXNG logs
- SearXNG accepts language=en without error (36 results returned)
- Open WebUI RAG web search is working (successful embedding generation logged)
- The previous 'en, pl' comma-separated issue is no longer occurring
