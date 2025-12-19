**Note**: This page describes the system structure.
For detailed reasoning behind architectural choices, see **Architecture and Design Rationale**.

---

## Overview

AlgoRadar uses a cron-based static data architecture to ensure reliability, scalability, and safety when consuming third-party APIs.

Instead of fetching contest data at runtime for every user, contest data is periodically fetched, stored as static JSON, and then served to all users.

This approach avoids:
- External API rate limits
- Cold-start instability
- Paid persistent storage dependencies
- Unpredictable traffic spikes

---

## Data Flow
```markdown
CLIST API
↓
GitHub Actions (scheduled job)
↓
data/contests.json
↓
Vercel API (/api/contests)
↓
Chrome Extension
```

---

## Design Principles

- Single writer, multiple readers
- No runtime dependency on external APIs
- Deterministic backend behavior
- Offline-friendly client design
- Privacy-first approach

---

## Why Not Fetch Directly from CLIST?

Direct client-side fetching would:
- Expose API credentials
- Risk rate limits
- Create unpredictable failure modes

The cron + static JSON model eliminates these risks entirely.

---

## Scalability

This architecture scales naturally:
- One cron job regardless of users
- CDN-cached API responses
- No per-user backend state

Future storage solutions (e.g., KV) are optional, not required.

Now it's scalable & within limits of Vercel free tier

