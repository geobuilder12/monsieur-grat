# monsieur-grat 🐾

> *Monsieur Grat was René Descartes' dog. Descartes believed animals were mere automata — biological machines with no soul, no inner life. He was wrong about the dog. He was right that machines could think.*

---

**monsieur-grat** is a private, local-first memory engine that scratches through your camera roll and transforms it into a searchable, living archive of how you think.

No cloud. No subscriptions. No one else's servers. Your mind, your machine.

---

## What it does

Your phone camera roll is a diary you never meant to keep. Screenshots of articles you meant to read, receipts, whiteboard photos, notes to yourself at 2am, things you saved because something in you said *this matters*. Most of it gets buried and forgotten.

Monsieur Grat remembers it for you.

- **Ingests** images from your camera roll with full EXIF metadata — timestamp, location, device
- **Clusters** them into *thought sessions* — groups of images taken close together in time and content, the way your mind was actually working when you saved them
- **Extracts** text via OCR and summarizes each session using a local LLM (no data leaves your machine)
- **Embeds** the summaries into a searchable vector store — a fraction of the original storage
- **Surfaces** forgotten knowledge proactively — when you're working on something now, it finds what past-you already knew about it

---

## The philosophy

Descartes asked what separates a thinking mind from a machine. He drew the line at the soul — the *res cogitans*, the thinking thing, irreducible and private.

This project takes that privacy seriously. Your thoughts, your saved articles, your half-formed ideas and obsessions over the years — these are the texture of your inner life. They belong on your hardware, processed by your GPU, never leaving your home network.

The irony is intentional: we're building an automaton to preserve something Descartes thought no automaton could have.

---

## Architecture

```
camera roll
     │
     ▼
 [ ingest ]  ←  EXIF timestamps, filename parsing, metadata extraction
     │
     ▼
 [ cluster ]  ←  temporal windowing + semantic similarity re-clustering
     │            "thought sessions" — what were you thinking about?
     ▼
 [ summarize ]  ←  OCR + local LLM summary per cluster
     │              text-only, ~100x smaller than raw images
     ▼
 [ store ]  ←  Chroma embeddings + SQLite metadata
     │          fully local, fully searchable
     ▼
 [ surface ]  ←  proactive relevance matching against current goals
                  "you saved something about this 8 months ago"
```

---

## Designed for

- People who save everything and remember nothing
- Anyone who thinks in screenshots
- Privacy-conscious users who won't pipe their inner life through someone else's API
- Builders who want a second brain that actually belongs to them

---

## Part of the Bucephalus ecosystem

monsieur-grat is the memory layer. It is imported by [bucephalus](https://github.com/geobuilder12/bucephalus) — a personal AI command center — as the image intelligence backend.

```python
from monsieur_grat import ingest, search, surface
```

---

## Local-first. Always.

All processing runs on your machine via [Ollama](https://ollama.com). No API keys required. No telemetry. The only thing that knows your thoughts is your own hardware.

---

*"I think, therefore I am." — Descartes*
*"I saved, therefore I forgot." — everyone*
