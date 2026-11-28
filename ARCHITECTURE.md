# ClearSkies architecture

## Runtime boundaries

- `server.js` owns HTTP lifecycle, route dispatch, response headers, same-origin checks, request-size enforcement, rate limiting, bounded in-memory caching, and upstream calls.
- `src/aqi.js` contains pure CPCB-breakpoint category, pollutant sub-index, and mean calculations.
- `src/impact.js` contains pure transport tailpipe-CO2 calculations and scenario comparisons.
- `src/recommendations.js` contains deterministic household action ranking.
- `src/validation.js` sanitises and constrains assistant request data.
- `public/` contains the browser interface and client-side interaction modules.
- `test/` contains Node's built-in unit, scenario, HTTP integration, and smoke tests.

The server intentionally uses Node built-ins and global `fetch`; there are no runtime npm dependencies. External provider calls are currently orchestrated in `server.js`, not exposed as separately injectable adapters. The in-memory cache and rate limiter are process-local.

## Request flow

1. HTTP request enters `createServer()` and receives security headers.
2. Cross-origin requests with an Origin header are rejected unless scheme and host match the request.
3. API routes validate method, request content type, payload size, and domain input.
4. Air-quality requests use Open-Meteo geocoding and CAMS air-quality APIs with bounded timeouts and in-memory TTL caching.
5. Assistant requests use optional server-side Gemini; failures fall back to deterministic recommendations.
6. Static requests are decoded safely and resolved beneath `public/`.

## Known architectural limits

The application is a compact single-process service. It has no persistent database, user authentication, distributed cache, distributed rate limiting, background job system, or browser E2E harness. Add those only when product requirements justify them.
