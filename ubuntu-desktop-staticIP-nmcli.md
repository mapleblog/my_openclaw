# Set Static IP on Ubuntu Desktop (nmcli)

> Source: Screenshot from Chris, 2026-05-28 | Method 1 only

---

## Method 1: Using `nmcli` (Recommended for Desktop)

This interacts directly with NetworkManager — standard for Ubuntu Desktop.

### 1. Find your connection name

```bash
nmcli connection show
```

Look for the active connection name (e.g., `"Wired connection 1"`).

### 2. Set static IP, gateway, and DNS

```bash
sudo nmcli connection modify "Your Connection Name" \
  ipv4.addresses 192.168.1.100/24 \
  ipv4.gateway 192.168.1.1 \
  ipv4.dns 8.8.8.8 \
  ipv4.method manual
```

| Field | Description |
|-------|-------------|
| `ipv4.addresses` | Desired IP + subnet mask in CIDR notation (e.g., `/24`) |
| `ipv4.gateway` | Your network gateway |
| `ipv4.dns` | DNS server(s) |
| `ipv4.method manual` | Switches from DHCP to static |

### 3. Apply the changes

```bash
sudo nmcli connection up "Your Connection Name"
```

---

That's it — no config files to edit, just terminal commands.
