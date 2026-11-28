# Performance and resource review — 2026-11-28

## Verified

- `npm ci` completed successfully with no runtime dependencies to install.
- Air-quality and geocoding results use TTL caching; cache capacity is now bounded to 300 entries with expiry cleanup and LRU-style eviction.
- Upstream HTTP calls have 12-second default timeouts; Gemini has an 18-second timeout.
- The Node server does not buffer unbounded request bodies; assistant JSON is capped at 12 KiB.

## Not measured

No sustained load test, event-loop profiling, heap-growth test, browser performance trace, bundle-size budget, or multi-user concurrency benchmark was run. No numerical throughput or latency claim is made. In-memory caches and rate limits are per-process only.
