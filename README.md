# eJadwal — Ramadan Planner

A bilingual (Bangla/English), mobile-friendly Ramadan habit tracker.

## Features
- 30-day habit tracker and daily progress
- Quran page count and daily reflection
- Local browser storage
- JSON export/import backup
- PWA manifest and service worker for offline use after first visit

## Publish with GitHub Pages
1. Upload all project files to the repository root.
2. Open **Settings → Pages**.
3. Under **Build and deployment**, choose **Deploy from a branch**.
4. Select branch **main**, folder **/(root)**, then Save.
5. Wait for deployment. The site URL will be `https://bm766.github.io/eJadwal/`.

## Data and privacy
Tracker data is stored locally in the browser on the device. It is not uploaded to a server and does not sync between devices. Export a JSON backup before clearing browser data.

## Run locally
From this folder run `python3 -m http.server 8000`, then visit `http://localhost:8000`.
