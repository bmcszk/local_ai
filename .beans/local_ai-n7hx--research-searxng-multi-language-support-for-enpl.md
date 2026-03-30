---
# local_ai-n7hx
title: 'Research: SearXNG multi-language support for en+pl'
status: completed
type: task
priority: critical
created_at: 2026-03-29T22:04:22Z
updated_at: 2026-03-29T22:29:24Z
parent: local_ai-ljnk
---

## Question
Can SearXNG accept multiple languages in the language parameter? The user wants results in both English (en) and Polish (pl).

## Current State
- Open WebUI sends language param to SearXNG
- Setting 'en, pl' causes SearxParameterException
- Setting 'en' works but limits to English results
- The user wants BOTH languages

## Research Steps
1. Check SearXNG docs: https://docs.searxng.org/admin/settings.html#search-languages
2. Try 'all' as language value (returns all languages)
3. Try 'en-US, pl-PL' or 'en+pl' or other formats
4. Check what Open WebUI's searxng_language field accepts
5. Check SearXNG source code: docker exec searxng grep -rn 'parse_lang\|language' /usr/local/searxng/searx/webadapter.py | head -30
6. Check SearXNG settings.yml for supported language formats

## Possible Solutions
- Use 'all' to get results in all languages (no filtering)
- Use 'auto' to detect from query
- Configure SearXNG search.default_lang to support multiple
- Find if there's a comma-separated or semicolon format that works

## Acceptance Criteria
- Find the correct way to get both English and Polish results
- Document the exact parameter value to use
- Update the Open WebUI DB config with the correct value

## Research Results

SearXNG does NOT support comma-separated languages like 'en, pl'. Options:
- **'all'**: Returns results in all languages (both EN and PL) - **RECOMMENDED**
- **'auto'**: Detects language from query
- Single code: 'en', 'pl', etc.

**Fix applied**: Changed searxng_language from 'en' to 'all' in Open WebUI DB config. This returns both English and Polish results without filtering. Verified working (42 results).
