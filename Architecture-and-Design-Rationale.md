# AlgoRadar – Full Architecture & Design Rationale

This document describes the complete technical journey, design decisions, constraints, and final architecture of the AlgoRadar Chrome extension and backend system.

It explains not only *what* the system does, but *why each decision was made*, including alternatives considered and rejected.

---

## 1. Initial Problem Statement

The goal of AlgoRadar is to provide a Chrome extension that:

- Aggregates upcoming competitive programming contests
- Supports multiple platforms (Codeforces, AtCoder, LeetCode, CodeChef, Kaggle, etc.)
- Loads quickly
- Works offline
- Does not violate third-party API limits
- Does not require paid infrastructure
- Does not collect user data
- Can scale to thousands of users safely

---

## 2. Original Naive Approach (Rejected)

### Approach
- Chrome extension fetches contest data directly from CLIST API
- Each user request triggers a CLIST API call

### CLIST API constraints
- Rate limit: **~10 requests per minute**
- Requires API key
- Credentials must remain secret

### Why this fails
Assume:
- 100 users
- Each opens the extension once every 10 minutes

That results in:
100 users × 6 opens/hour = 600 API calls/hour

This exceeds the rate limit by **60×**.

Additionally:
- API key cannot be embedded in a Chrome extension
- Exposing credentials violates security best practices
- User traffic becomes unpredictable

### Verdict
This approach is **unsafe, unscalable, and insecure**.

Rejected.

---

## 3. Backend Proxy (First Iteration)

### Approach
- Create a backend API (Vercel serverless)
- Extension fetches `/api/contests`
- Backend fetches CLIST API and returns data

### Improvements
- API key hidden from client
- Centralized data access

### New problems introduced

#### 3.1 Serverless cold starts
- Vercel serverless functions are stateless
- In-memory cache resets after inactivity (~5 minutes)

Result:
- First request after idle → CLIST API call
- Many regions → multiple cold starts

#### 3.2 Unbounded runtime calls
- Every user refresh potentially triggers CLIST fetch
- Even with caching, edge cases cause refetches

#### 3.3 Rate-limit risk remains
Traffic example:
100 users × refresh button = 100 backend requests
→ backend makes 100 CLIST calls


### Verdict
Better than client-side fetch, but still **non-deterministic** and **unsafe under load**.

Rejected.

---

## 4. In-Memory Caching Attempt (Rejected)

### Attempt
- Use global variable cache inside serverless function
- Cache TTL = 5–10 minutes

### Why it fails
- Serverless environments are ephemeral
- Cache resets on cold start
- No guarantee cache exists when needed
- Multiple regions = multiple isolated caches

### Example
User in India → cold start → CLIST fetch
User in Europe → cold start → CLIST fetch


Result:
- Multiple CLIST calls despite caching
- Still violates rate limits

### Verdict
In-memory caching is **not reliable in serverless environments**.

Rejected.

---

## 5. Paid Persistent Storage (Considered, Rejected)

### Options considered
- Vercel KV (Redis)
- Upstash Redis
- External database

### Costs
- Vercel KV: Paid beyond free tier
- Redis introduces:
  - Network latency
  - Complexity
  - Failure modes
  - Operational overhead

### Constraints
- Project must remain **free**
- No monthly billing
- No hidden infra costs

### Verdict
Persistent storage is **unnecessary** for this problem and introduces cost.

Rejected.

---

## 6. Final Architecture Decision (Accepted)

### Core insight
Contest data:
- Changes infrequently
- Is read-heavy
- Does not require real-time updates
- Is the same for all users

This allows a **single-writer, multi-reader model**.

---

## 7. Cron-Based Static Data Architecture

### Final Design
- Contest data fetched on a schedule
- Stored as static JSON
- Served to all users

### Data flow
```markdown
CLIST API
↓ (every 15–30 minutes)
GitHub Actions cron job
↓
data/contests.json
↓
Vercel API (/api/contests)
↓
Chrome Extension
```


---

## 8. GitHub Actions as the Single Writer

### Why GitHub Actions?
- Free
- Reliable
- Built-in cron support
- Secure secret storage
- No runtime cost

### Schedule
*/15 * * * *
Meaning:
- Runs every 15 minutes
- Maximum 4 CLIST calls per hour
- Well within rate limits

### CLIST usage

4 calls/hour × 24 hours = 96 calls/day

Safe under all constraints.

---

## 9. Static JSON as the Data Source

### File data/contests.json


### Structure
```json
{
  "lastUpdated": "2025-01-19T04:30:00Z",
  "count": 87,
  "contests": [ ... ]
}
```

### Benefits

* **Deterministic:** Predictable output based on input.
* **Version-controlled:** History of all data changes.
* **CDN-cacheable:** High performance content delivery.
* **No runtime mutation:** Data is immutable during serving.
* **Easy rollback:** Simple to revert to previous states.

---

## 10. Backend Runtime Behavior

**Endpoint:** `GET /api/contests`

### What it does

* Reads `data/contests.json`
* Returns JSON
* Adds CDN caching headers

### What it does NOT do

* **No** CLIST API calls
* **No** writes
* **No** state mutation
* **No** retries
* **No** queueing

### Result

* **Backend response time:** ~10–50ms
* Fully cacheable
* Zero upstream dependency

---

## 11. Chrome Extension Architecture

### Background Service Worker Responsibilities

* Fetch contest data from backend
* Cache data locally
* Handle retries
* Handle offline mode
* Manage refresh logic

### Local cache

* Stored in `chrome.storage.local`
* **TTL:** 20 minutes
* **Note:** An empty contest list is considered valid data.

### Refresh logic

* **Manual refresh:** Bypasses cache
* **Automatic refresh:** Uses cache

### Alarm

* `periodInMinutes: 20`
* Keeps data fresh without user interaction.

---

## 12. Empty Data Handling (Critical Fix)

### Bug discovered

Previous logic treated `contests.length === 0` as a cache miss.

### Why this is wrong

* Zero upcoming contests is a valid state.
* Cache validity depends on **time**, not **size**.

### Fix

* Cache validity is now **timestamp-based only**.
* Empty arrays are accepted as a correct state.

---

## 13. Privacy Guarantees

AlgoRadar guarantees:

* **No** user identifiers
* **No** analytics
* **No** tracking
* **No** cookies
* **No** server-side user data
* **No** logs tied to users
* *Only public contest metadata is used.*

---

## 14. Chrome Web Store Compliance

### Permissions

* `storage`: For local cache
* `alarms`: For background refresh
* **Host permission:** Backend API only

### Remote code

* **None**
* Only JSON data fetched

### Data usage

* Zero personal data collected
* No transfers
* No third parties

---

## 15. Failure Modes and Safety

* **If GitHub Actions fails:**
* Old JSON remains available.
* Backend continues serving last known data.
* Extension continues working.


* **If backend is down:**
* Extension falls back to cached data.
* No crash.


* **If user is offline:**
* Cached data shown.
* Graceful degradation.



---

## 16. Scalability Analysis

* **Users:** 10 users or 100,000 users → **Same load**
* **CLIST calls:** Fixed at cron frequency (Independent of user count)
* **Backend load:**
```json
 Read-only
 CDN-cached
 Stateless

```

* *System scales horizontally by default.*

---

## 17. Why This Architecture Was Chosen

### This architecture optimizes for:

* Safety over cleverness
* Determinism over dynamism
* Cost = **Zero**
* Reliability under uncertainty

### It deliberately avoids:

* Real-time fetching
* Paid infrastructure
* Complex caching layers
* Overengineering

---

## 18. Summary

AlgoRadar evolved from a naive API consumer into a deterministic, cron-driven, static-data system.

**Every decision was made to:**

1. Respect third-party limits
2. Protect credentials
3. Avoid costs
4. Scale safely
5. Remain simple

This design is intentional, documented, and maintainable.

---

## 19. Future Considerations

* Persistent storage only if absolutely required.
* UI improvements over architectural changes.
* Feature growth without violating core principles.