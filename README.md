# RetroBoard

> Lightweight self-hosted retrospective tool for dev teams. No login. No account. Just a link.

[![CI](https://github.com/2025sl93072/retroboard/actions/workflows/ci.yml/badge.svg)](https://github.com/2025sl93072/retroboard/actions/workflows/ci.yml)
[![License: MIT](https://img.shields.io/badge/License-MIT-yellow.svg)](LICENSE)
[![Python 3.10+](https://img.shields.io/badge/python-3.10+-blue.svg)](https://www.python.org/)

---

## Live Demo

**[retroboard-2psi.onrender.com](https://retroboard-2psi.onrender.com/)**

Create a board, share the link with your team — no signup required.

---

## The Problem

Teams use Miro, Mural, and Confluence for retrospectives — all proprietary, expensive, and overkill. Setting them up requires accounts, invites, and subscriptions. There is no self-hosted, open-source retrospective tool that works instantly with just a shared link.

**RetroBoard** fixes this. Create a board in one click, share the URL with your team. No login. No database. No configuration.

---

## Features

**Core**
- Create a retro board instantly — get a shareable URL
- Three columns: **What Went Well**, **What Didn't Go Well**, **Action Items**
- Add, upvote, and delete sticky notes
- Export the full board to Markdown (sorted by votes)
- JSON file storage — no database needed

**Real-time Collaboration**
- Live board sync via WebSockets — notes and votes appear instantly for all participants
- Anonymous identity avatars — each browser session gets a unique animal emoji + colour (🦊🐬🐸🦁…)
- Live typing indicators — see which avatar is typing in which column, like Google Docs cursors

**Facilitator Mode**
- The board creator gets a private facilitator link (`?facilitator=<token>`)
- **Hide / Reveal notes** — notes stay hidden from participants until the facilitator reveals them, preventing anchoring bias
- **Lock columns** — prevent new notes from being added during voting
- **Phase selector** — move the session through Collecting → Voting → Discussing
- **Countdown timer** — set a 2, 5, or 10-minute voting timer visible to all participants

**Security & Ownership**
- Note ownership — only the creator of a note can delete it; the backend enforces this with a 403 for anyone else
- Facilitators can delete any note
- Facilitator token is never exposed in board API responses

---

## Setup

**Requirements:** Python 3.10+

```bash
git clone https://github.com/2025sl93072/retroboard.git
cd retroboard
pip install -r requirements.txt
python app.py
```

Open `http://localhost:5000` in your browser.

---

## Usage

**As a participant**
1. Open the board link shared by your facilitator
2. Add notes to any column
3. Upvote notes that matter to you
4. You can only delete notes you created

**As the facilitator**
1. Create a board → you are redirected to your private facilitator link automatically
2. Share the plain board link with your team (⎘ Copy Link)
3. Use the facilitator bar to control the session:
   - **Collecting phase** — team adds notes; notes are hidden from each other
   - Click **Reveal Notes** when everyone is done writing
   - Switch to **Voting phase**, set a timer, click **Lock Columns**
   - Switch to **Discussing phase** — notes sort by votes automatically
4. Click **↓ Export** to download a Markdown summary

---

## Running Tests

```bash
pip install pytest
pytest tests/ -v
```

29 tests covering board creation, notes, voting, delete ownership, facilitator endpoints (reveal, lock, phase, timer), and export.

---

## CI / CD

Every pull request and push to `main` triggers a GitHub Actions workflow that runs the full test suite across **Python 3.10, 3.11, and 3.12** in parallel. Merging to `main` requires:

- All CI checks passing
- At least **1 approving review** from a code owner
- Changes must go through a pull request — direct pushes to `main` are blocked

---

## Project Structure

```
retroboard/
├── app.py              # Flask backend + Socket.IO events
├── static/
│   ├── style.css       # All styling
│   └── app.js          # Frontend logic + WebSocket client
├── templates/
│   ├── index.html      # Landing page
│   └── board.html      # Retro board
├── tests/
│   └── test_app.py     # Backend tests (29 tests)
├── .github/
│   ├── CODEOWNERS      # Auto-assigns reviewers on every PR
│   └── workflows/
│       └── ci.yml      # CI pipeline (pytest, Python 3.10–3.12)
├── boards/             # JSON board storage (auto-created, gitignored)
└── requirements.txt
```

---

## License

MIT License. See [LICENSE](LICENSE).

---

## Authors

- [2025sl93072](https://github.com/2025sl93072)
- [2025sl93094](https://github.com/2025sl93094)
