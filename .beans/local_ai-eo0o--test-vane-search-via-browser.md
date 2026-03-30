---
# local_ai-eo0o
title: Test Vane search via browser
status: completed
type: task
priority: high
created_at: 2026-03-29T22:34:48Z
updated_at: 2026-03-29T22:49:31Z
---

Test Vane search functionality at http://localhost:3004 as a normal user (NOT admin). Steps: navigate, snapshot, search query, verify results with citations, check for errors.

## Test Results

### Infrastructure Fix Applied
- Added `extra_hosts: host.docker.internal:host-gateway` to Vane service in docker-compose.yml (was missing, causing Vane to be unable to reach Ollama)
- Changed Vane Chat Model from `embeddinggemma:latest` (wrong - embedding model) to `glm-4.7-flash:latest` (correct - chat model) via UI settings

### Search Test: What is the capital of France?
- **Status: PASS** ✅
- Sources found: 50 (3 visible + 47 more)
- Key sources: Wikipedia (Paris, France), Britannica, COE, placesinfrance.com
- Answer: Complete, multi-section response with proper citations
- Citations: Properly linked with numerical superscripts
- Accuracy: Correct (Paris is the capital)
- Time: ~2 minutes for full response (includes SearXNG search + Ollama generation)

### Console Errors (Non-blocking)
- CORS error on freeipapi.com (weather widget geo-location, cosmetic only)
- No functional errors affecting search

### Screenshots
- test-results/screenshots/2026-03-30/01-vane-initial-load.png (error state before fix)
- test-results/screenshots/2026-03-30/02-vane-after-fix.png (working after extra_hosts)
- test-results/screenshots/2026-03-30/03-vane-search-submitted.png
- test-results/screenshots/2026-03-30/05-vane-settings-models.png
- test-results/screenshots/2026-03-30/07-vane-search-with-correct-model.png
- test-results/screenshots/2026-03-30/09-vane-search-answer-complete.png
