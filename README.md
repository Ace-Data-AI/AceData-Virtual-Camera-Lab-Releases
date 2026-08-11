# AceData Virtual Camera Lab — Public Downloads

Public installer builds for **Virtual Camera Lab** by [AceData Ltd.](https://github.com/Ace-Data-AI).

> **Source code is private.** This repository only publishes release binaries and install instructions.

## Latest release

See **[Releases](https://github.com/Ace-Data-AI/AceData-Virtual-Camera-Lab-Releases/releases)** for downloads.

| Platform | File |
|----------|------|
| Windows x64 | `Virtual-Camera-Lab-*-win-x64.zip` |
| macOS Apple Silicon | `Virtual-Camera-Lab-*-macOS-arm64.dmg` / `.zip` |
| Linux amd64 | `virtual-camera-lab_*_amd64.deb` |

## Windows

1. Download `Virtual-Camera-Lab-*-win-x64.zip`
2. Unzip
3. Run **Install.ps1** (recommended) or **Start.bat**
4. UI: http://localhost:3800

**Uninstall:** Start Menu → **Uninstall Virtual Camera Lab**, or run `Uninstall.cmd`.  
For a full wipe (app + cameras/videos/settings):

```powershell
powershell -ExecutionPolicy Bypass -File Uninstall.ps1 -Clean
```

Data folder: `%LOCALAPPDATA%\VirtualCameraLab`

## macOS

1. Download the `.dmg`
2. Drag **Virtual Camera Lab** into Applications
3. Launch — UI opens at http://localhost:3800

Data: `~/Library/Application Support/Virtual Camera Lab`

## Linux (Ubuntu 22.04+)

```bash
sudo dpkg -i virtual-camera-lab_*_amd64.deb
sudo apt-get install -f
```

## ONVIF / LAN ports

| Port | Proto | Role |
|------|--------|------|
| 3702 | UDP multicast | WS-Discovery |
| 8000 | TCP | ONVIF SOAP |
| 8554 | TCP | RTSP |
| 3800 | TCP | UI / API |

If auto-discovery fails on Wi‑Fi, add the device URL manually:

`http://<lan-ip>:8000/onvif/<stream>/device_service`

## Support

Issues related to **installers / downloads** can be opened on this repo.  
Product source and internal development remain in the private AceData org repository.

© AceData Ltd.
