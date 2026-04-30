# MacBook Keyboard Heal – Self‑healing script for MacBook on Linux

[![License: MIT](https://img.shields.io/badge/License-MIT-yellow.svg)](https://opensource.org/licenses/MIT)
[![Fedora](https://img.shields.io/badge/Fedora-43-blue)](https://fedoraproject.org/)
[![Bash](https://img.shields.io/badge/Bash-5.2+-green)](https://www.gnu.org/software/bash/)

A fully compliant, diagnostic‑first script that fixes the **internal keyboard**, **broken sys‑inspector monitoring services**, **Wi‑Fi (Broadcom BCM4331)**, **Ethernet (Broadcom BCM57765)**, and **trackpad (bcm5974)** on MacBook Pro 9,2 (and similar).  
Idempotent, fully logged, and safe.

---

## 🔧 What it fixes

| Component | Issue | Fix |
|-----------|-------|-----|
| **Internal keyboard** | USB EHCI IRQ routing failure → keyboard not enumerated | Adds `pci=biosirq` kernel parameter |
| **sys‑inspector‑hardware** | Detection script uses wrong pattern, relative log path | Python patch replaces detection and log path |
| **sys‑inspector‑resource** | Missing `mpstat` (system resource data) | Installs `sysstat` package |
| **Database permissions** | SQLite errors due to wrong ownership | Fixes `/var/lib/sys-inspector/sys-inspector.db` permissions |
| **Wi‑Fi (Broadcom)** | Driver missing or soft‑blocked | Enables RPM Fusion non‑free, installs `broadcom-wl`, unblocks `rfkill` |
| **Ethernet (Broadcom)** | Interface down (cable may be unplugged) | Brings interface up with user confirmation |
| **Trackpad** | No multi‑touch gestures (tap‑to‑click, natural scrolling) | Installs `libinput`, writes Xorg configuration |

All fixes are **idempotent** – repeated runs do nothing extra.

---

## 📦 Requirements

- **Fedora 43** (or any distribution with `grubby`, `systemd`, `dnf`)
- **External USB keyboard** (for running the script if internal keyboard is broken)
- **Root privileges** (sudo)

### Dependencies (auto‑installed if missing)

- `grubby` – kernel parameter management
- `usbutils` – `lsusb`
- `pciutils` – `lspci`
- `dracut` – initramfs (edge case)
- `systemctl` – service management
- `python3` – for reliable patching
- `sysstat` – optional, for resource collector
- `libinput`, `xorg-x11-drv-libinput` – optional, for trackpad gestures

---

## 🚀 Usage

```bash
# Download the script
curl -O https://raw.githubusercontent.com/YOUR_USERNAME/macbook-keyboard-heal/main/macbook-keyboard-heal_0038.sh
chmod +x macbook-keyboard-heal_0038.sh

# Run interactively (recommended)
./macbook-keyboard-heal_0038.sh

# Non‑interactive (apply all recommended fixes)
./macbook-keyboard-heal_0038.sh -y

# Preview changes without applying
./macbook-keyboard-heal_0038.sh --dry-run

The script will:

    Print full diagnostic logs (dmesg, journalctl, service failures) – no hidden output.

    Detect if the keyboard already works; if not, offer to add pci=biosirq.

    Patch hardware-monitor.sh (detection + log path) using Python (reliable, not fragile sed).

    Install sysstat if missing.

    Fix database permissions.

    Detect Broadcom Wi‑Fi and Ethernet, offer driver installation / interface up.

    Offer trackpad gesture configuration.

    Restart services and verify they are not failed.

    Print the RULE 8/9 compliance checklist and COMPLIANCE AUDIT.

📄 Compliance

The script adheres to augment‑rules‑v6.12 and deepseek‑rules‑v6.16:

    ✅ Full logging – every command is visible ({ … } 2>&1 | tee "$LOG")

    ✅ No /dev/null suppression

    ✅ No || true masking of real errors (only where expected)

    ✅ Idempotent – repeated runs do nothing extra

    ✅ Reliable patching using Python (not fragile sed ranges)

    ✅ Heredoc safety – Python script written to temp file, not inline

    ✅ Prints RULE 8/9 COMPLIANCE and COMPLIANCE AUDIT

🔁 Manual steps after script (if needed)

    Reboot if pci=biosirq was added (the script will ask).

    Log out and back in after trackpad configuration to apply gestures.

    If Wi‑Fi driver was installed, a reboot is recommended.

🛠️ Troubleshooting
Keyboard still not working after reboot

    Check if pci=biosirq is present: cat /proc/cmdline | grep pci=biosirq

    If missing, add it manually:
    sudo grubby --update-kernel=DEFAULT --args="pci=biosirq usbcore.autosuspend=-1"

Wi‑Fi interface not appearing after driver install

    Reboot. If still missing, check rfkill: sudo rfkill unblock wifi

    Verify driver loaded: lsmod | grep wl

Trackpad gestures not working

    Ensure you logged out and back in.

    Check Xorg configuration: cat /etc/X11/xorg.conf.d/30-touchpad.conf

    Install libinput manually: sudo dnf install libinput xorg-x11-drv-libinput

Service still failed after script

    Check detailed error: sudo journalctl -u sys-inspector-hardware -n 30

    Ensure hardware-monitor.sh is patched: grep "05ac:0252" /usr/local/share/sys-inspector/bin/hardware-monitor.sh

📜 License

MIT – use at your own risk.