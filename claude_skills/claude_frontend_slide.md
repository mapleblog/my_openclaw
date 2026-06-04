# Frontend Slides — Functions, Installation & Usage

Source: [zarazhangrui/frontend-slides](https://github.com/zarazhangrui/frontend-slides) (20k+ ⭐)

## What It Is

A **Claude Code skill** for creating stunning, zero-dependency HTML presentations directly in the browser. Think — animated slide decks with custom typography, motion, and themes, all as a single HTML file. No npm, no build tools, no frameworks.

It uses a **"show, don't tell"** approach: you get visual style previews to pick from, instead of describing design preferences in words.

---

## Key Functions

| Function | Description |
|----------|-------------|
| **New Presentation** | Create a full HTML slide deck from scratch |
| **PPT Conversion** | Convert `.pptx` to a web slideshow, preserving images & content |
| **Enhance Existing** | Improve an existing HTML presentation with new content or styling |
| **Visual Style Discovery** | Generates 3 style previews — safe preset, bold template, wildcard custom |
| **Zero Dependencies** | Single HTML file with everything inline — open in any browser |
| **Fixed 16:9 Stage** | Every slide uses a 1920×1080 canvas, scales uniformly to any screen |
| **Content Density Modes** | Low density (speaker-led, big ideas) vs High density (reading-first, detailed) |
| **Bold Template Pack** | 34+ optional premium design systems for distinctive looks |

---

## How to Install

### Option 1 — Claude Code Plugin (Recommended)

Message 1:
```
/plugin marketplace add https://github.com/zarazhangrui/frontend-slides
```

Message 2:
```
/plugin install frontend-slides@frontend-slides
```

Then use with: `/frontend-slides:frontend-slides`

### Option 2 — Manual Install

```bash
git clone https://github.com/zarazhangrui/frontend-slides.git ~/.claude/skills/frontend-slides
```

Then use with: `/frontend-slides`

### Option 3 — Other Coding Agents (Codex, OpenCode, etc.)

Just send the agent this link and ask it to use the skill:
```
https://github.com/zarazhangrui/frontend-slides
```

The agent will read `SKILL.md` and load the required support files.

---

## How to Use

### Create a New Presentation

1. Type `/frontend-slides` (or `/frontend-slides:frontend-slides` in plugin mode)
2. Tell it what you need — e.g. *"Create a pitch deck for my AI startup"*
3. Answer its questions: **Purpose**, **Length**, **Content readiness**, **Density mode**
4. Pick from **3 visual style previews** generated based on your brief
5. The skill builds your full deck and opens it in your browser 🎉

### Convert a PowerPoint

1. Run `/frontend-slides` and say *"Convert my presentation.pptx to web"*
2. It extracts all text, images, and notes
3. Confirms the content with you
4. You pick a visual style
5. Generates an HTML presentation with your original assets

### Key Design Principles

- **No AI slop** — distinctive typography, committed colour palettes, no generic purple gradients
- **Fixed stage** — 16:9 canvas scales to any screen, content never reflows
- **Anti-overflow** — if content exceeds limits, it auto-splits into more slides
- **Accessible** — `prefers-reduced-motion` support included

---

*Updated: 2026-06-03*
