# Waydroid Script

Python tooling that installs optional Android system payloads (GApps, root, translations, etc.) into a host's Waydroid image.

## Language

**Installable**:
A named extra in `stuff/` (e.g. Magisk, GApps) that the script can install or uninstall into the Waydroid system or data partition.
_Avoid_: Module, plugin, app

**Pinned artifact**:
A fixed upstream file identified by download URL and MD5 checksum that an **Installable** expects before it extracts or copies files.
_Avoid_: Latest build, rolling release

**Download cache**:
Host-local storage under `~/.cache/waydroid-script/downloads/` holding **Pinned artifact** files between install runs.
_Avoid_: Staging dir, temp download