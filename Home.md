# 📡 AlgoRadar Extension Wiki

**Welcome to the AlgoRadar Extension Wiki 👋**

This wiki documents the design, architecture, and roadmap of **AlgoRadar**, a Chrome extension that helps competitive programmers track upcoming coding contests across multiple platforms.

This space is intended for:
* Understanding how AlgoRadar works internally
* Tracking the project roadmap
* Helping contributors get started quickly
* Documenting design decisions

---

## 🚀 What is AlgoRadar?

AlgoRadar is a lightweight, privacy-friendly Chrome extension that aggregates upcoming competitive programming contests from multiple platforms and presents them in a clean, distraction-free interface.

**Supported platforms include:**
* Codeforces
* AtCoder
* LeetCode
* CodeChef
* Kaggle
* *and more*

**The extension is designed to be:**
* Fast
* Reliable
* Offline-friendly
* Free and open source

---

## 🧠 High-Level Architecture

AlgoRadar follows a **cron-based, static-data architecture** to ensure reliability and avoid external API rate limits.

### Data Flow

```text
CLIST API
   ↓
GitHub Actions (cron job)
   ↓
data/contests.json (static)
   ↓
Vercel API (/api/contests)
   ↓
Chrome Extension
```


### Key principles:

* **No runtime calls** to CLIST from users
* **Single writer** (cron job), many readers (API + extension)
* **Deterministic** backend behavior
* Safe for high traffic

---

## 📁 Project Structure (Overview)

```text
algoradar/
├── api/                      # Backend API (Vercel)
│   └── contests.js           # Serves cached contest data
│
├── data/                     # Generated contest data
│   └── contests.json         # Updated via scheduled cron job
│
├── extension/                # Chrome extension
│   ├── background.js         # Fetch + cache logic
│   ├── popup.html            # UI
│   ├── popup.css             # Styles
│   ├── popup.js              # UI logic
│   └── manifest.json         # Extension manifest (MV3)
│
└── .github/workflows/
    └── update-contests.yml   # GitHub Actions cron job

```

---

## 🔒 Privacy & Security

AlgoRadar is **privacy-first** by design:

* No tracking
* No analytics
* No ads
* No personal data collection

Only public contest information is used. All contest data is fetched server-side via scheduled jobs and served as static JSON.

---

## Wiki Structure

This wiki is organized into the following pages:

- Architecture  
  Overall system design and data flow
- Backend  
  Vercel API, cron jobs, and data generation
- Chrome Extension  
  Background service worker, caching, and popup behavior
- FAQ  
  Common questions and troubleshooting
- Roadmap  
  Planned features and improvements

---

## 🛣 Roadmap

### ✅ Completed

* Cron-based contest data ingestion
* Static JSON backend serving
* Chrome extension caching logic
* Offline support
* Chrome Web Store release

### 🔜 Planned

* UI polish and better icons
* Improved filters and sorting
* Optional user preferences
* Documentation and contributor tooling

---

## 🤝 Contributing

Contributions are welcome! You can help by:

* Reporting bugs
* Improving documentation
* Suggesting features
* Submitting pull requests

Please check the repository `README` for setup instructions.

---

## 📬 Support & Links

* **GitHub Repository:** [https://github.com/nilanshucodes/algoradar](https://github.com/nilanshucodes/algoradar)
* **Chrome Web Store:** [https://chromewebstore.google.com/detail/epmfbchmonbfhpmpkbpjlbdgngkilkea](https://chromewebstore.google.com/detail/epmfbchmonbfhpmpkbpjlbdgngkilkea)
* **Contact:** [https://algo-radar.vercel.app/contact](https://algo-radar.vercel.app/contact)

## Detailed Design Documentation

For a complete explanation of architectural decisions, constraints, and trade-offs, see:

- [Architecture and Design Rationale](https://github.com/nilanshucodes/algoradar-extension/wiki/Home/Architecture-and-Design-Rationale)


---

## ❤️ Philosophy

AlgoRadar is built for the competitive programming community — simple, transparent, and reliable.

> “Good tools should stay out of the way and just work.”

```

```