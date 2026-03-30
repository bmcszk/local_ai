---
# local_ai-uwz7
title: Fix remaining non-critical issues
status: completed
type: task
priority: normal
created_at: 2026-03-30T05:36:53Z
updated_at: 2026-03-30T06:14:45Z
---

## Issues to fix
- [ ] Vane embeddinggemma:latest chat error in Vane's internal SearXNG logs
- [x] SearXNG DuckDuckGo persistent CAPTCHA - disabled all duckduckgo engines in settings.yml
- [x] SearXNG karmasearch 403 - disabled all 4 karmasearch variants in settings.yml
- [x] SearXNG X-Forwarded-For warning - cosmetic only (limiter disabled), no fix needed. Vane ahmia/torch errors are from Vane's internal SearXNG, not configurable from our side.
- [x] Vane ahmia/torch engine load failures - not configurable (Vane's internal SearXNG). Also disabled ahmia+torch in our SearXNG settings. Increased request_timeout from 3.0 to 6.0.
ne ahmia/torch engine load failures

## Summary of Changes

### Fixes Applied
1. **SearXNG settings.yml** (via docker exec):
   - Disabled all DuckDuckGo engines (ddg, ddi, ddv, ddn) - persistent CAPTCHA
   - Disabled all Karmasearch engines (ka, kai, kav, kan) - HTTP 403
   - Disabled ahmia and torch engines - require Tor, can't work
   - Increased request_timeout from 3.0 to 6.0 seconds

2. **Vane config.json** (via docker exec):
   - Set chatModels to ["glm-4.7-flash:latest"] (was empty - caused auto-pick of embedding model)
   - Set embeddingModels to ["embeddinggemma:latest"]

3. **Restarted** searxng + vane containers with --force-recreate

### Verification
- SearXNG search: 43 results, 0 errors
- No more CAPTCHA/403 errors in logs
- No more embeddinggemma error in Vane
- Remaining cosmetic warnings: X-Forwarded-For (limiter off, harmless), Vane internal ahmia/torch (not configurable)
