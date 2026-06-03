# 🚀 Easy Ways to Launch Apps on Ubuntu

> Stop typing long commands — automate the boring stuff.

---

## 1️⃣ Shell Aliases — Quickest & Easiest

Add to `~/.bashrc` (or `~/.zshrc` for zsh users):

```bash
alias startmyapp='cd /path/to/app && source venv/bin/activate && python app.py'
```

Then reload: `source ~/.bashrc`

✅ Type just one word: `startmyapp`

---

## 2️⃣ Shell Scripts in $PATH

Create a script file, e.g. `~/bin/start-myapp`:

```bash
#!/bin/bash
cd /path/to/app
source venv/bin/activate
python app.py
```

Make it executable and add to PATH:

```bash
chmod +x ~/bin/start-myapp
echo 'export PATH="$HOME/bin:$PATH"' >> ~/.bashrc
source ~/.bashrc
```

✅ Run from anywhere: `start-myapp`

---

## 3️⃣ systemd Service — Best for Production

Auto-start on boot, auto-restart on crash, runs in background:

```bash
sudo nano /etc/systemd/system/myapp.service
```

```ini
[Unit]
Description=My App
After=network.target

[Service]
User=yourusername
WorkingDirectory=/path/to/app
ExecStart=/path/to/venv/bin/python app.py
Restart=always

[Install]
WantedBy=multi-user.target
```

Basic commands:

| Command | What it does |
|---------|-------------|
| `sudo systemctl start myapp` | Start now |
| `sudo systemctl stop myapp` | Stop |
| `sudo systemctl enable myapp` | Auto-start on boot |
| `sudo systemctl status myapp` | Check if running |
| `sudo journalctl -u myapp -f` | Watch live logs |

---

## 4️⃣ Makefile — Best for Dev Projects

In your project folder, create a `Makefile`:

```makefile
start:
	cd /path/to/app && source venv/bin/activate && python app.py

stop:
	pkill -f app.py

restart: stop start
```

✅ Run with just: `make start`

---

## 5️⃣ Docker Compose — If Using Containers

```yaml
# docker-compose.yml
version: '3'
services:
  myapp:
    build: .
    ports:
      - "8000:8000"
    restart: unless-stopped
```

✅ `docker compose up -d` and done 🎯

---

## 💡 Which One Should You Use?

| Scenario | Best Option |
|----------|------------|
| Quick dev / one-off | Alias |
| Same commands everywhere | Script in $PATH |
| Production / always-on | systemd |
| Team dev projects | Makefile |
| Containerized apps | Docker Compose |

---

📝 *Pick one that fits your workflow and say goodbye to long command typing!*
