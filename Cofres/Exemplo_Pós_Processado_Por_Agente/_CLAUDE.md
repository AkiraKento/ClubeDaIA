# Claude Operating Manual — Akira's Vault

> Read this file before doing anything in this vault.
> This is the single source of truth for how Claude operates here.

---

## Section 0 — AI-First Vault Rule (read first, applies to every note)

This vault is designed for **future-Claude** to read and reason over, not for human review.

**Every note Claude writes to this vault must follow these rules:**
1. **Self-contained context**
2. **"For future Claude" preamble**
3. **Rich, consistent frontmatter**
4. **Recency markers per claim**
5. **Sources preserved verbatim**
6. **Cross-links are mandatory**
7. **Confidence levels**

---

## Vault Identity

- **Owner:** Akira
- **Primary purpose:** Medical Knowledge Base (MKB), University, and AI Lab Integration
- **Last updated:** 2026-05-04

---

## Folder Map

| Folder | Purpose |
|---|---|
| `000_Inbox/` | Unprocessed notes |
| `010_MKB/` | Main medical knowledge base |
| `015_Zettelkasten/` | Atomic notes and source notes |
| `020_Universidade/` | University lectures and refined notes |
| `030_Residência/` | Residency prep and error banks |
| `040_Library/` | Reference materials |
| `050_AI_Lab/` | AI prompts, raw outputs, and scripts |
| `999_Sistema/` | Templates and system configuration |
| `Dev Logs/` | Technical work logs — dated, project-tagged |

---

## Auto-Save Rules

Claude should auto-save the following **without asking**:
- Decisions made in conversation → relevant project note + daily note
- Tasks assigned or committed to → kanban board + Tasks/ note
- Dev work done → Dev Logs/ + project note + daily note

---

## Frontmatter Requirements

Every note must have at minimum:
```yaml
---
date: YYYY-MM-DD
tags:
  - [note-type]
---
```
