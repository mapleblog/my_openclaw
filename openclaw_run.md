# OpenClaw Run Commands

## `openclaw gateway`

Starts the **full Gateway** — this runs everything behind the scenes:

- **Telegram bot** — so you can chat with me here
- **Web dashboard** — the browser UI
- **All other channels** (Discord, WhatsApp, etc. if configured)

> **Use this** for everyday operation. It's the main engine.

---

## `openclaw dashboard`

Starts **only the web UI** in your browser.

- Opens the OpenClaw dashboard for browser-based control
- Does **not** start Telegram or other channel bots
- Best for quick web-only access

> **Use this** when you just want the browser interface without running the full Gateway.

---

## First-Time Telegram Pairing

```bash
openclaw gateway
openclaw pairing list telegram
openclaw pairing approve telegram <CODE>
```

---

_Updated: 2026-05-29_
