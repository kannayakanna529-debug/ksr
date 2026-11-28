# API reference

All routes are served by the Node HTTP server. JSON API responses use `Cache-Control: no-store`.

## GET /api/health

Returns `{ "ok": true, "service": "ClearSkies", "version": "2.0.0", "aiConfigured": false }`. The key is never returned.

## GET /api/air-quality?city={city}

Requires a city/district query of at least two characters. Returns modelled Open-Meteo/CAMS pollutant values, timestamp, averaging description and an indicative CPCB-breakpoint estimate when enough valid pollutants are present. Provider failure returns 503 with a generic error and a safe retry hint.

## POST /api/assistant

Requires `Content-Type: application/json`; maximum request body is 12 KiB. Body contains `question` and `profile`. Invalid domain data returns 400; unsupported content type returns 415; oversized body returns 413; cross-origin Origin returns 403; rate limit returns 429. Valid requests return Gemini output when configured and available, otherwise deterministic fallback guidance.
