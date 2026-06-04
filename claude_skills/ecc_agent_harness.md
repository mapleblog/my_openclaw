# ECC — Agent Harness Performance Optimization System

Source: [affaan-m/ECC](https://github.com/affaan-m/ECC) (182k+ ⭐)

## What It Is

ECC is a **harness-native operator system** for AI agents — a complete performance optimization toolkit for Claude Code, Codex, Cursor, OpenCode, Gemini, Zed, GitHub Copilot, and more. It's not just configs — it's a full system with skills, instincts, memory optimization, continuous learning, security scanning, and research-first development, all evolved over 10+ months of real production use.

**Stats:** 63 agents · 249 skills · 79 legacy command shims · 12+ language ecosystems · 170+ contributors

---

## Key Functions

| Category | Features |
|----------|----------|
| **Token Optimization** | Model selection, system prompt slimming, background process management |
| **Memory Persistence** | Hooks that auto-save/load context across sessions |
| **Continuous Learning** | Auto-extract patterns from sessions into reusable skills |
| **Security Scanning** | AgentShield integration — 1282 tests, 102 rules |
| **Verification Loops** | Checkpoint & continuous evals, grader types, pass@k metrics |
| **Parallelization** | Git worktrees, cascade method, multi-agent orchestration |
| **Subagent Orchestration** | Iterative retrieval pattern, session branching & merging |
| **Dashboard GUI** | Tkinter desktop app with dark/light theme, search & filter |
| **Operator Workflows** | Brand voice, social graph ranker, billing ops, workspace audit |
| **Multi-Language Rules** | TypeScript, Python, Go, Java, PHP, Perl, Kotlin, C++, Rust |
| **Slash Commands** | `/harness-audit`, `/loop-start`, `/quality-gate`, `/model-route`, `/sessions`, `/plan`, etc. |
| **ECC 2.0 Alpha (Rust)** | New control-plane with CLI commands: dashboard, start, stop, sessions, status, daemon |

---

## How to Install

### Option 1: Claude Code Plugin (Recommended)

```bash
# Step 1: Add marketplace
/plugin marketplace add https://github.com/affaan-m/ECC

# Step 2: Install plugin
/plugin install ecc@ecc

# Step 3: Copy only the rules you need (plugin can't distribute rules automatically)
mkdir -p ~/.claude/rules/ecc
cp -R rules/common ~/.claude/rules/ecc/
cp -R rules/typescript ~/.claude/rules/ecc/
```

⚠️ **Important:** Do NOT run the full installer after plugin install — it creates duplicates!

### Option 2: Minimal / No-Hooks Path

```bash
./install.sh --profile minimal --target claude
```

### Option 3: Fully Manual Install (Fallback)

```bash
git clone https://github.com/affaan-m/ECC.git
cd ECC
npm install
./install.sh --profile full
```

### Option 4: Find the Right Components First

```bash
npx ecc consult "security reviews" --target claude
```

---

## How to Use

### Basic Usage (Plugin)

```bash
# Namespaced command (plugin install)
/ecc:plan "Add user authentication"

# Check available commands
/plugin list ecc@ecc
```

### Basic Usage (Manual Install)

```bash
# Shorter slash form
/plan "Add user authentication"
```

### Launch the Dashboard GUI

```bash
npm run dashboard
# or
python3 ./ecc_dashboard.py
```

### Key Slash Commands

| Command | What It Does |
|---------|-------------|
| `/harness-audit` | Runs a full audit of your agent harness |
| `/quality-gate` | Enforces quality checks before merging |
| `/model-route` | Routes tasks to the best model for the job |
| `/sessions` | View and manage session history |
| `/loop-start` | Start a continuous improvement loop |
| `/security-scan` | Run AgentShield security scanning |
| `/setup-pm` | Configure your preferred package manager (npm/pnpm/yarn/bun) |
| `/pm2` | Multi-agent orchestration with PM2 |

### Reset or Uninstall If Needed

```bash
# Preview removal first
node scripts/uninstall.js --dry-run

# Then remove
node scripts/uninstall.js
```

---

## Core Philosophy

- **OSS is free forever** — MIT-licensed
- **ECC Pro** = hosted GitHub App for private repos ($19/seat/mo)
- **Single maintainer** ships weekly across 7 harnesses
- **Do not stack install methods** — pick one path only

---

*Updated: 2026-06-03*
