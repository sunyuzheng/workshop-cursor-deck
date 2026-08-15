# Workshop: Learning to Code When AI Does the Heavy Lifting

Live deck: **[workshop-cursor-deck.ai-builders.space](https://workshop-cursor-deck.ai-builders.space/)**

Prepared for the **Seattle (AI) Startup Summit** · Superlinear Academy · April 1, 2026

---

## What This Is

A Reveal.js presentation (~30 slides) that teaches non-engineers how to use Cursor and AI coding tools effectively. Topics covered:

- **The Paradigm Shift** — why Cursor beats ChatGPT for real work (context awareness)
- **Part 1: How to Use Cursor** — process vs outcome certainty, live demo
- **Part 2: Debugging** — 3-step mindset (read the error → give full picture → let it fix)
- **Part 3: Effective Prompts** — The 3C Framework (Context, Components, Criteria)
- **Validation** — trust the ledger, not your eyes
- **Bonus** — how this deck itself was built with AI (meta-demo)

---

## The 3C Framework (Core Lesson)

| C | What it means | Example |
|---|---|---|
| **Context** | Set the #1 priority upfront | "Data safety: do nothing rather than lose a file" |
| **Components** | Break the task into steps | Scan → identify duplicates → execute → report |
| **Criteria** | Make implicit rules explicit | Duplicate = content hash, not filename; conflict = rename, never overwrite |

---

## Tech Stack

- **Framework**: [Reveal.js 4.3.1](https://revealjs.com/) (CDN)
- **Server**: FastAPI + uvicorn (static file serving)
- **Fonts**: Playfair Display (headings) + Plus Jakarta Sans (body) via Google Fonts
- **Deploy**: Docker container

### Run Locally

```bash
pip install -r requirements.txt
uvicorn app:app --reload
# open http://localhost:8000
```

### With Docker

```bash
docker build -t workshop-deck .
docker run -p 8000:8000 workshop-deck
```

---

## Practice Data

The hands-on exercise in Part 3 uses a sample photo dataset:

```
https://ai-builders.com/resources/lesson4_data.zip
```

---

## How This Deck Was Built

This deck is itself a demo of the 3C Framework in action:

1. **Brief** (human): 1 message with workshop info, agenda, and lesson content to include
2. **Content** (AI): Output 900+ lines of HTML — 25 slides, full design system
3. **Iteration** (human + AI): Specify English, add debug section, 3C framework, QR code, instructor intro

Total human time to produce the deck: ~15 minutes.

---

## About the Course

**[Build with AI: Mindset, Habits & Tools for the Next 20 Years](https://maven.com/superlinear/aibuilders)**

Taught by **Yuzheng Sun, PhD** (Founder · Meta / Amazon / Statsig / Tencent) and **Yan Wang, PhD** (Applied Scientist · yage.ai)

- ⭐ 4.9 / 5.0 — 72 student reviews
- Next cohort at the time of this workshop: **Apr 13–27, 2026**
- Learn AI for 20 years, not 20 days

> "The problem isn't AI. It's how you're using it."

[Enroll → maven.com/superlinear/aibuilders](https://maven.com/superlinear/aibuilders)

---

## License

MIT — fork, adapt, and build your own workshop deck.
