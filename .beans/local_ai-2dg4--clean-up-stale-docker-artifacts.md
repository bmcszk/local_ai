---
# local_ai-2dg4
title: Clean up stale docker artifacts
status: completed
type: task
priority: low
created_at: 2026-03-29T22:04:05Z
updated_at: 2026-03-29T23:39:39Z
---

## What to clean
1. Old docker volumes: 'open-webui' and 'vane-data' (data already migrated to ./open-webui-data/ and ./vane-data/ bind mounts)
   - docker volume rm open-webui vane-data
2. test-results/ directory in project root
   - rm -rf test-results/
3. Old SearXNG config at ~/.config/searxng/ (now in ./searxng/config/)
   - Only after confirming new config works

## Verification
- docker volume ls should NOT show open-webui or vane-data
- ls shows only: docker-compose.yml AGENTS.md open-webui-data/ vane-data/ searxng/

## Summary of Changes

Cleaned up:
1. Removed stale docker volumes: 'open-webui' and 'vane-data'
2. Removed test-results/ directory from project root
3. Kept ~/.config/searxng/ as it's actively used by the searxng container

Project root now clean: AGENTS.md, docker-compose.yml, open-webui-data/, searxng/, vane-data/
