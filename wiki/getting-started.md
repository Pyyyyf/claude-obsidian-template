---
type: meta
title: Getting Started
updated: {{date}}
tags:
  - meta
  - guide
status: evergreen
---

# Getting Started

Welcome to your new claude-obsidian vault.

## Quick Start

1. Drop a source file into `.raw/`
2. Tell Claude: `ingest [filename]`
3. Ask any question — Claude reads `wiki/hot.md` first, then drills deeper

## Research a Topic

```
/autoresearch [topic]
```

Claude searches the web, synthesizes findings, and files them into the wiki automatically.

## Add a New Domain

Create a subdirectory under `wiki/` (e.g. `wiki/my-topic/`) with its own `index.md`.
All skills and infrastructure are shared — no re-setup needed.

## Check Wiki Health

```
lint the wiki
```

Detects orphaned pages, missing index entries, and broken links.

## Skills Reference

| Skill | Description |
|-------|-------------|
| `ingest [file]` | Ingest a source from `.raw/` |
| `/autoresearch [topic]` | Autonomous web research loop |
| `query: [question]` | Answer from wiki content |
| `lint the wiki` | Wiki health check |
| `/save` | File current conversation as a wiki note |

See `WIKI.md` for the full plugin reference.
