# Fix Static IP on Ubuntu Server (Netplan "expected sequence" Error)

> Source: Screenshot from Chris, 2026-05-28

---

## The Problem: "expected sequence" error

This happens when you forget to use **YAML sequence notation** for list values in Netplan.

---

## ❌ Incorrect (causes error)

```yaml
network:
  version: 2
  renderer: networkd
  ethernets:
    enp3s0:
      dhcp4: no
      addresses: 192.168.1.15/24
      nameservers:
        addresses: 8.8.8.8
```

`addresses` expects a **list/sequence** — not a plain string.

---

## ✅ Correct — using sequence (hyphen + indent)

```yaml
network:
  version: 2
  renderer: networkd
  ethernets:
    enp3s0:
      dhcp4: no
      addresses:
        - 192.168.1.15/24
      nameservers:
        addresses:
          - 8.8.8.8
```

## ✅ Alternative — single-line with brackets

```yaml
network:
  version: 2
  renderer: networkd
  ethernets:
    enp3s0:
      dhcp4: no
      addresses: [192.168.1.15/24]
      nameservers:
        addresses: [8.8.8.8]
```

---

## Key Rule

In YAML, if a key expects a **list**, you must either:

- Use `- item` on a **new indented line** per item
- Or use `[item1, item2]` on a **single line**

Just writing the value directly (`addresses: 192.168.x.x`) causes the *"expected sequence"* error.
