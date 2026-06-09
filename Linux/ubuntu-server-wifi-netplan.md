# Set Up Wi-Fi on Ubuntu Server (Netplan)

> Source: Screenshot from Chris, 2026-05-28

---

## Steps

### 1. Find your wireless interface name

Look for an interface name starting with `w` (e.g., `wlan0`, `wlp2s0`, etc.):

```bash
ip -br addr
```

### 2. Open the Netplan config file

```bash
sudo nano /etc/netplan/00-installer-config.yaml
```

> If that file doesn't exist, check for:
> - `/etc/netplan/50-cloud-init.yaml`
> - `/etc/netplan/01-network-manager-all.yaml`

### 3. Add your Wi-Fi details

Netplan requires strict YAML formatting (indentation matters!).

```yaml
network:
  version: 2
  renderer: networkd
  wifis:
    wlan0: 	# Replace with your actual Wi-Fi interface name
      dhcp4: true
      access-points:
        "Your-WiFi-SSID":
          password: "Your-WiFi-Password"
```

> ⚠️ Replace `wlan0` with your actual interface name, and fill in your Wi-Fi SSID and password.

### 4. Apply the changes

```bash
sudo netplan try
sudo netplan apply
```

`sudo netplan try` will test the config first (and auto-revert if something goes wrong) — always run this before `apply` to avoid getting locked out!

---

## Notes

- This is useful when your Ubuntu server only has Wi-Fi and no Ethernet connection
- Make sure your Wi-Fi is set to 2.4GHz if the adapter doesn't support 5GHz
- For headless servers, consider using `wpa_supplicant` as an alternative
