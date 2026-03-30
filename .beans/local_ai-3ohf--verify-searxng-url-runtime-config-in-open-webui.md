---
# local_ai-3ohf
title: Verify SearXNG URL runtime config in Open WebUI
status: completed
type: task
priority: critical
created_at: 2026-03-29T22:02:36Z
updated_at: 2026-03-29T22:26:47Z
parent: local_ai-ljnk
---

## Context
Open WebUI was sending requests to 127.0.0.1:3005 inside the container instead of searxng:8080 (Docker network DNS). After restart, verify this is fixed.

## Steps
1. Check docker logs for any connection errors: docker logs open-webui --tail 50 2>&1 | grep -E '3005|127.0.0.1|searxng'
2. Verify from inside container: docker exec open-webui curl -s http://searxng:8080/search?q=test\&format=json | python3 -c 'import sys,json; d=json.load(sys.stdin); print(len(d.get("results",[])))'
3. Check runtime config: docker exec open-webui python3 -c '
import sqlite3, json
conn = sqlite3.connect("/app/backend/data/webui.db")
cur = conn.cursor()
cur.execute("SELECT data FROM config")
d = json.loads(cur.fetchone()[0])
print("searxng_query_url:", d["rag"]["web"]["search"]["searxng_query_url"])
conn.close()
'
4. If still wrong, update DB: set searxng_query_url to http://searxng:8080/search?q=<query>
5. Restart open-webui if DB was changed

## Acceptance Criteria
- No 127.0.0.1:3005 errors in logs
- curl from inside container to searxng:8080 returns JSON results

## Summary of Changes

Already fixed - config verified correct:
- searxng_query_url: http://searxng:8080/search?q=<query>
- searxng_language: en
- engine: searxng, enabled: true
- No 127.0.0.1:3005 errors in open-webui logs
- SearXNG connectivity confirmed from open-webui container (42 results returned)
