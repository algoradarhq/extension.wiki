# Chrome Extension

This page documents the Chrome extension architecture and behavior.

---

## Overview

The extension is built using Manifest V3 and consists of:
- A background service worker
- A popup UI
- Local storage for caching

---

## Background Service Worker

The background script is responsible for:
- Fetching contest data from the backend
- Caching data locally
- Handling refresh logic
- Managing scheduled updates

---

## Caching Logic

- Contest data is stored in `chrome.storage.local`
- Cached data is reused until it expires
- Empty contest lists are treated as valid data
- Manual refresh bypasses cache intentionally

---

## Alarms

A Chrome alarm is used to:
- Refresh contest data periodically
- Keep the cache warm without user interaction

The alarm interval matches backend update frequency.

---

## Popup UI

The popup:
- Reads cached data only
- Never fetches data directly
- Displays contests, filters, and metadata
- Works offline using cached data

---

## Permissions

The extension uses minimal permissions:
- `storage` for local caching
- `alarms` for background refresh
- Host permission for backend API access only

No content scripts are used.
