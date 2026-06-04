# Cloudflare Tunnel Setup — Port Forwarding for Docs Site Access

A step-by-step guide to setting up a Cloudflare Tunnel for secure access to a docs site without exposing your server's IP.

---

## 1. Install cloudflared

```bash
# Add Cloudflare's GPG key
curl -L https://pkg.cloudflare.com/cloudflare-main.gpg | sudo tee /usr/share/keyrings/cloudflare-main.gpg > /dev/null

# Add the repository
echo "deb [signed-by=/usr/share/keyrings/cloudflare-main.gpg] https://pkg.cloudflare.com/cloudflared any main" | sudo tee /etc/apt/sources.list.d/cloudflared.list

# Install cloudflared
sudo apt update && sudo apt install cloudflared -y
```

---

## 2. Create the Tunnel

1. Go to [one.dash.cloudflare.com](https://one.dash.cloudflare.com)
2. Navigate to **Networks > Connector**
3. Click **Create Tunnel** > select **Cloudflare**
4. Give it a name (e.g. `docs-server`) and save
5. Copy the install command shown (contains your tunnel token)

---

## 3. Install as a Service

```bash
# Install the tunnel as a system service (follow instruction on cloudflare platform)
sudo cloudflared service install <your-tunnel-token>

# Start the service
sudo systemctl start cloudflared

# Enable auto-start on boot
sudo systemctl enable cloudflared
```

---

## 4. Configure Hostname Route

| Setting         | Value                              |
|-----------------|------------------------------------|
| **Subdomain**   | `docs`                             |
| **Domain**      | `maplescraps.com`                  |
| **Service Type**| HTTPS                              |
| **URL**         | `localhost:443`                    |
| **No TLS Verify**| Enabled ✔️                        |

---

## 5. Verify

```bash
# Check tunnel service status
sudo systemctl status cloudflared

# Test the public endpoint
curl -I https://docs.maplescraps.com
```

---

## Troubleshooting

| Error                     | Cause                                          | Fix                                              |
|---------------------------|------------------------------------------------|--------------------------------------------------|
| **502 Bad Gateway**       | cloudflared can't reach nginx                  | Check nginx is running                           |
| **x509 certificate error**| TLS verification failing                       | Enable **No TLS Verify** in route settings       |
| **Redirect loop**         | nginx HTTP → HTTPS redirect conflict           | Use `https://localhost:443` as service URL       |

---

*Captured from terminal screenshot — 2026-06-03*
