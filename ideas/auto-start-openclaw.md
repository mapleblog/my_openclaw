# 🚀 Auto-Start OpenClaw on Ubuntu Boot

> Pick one method — never start OpenClaw manually again.

---

## 1️⃣ systemd Service (✅ Recommended)

Best for reliability — auto-starts on boot, auto-restarts if it crashes, logs are easy to check.

### Step 1: Create the service file

```bash
sudo nano /etc/systemd/system/openclaw.service
```

### Step 2: Paste this in

```ini
[Unit]
Description=OpenClaw Gateway
After=network.target

[Service]
User=ubuntu
WorkingDirectory=/home/ubuntu/.openclaw
ExecStart=/home/ubuntu/.npm-global/bin/openclaw gateway start
Restart=on-failure
RestartSec=5

[Install]
WantedBy=multi-user.target
```

### Step 3: Enable and start

```bash
sudo systemctl daemon-reload
sudo systemctl enable openclaw      # auto-start on boot
sudo systemctl start openclaw       # start right now
sudo systemctl status openclaw      # check if running
```

### Useful commands

| Command | What it does |
|---------|-------------|
| `sudo systemctl start openclaw` | Start now |
| `sudo systemctl stop openclaw` | Stop |
| `sudo systemctl restart openclaw` | Restart |
| `sudo systemctl status openclaw` | Check status |
| `journalctl -u openclaw -f` | Watch live logs |

---

## 2️⃣ Crontab @reboot (Simpler)

One line, done.

```bash
crontab -e
```

Add this line at the end:

```cron
@reboot /home/ubuntu/.npm-global/bin/openclaw gateway start
```

✅ Simple, but no auto-restart if it crashes.

---

## 3️⃣ Startup Applications (Ubuntu Desktop only)

If you're on Ubuntu with a GUI:

1. Open **Startup Applications** from the menu
2. Click **Add**
3. Name: `OpenClaw`
4. Command: `/home/ubuntu/.npm-global/bin/openclaw gateway start`
5. Click **Save**

---

## 🏆 Verdict

**Go with systemd** — it's the most robust option. Set it and forget it! 🐾
