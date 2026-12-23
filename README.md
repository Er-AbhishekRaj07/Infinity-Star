# Infinity History Drive

A zero-dependency, offline-first practice web app built for **UPSC CSE** and **72nd BPSC Prelims** preparation — covering **Ancient & Medieval Indian History**, **BPSC Current Affairs**, and **PIB History Briefs** in a single mobile-first HTML file.

**Live App:** [infinity-history-drive.vercel.app](https://infinity-history-drive.vercel.app/)

## Key Features

- **Procedural History Engine (5,000+ Combinations):** Generates UPSC/BPSC-framed questions (Match List-I/II, How Many Pairs, Chronology, Multi-Statement, and Assertion-Reason) alongside curated PYQ references.
- **72nd BPSC Current Affairs Module:** Dedicated Endless CA mode, 25-Q timed mock, 2022–2025 PYQ Annex, and an interactive topic map with one-tap practice.
- **Dual Exam Marking Modes:**
  - **UPSC CSE:** `+2` correct, `-0.66` wrong, `0` skipped (4 options)
  - **BPSC 72nd:** `+1` correct, `-0.33` wrong/blank, `0` for Option E *Not Attempted* (5 options)
- **Realistic Mock Simulator:** Timed tests with hidden answers until submission, interactive Question Palette, Mark for Review, and detailed post-submit review.
- **Deterministic Friend Challenges:** Share seeded codes (`HIST-####` / `BPSC-####`) so multiple devices get the exact same questions, order, and scoring completely offline.
- **PIB History Feed & PYQ DNA:** Dated `pib.gov.in` history briefs with 3-Q timed practice, local brief addition, and 3-year UPSC/BPSC trend analytics.
- **Unified Mistakes & Bookmarks Bank:** Tracks separate lifetime stats per exam mode with automatic `localStorage` persistence and a one-tap error re-attempt queue.
- **Mobile & In-App Browser Ready:** Zero CDN dependencies, inline SVG icons, dark/light theme, hash routing with Back-button test guards, and clipboard/storage fallbacks for WhatsApp/Instagram browsers.

## Tech Stack

- Pure **HTML5**, **CSS3**, and **Vanilla JavaScript** (single standalone `index.html`)
- Hosted on **Vercel**

## Run Locally

Download `index.html` and open it directly in any modern mobile or desktop browser — no build step, server, or API key required.
