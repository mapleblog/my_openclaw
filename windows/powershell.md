# PowerShell Run Commands

## `systeminfo` — Check System Boot Time

The `systeminfo` command displays detailed system configuration information, including **when your system last booted**.

### Usage

Open **PowerShell** (or Command Prompt) and run:

```powershell
systeminfo
```

### Find the Boot Time

Look for this line in the output:

```
System Boot Time:          29/05/2026, 8:30:15 AM
```

This tells you when the system was last started.

### Quick Tip: Filter Only the Boot Time

If you just want the boot time without the full output:

```powershell
systeminfo | findstr /C:"System Boot Time"
```

Or in PowerShell:

```powershell
systeminfo | Select-String "System Boot Time"
```

---

_Updated: 2026-05-29_
