# Backend

This page documents the backend service responsible for serving contest data to the extension.

---

## Overview

The backend is deployed on Vercel and exposes a single read-only endpoint: 

GET/api/contests

The backend does not fetch contest data at request time.

---

## Data Generation

Contest data is generated via a GitHub Actions workflow that runs on a schedule.

Responsibilities:
- Fetch contest data from CLIST
- Validate and normalize data
- Write results to `data/contests.json`
- Commit updates only when data changes

---

## Runtime Behavior

At runtime, the backend:
- Reads the static `data/contests.json` file
- Returns contest data as JSON
- Applies CDN caching headers

No external API calls are made during request handling.

---

## Caching Strategy

- Data freshness controlled by cron schedule
- CDN-level caching via Vercel
- Client-side caching in the extension

This creates layered caching without shared mutable state.

---

## Error Handling

- If the data file is unavailable, the backend responds with a safe error
- No retry loops or cascading failures
- Failures are isolated from end users

---

## Security

- No API keys exposed to clients
- No authentication required
- No user data processed or stored

Previously I tried , Backend Proxy server more on Design Decisions(ADR) page