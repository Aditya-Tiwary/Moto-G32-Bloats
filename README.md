# Moto G32 (Android 13) Debloat List

A curated collection of ADB package commands for the **Motorola Moto G32** tested individually on the device.

This repository contains:

- **Safe Moto G32.txt** — packages that can be removed/disabled with relatively low risk.
- **Unsafe Moto G32.txt** — packages that should **not** be removed unless you understand the consequences.

## Disclaimer

These commands are provided as-is. Removing system packages may:

- Break device functionality
- Disable calling, messaging, Wi‑Fi, Bluetooth, or updates
- Cause application crashes
- In extreme cases, result in boot issues

Always create a backup before making changes.

---

## Requirements

- Motorola Moto G32
- ADB (Android Debug Bridge)
- USB Debugging enabled

Verify ADB connection:

```bash
adb devices
```

Open an ADB shell:

```bash
adb shell
```

---

## Safe Debloat List

The `Safe Moto G32.txt` file contains package removal commands

## Unsafe Packages

The `Unsafe Moto G32.txt` file documents packages that are critical or partially critical to Android functionality.

Removing these packages may cause loss of core features or boot problems.

---

## Recovery Commands

### Re-enable a disabled package

```bash
pm enable PACKAGE_NAME
```

### Restore an uninstalled system package

```bash
cmd package install-existing PACKAGE_NAME
```

Example:

```bash
cmd package install-existing com.google.android.gms
```

---

## Recommended Order

1. Complete device setup first.
2. Run the commands.
4. Reboot and test functionality.

---

## Files

- `Safe Moto G32.txt` — ADB debloat commands.
- `Unsafe Moto G32.txt` — Packages that should generally be kept installed.

## Author
Made with ❤️ by Aditya Tiwary
