# CLAUDE.md — Skills Organization (Summary)

Source: [mattpocock/skills/CLAUDE.md](https://github.com/mattpocock/skills/blob/main/CLAUDE.md)

## What It Is

A structured system for organizing AI agent **skills** (knowledge files that teach the AI how to do specific tasks).

## Folder Buckets

| Bucket | Purpose |
|--------|---------|
| **engineering/** | Daily code work |
| **productivity/** | Daily non-code workflow tools |
| **misc/** | Kept around but rarely used |
| **personal/** | Tied to the owner's own setup — not promoted |
| **in-progress/** | Drafts not yet ready to ship |
| **deprecated/** | No longer used |

## Key Rules

1. **Active skills** (engineering, productivity, misc) must be registered in:
   - Top-level `README.md` — link skill name to its `SKILL.md`
   - `.claude-plugin/plugin.json`

2. **Non-active skills** (personal, in-progress, deprecated) must **not** appear in either file.

3. Each **bucket folder** has its own `README.md` listing every skill inside with a one-line description (linked to its `SKILL.md`).

---

*Summarized 2026-06-03*
