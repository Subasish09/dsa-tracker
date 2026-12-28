# DSA Tracker

A personal web app for tracking my Data Structures & Algorithms practice:
problems solved, the logic behind each solution, timed practice sessions, and
theory notes — all in one place.

## Features

- **Dashboard** — search, difficulty filters, sorting, topic/subtopic stats,
  a monthly calendar, and a yearly activity heatmap
- **Practice IDE** — Monaco editor with a timer and in-browser code execution
  (C++, Python, JavaScript, Java, Go) via the Piston API
- **Theory notes** — Markdown notes with live preview
- **Practice history** — past sessions grouped by topic
- **Export** — download a JSON backup of all data, or export a note/log as PDF
- Dark/light theme

## How it works

The whole app is a single static `index.html` (React, Tailwind, Monaco, and
Marked loaded from CDNs — no build step). All data lives in
[`data.json`](data.json) in this repository, which the app reads from GitHub
on load:

```json
{
  "logs":     [{ "id": 0, "title": "...", "logic": "...", "code": "...",
                 "difficulty": "Easy", "topic": "Array",
                 "subtopic": "Two Pointer", "date": "21/01/2026" }],
  "history":  ["21/01/2026"],
  "practice": [{ "id": 0, "title": "...", "topic": "Array",
                 "subtopic": "Two Pointer", "code": "...",
                 "language": "cpp", "time": "11:14", "date": "26/01/2026" }],
  "theory":   [{ "id": 0, "title": "...", "topic": "...",
                 "date": "2026-01-23", "content": "..." }]
}
```

Saving writes back to `data.json` through the GitHub Contents API, so each
save is a commit in this repo.

## Running it

Serve the folder with any static file server, for example:

```bash
python3 -m http.server 8000
# then open http://localhost:8000
```

Note that the app always reads `data.json` from the `main` branch of
`Subasish09/dsa-tracker` on GitHub, and saving requires a GitHub token
(entered in the "Create New Log" form, stored in your browser's
`localStorage`).

> **Token safety:** use a *fine-grained* personal access token limited to
> this repository with only **Contents: read and write** permission, and give
> it an expiry date. Never commit a token to the repo.

## Tech stack

React 18 (CDN) · Tailwind CSS (CDN) · Monaco Editor · Marked + DOMPurify ·
Prism · html2pdf · canvas-confetti · Piston API for code execution

## Roadmap

- [ ] Move to a Vite build with production React and split components
- [ ] One consistent date format across logs, practice, and theory
- [ ] Spaced-repetition reminders for revisiting solved problems
