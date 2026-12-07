---
title: ADR-001 Dual Repo & Obsidian Workflow
date: 2026-12-07
tags:
  - decision
  - governance
status: accepted
---

# ADR-001: Dual-Layer Documentation & Living Obsidian Knowledge Graph

- **Decision:** Formal GitHub-renderable docs live in `docs/`, `RE:Memorise - Research Reports and Documents/`, and `Research Questions/`. This Obsidian Vault maintains the live interconnected research graph (Obsidian wikilinks, `.base` trackers, `.canvas`, and `06 - Research Journal/`).
- **Git Hygiene:** `.obsidian/workspace.json` is ignored to prevent UI-click diff noise, while notes, bases, canvas, and core configs stay tracked.
