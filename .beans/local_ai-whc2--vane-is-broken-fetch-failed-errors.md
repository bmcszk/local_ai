---
# local_ai-whc2
title: Vane is broken - fetch failed errors
status: completed
type: epic
priority: normal
created_at: 2026-03-29T22:03:38Z
updated_at: 2026-03-29T22:33:21Z
---

## Problem
Vane (http://localhost:3004) logs show repeated errors:
- 'An error occurred in discover route: TypeError: fetch failed'
- 'An error occurred while getting home widgets TypeError: fetch failed'
- Weather API fails with ECONNRESET to api.open-meteo.com:443

## Architecture
- Vane is an AI answering engine (like Perplexity) by ItzCrazyKns
- Uses SearXNG for web search (SEARXNG_API_URL=http://searxng:8080)
- Has bundled SearXNG in the 'latest' image, but we use external SearXNG via slim-like env var
- Runs on port 3004 internally (container port 3000)
- Config stored in ./vane-data/ (SQLite db.sqlite + config.json)

## Known Issues
1. Discover route fails - fetch to external APIs times out
2. Weather widgets fail - api.open-meteo.com:443 connection reset
3. Basic search may still work since SearXNG connectivity is confirmed: docker exec vane curl -s http://searxng:8080/search?q=test&format=json returns results

## Steps to Debug
1. Check Vane config: cat ./vane-data/config.json
2. Check if Vane can reach internet: docker exec vane curl -s -o /dev/null -w '%{http_code}' https://api.open-meteo.com 2>/dev/null
3. Check if basic search works: navigate to http://localhost:3004 and try a query
4. Check Vane env vars: docker inspect vane --format '{{range .Config.Env}}{{println .}}{{end}}'
5. Vane needs to be configured with Ollama for AI features - check if that's set up

## Acceptance Criteria
- Vane can process a search query
- Discover page loads without errors (or at least search works even if widgets fail)

## Summary of Changes

Fixed Vane config (vane-data/config.json):
1. searxngURL: http://127.0.0.1:3005 → http://searxng:8080
2. Ollama baseURL: http://10.44.44.44:11434 → http://host.docker.internal:11434

After restart, no more ECONNREFUSED 127.0.0.1:3005 errors.
Remaining non-critical issues:
- Weather/discover widgets fail (external API connectivity - ECONNRESET to api.open-meteo.com)
- ahmia and torch engines fail to load (inactive) - these are Tor-related, expected
- X-Forwarded-For warning - cosmetic, needs reverse proxy to fix
